# Loka: Provenance for Retracting Model-Generated Triples in an RDF-star Store

**Code:** <https://github.com/EmmaLeonhart/Loka> (release `v0.4.7`: <https://github.com/EmmaLeonhart/Loka/releases/tag/v0.4.7>) &middot; **Model checkpoints:** <https://huggingface.co/datasets/EmmaLeonhart/loka> (`checkpoints/wikidata_v3.pt`–`wikidata_v14.pt`, plus per-epoch checkpoints for v13 and v14, snapshot tags `v13.*` `v14.*`) &middot; **Normalized-Wikidata training corpora (v11+):** <https://huggingface.co/datasets/EmmaLeonhart/normalized-wikidata> (snapshot tags `v11-50k`, `v12-100k`, `v13-500k`, `v14-1M`) &middot; **Source dataset:** <https://huggingface.co/datasets/philippesaade/wikidata>

---

## Abstract

When a model writes statements into a knowledge graph next to curated data, it should be possible to find every machine-written statement, keep it out of training data, and withdraw it when something it depended on is withdrawn. We describe a small provenance vocabulary for model-generated statements and its implementation in Loka, an RDF-star triplestore. Each generated triple carries RDF-star annotations in a reserved namespace: a generated flag, the generating model, a confidence, and quoted pointers to the stored statements the prediction procedure took as input, which we call selection provenance. Because these dependencies are graph edges, the store can query them with ordinary SPARQL-star, leave flagged statements out of the corpora it extracts, and retract by dependency: removing a node also removes every generated triple that transitively depended on one of its statements, without following ordinary data edges. Retraction agrees with an independent reference implementation on generated graphs, computes the set for a 106k-triple removal from a 5M-row store in about 85 ms in memory (deleting it from disk is measured separately), and on a real 2M-triple Wikidata store with chained predictions it matched an independently computed closure on all 8,621 required removals, counted as (entity, generated triple) pairs. The generated triples come from small transformers trained from scratch on Wikidata; on held-out triples they do not beat a predicate-frequency baseline. Selection provenance records what the procedure used, not what the model relied on. Code, checkpoints and corpora are released.

---

## 1. Introduction

Knowledge graphs are increasingly extended by models: link predictors propose missing edges, and language models extract or generate statements. Once a predicted statement is stored, a typical triplestore holds it exactly like a curated one. Whatever provenance exists lives outside the graph, in pipeline logs or a separate metadata table. A query cannot ask which answers came from a model. A corpus exported from the graph mixes model output with curated data. And when a source statement is found to be wrong, nothing in the store says which generated statements were derived from it.

RDF-star lets a triple be the subject of other triples. Loka uses this to keep provenance in the same graph as the data it describes. Every triple written by Loka's inference procedure (§4.4) carries RDF-star annotations, in a reserved namespace, recording that it was generated, by which model, with what confidence, and from which stored statements. These annotations form a small ontology of model-generated statements. They can be queried with ordinary SPARQL-star, used to leave generated statements out of corpora extracted from the store, and followed to retract everything that depended on a withdrawn statement.

In our prediction procedure, a candidate (subject, predicate) pair is proposed from the subject's existing statements and those of its graph neighbours, and the model then predicts an object from the subject and predicate labels alone. The `propositionSelectedFrom` edges record exactly the subject's statements whose match with a neighbour led to the proposal, plus one statement of each such neighbour. We call this *selection provenance*. It is a record of the procedure's inputs, which is what retraction needs; it is not evidence that the cited statements support the prediction, and not a record of what the model attended to.

### Contributions

1. **A provenance vocabulary for model-generated statements.** Predicates under a reserved namespace, `http://loka.dev/provenance/`, form a fixed annotation block on each quoted generated triple: a generated flag, the model version, a confidence, and selection-provenance edges whose objects are themselves quoted triples, the stored statements that led the procedure to propose the (subject, predicate) slot. (§3.1–3.2)

2. **Cascade retraction over that vocabulary.** Removing a node removes its statements and every generated triple that transitively depended on them. Traversal follows only selection-provenance edges and stays inside the reserved namespace, so ordinary data edges are never treated as dependencies. We test it against an independent reference implementation and measure its cost. (§3.4, §6.1–6.2)

3. **Store-side use of the flags.** When Loka extracts a corpus it drops every triple flagged generated and every reserved-namespace row, and its candidate selector and writer refuse reserved predicates. These guards cover what Loka's own pipeline writes and flags; the store accepts unflagged triples from other writers. (§3.1)

4. **A case study on Wikidata.** A series of small from-scratch masked-triple transformers (v3–v14, all checkpoints and corpora released) generates the triples the evaluation retracts. (§5)

---

## 2. Background and related work

### 2.1 RDF-star

RDF-star extends RDF so that a triple can appear, *quoted*, as the subject or object of another triple (Hartig, 2017; W3C RDF-star Community Group). The notation `<<s p o>>` denotes the triple s p o as a term, without asserting it. This admits direct annotation of statements:

```
:Tokyo  :population  "13929286" .
<<:Tokyo :population "13929286">>  :measuredAt  "2020-01-01" .
<<:Tokyo :population "13929286">>  :statedIn    :census2020 .
```

Wikidata expresses the same information through reified statement nodes carrying qualifiers and references (Vrandečić and Krötzsch, 2014); RDF-star collapses them into one structural primitive. Loka interns a quoted triple to a content-addressed identifier, `quoted_triple_id(s, p, o)`, a hash of the three component ids, and keeps a reverse index from that identifier to (s, p, o) so that a quoted triple can be rendered and dereferenced.

### 2.2 Provenance

Recording where statements come from is an old concern of the Semantic Web. Named graphs attach provenance and trust information to sets of triples (Carroll et al., 2005), and the W3C PROV-O ontology gives a vocabulary for entities, activities and agents and their derivation relations (Lebo et al., 2013). Nanopublications package a single assertion with its provenance and publication information as a set of named graphs (Groth et al., 2010). Inside a triplestore, TripleProv stores provenance next to the data and answers lineage queries natively (Wylot et al., 2014). In database theory, provenance has been formalised as *why-provenance*, the source tuples that witness an output, and *where-provenance*, the locations a value was copied from (Buneman et al., 2001), and generalised by provenance semirings, which annotate query results with polynomials over source annotations (Green et al., 2007).

Selection provenance has the same shape as why-provenance, one set of source statements per output, but a different meaning. A why-provenance witness is a set of source tuples from which the output follows; the statements we record are the ones that led the procedure to propose the (subject, predicate) slot, and the object value comes from the model, not from them.

The RDF approaches above record provenance, mostly for a graph or for an explicit provenance resource, and do not define what a store should do when a source is withdrawn. We use RDF-star to attach provenance to individual triples, with a small fixed vocabulary for model-generated statements. We do not map it onto PROV-O. If someone does, `prov:used` on the generating activity fits `propositionSelectedFrom` better than `prov:wasDerivedFrom`, which would claim the value was derived from the cited statements. The store then uses the vocabulary for two things: keeping generated statements out of training corpora, and cascade retraction.

### 2.3 Knowledge-graph completion

Link prediction scores candidate completions of (subject, predicate, ?) queries. Embedding models such as TransE (Bordes et al., 2013) and RotatE (Sun et al., 2019) learn entity and relation vectors; transformer-based models score triples as text (KG-BERT; Yao et al., 2019) or generate the missing entity as a sequence (KGT5; Saxena et al., 2022). The standard evaluation reports mean reciprocal rank and Hits@k in the filtered setting, which removes other known true answers before ranking (Bordes et al., 2013); we follow it, with the tie-aware rank of Berrendorf et al. (2020), and use PyKEEN (Ali et al., 2021) for the TransE baseline. These systems output scores or ranked candidates. Systems that build knowledge bases automatically do store what they extract: NELL adds beliefs continuously from the web (Carlson et al., 2010), and Knowledge Vault attaches a calibrated probability to each extracted fact (Dong et al., 2014). This paper asks what a store needs to record so that one machine-written statement can later be withdrawn along with everything derived from it.

### 2.4 Attribution for generated content

Retrieval-augmented generation conditions a language model on retrieved passages (Lewis et al., 2020), and attributed question answering asks a model to return evidence supporting its answer and evaluates whether the evidence does support it (Bohnet et al., 2022). In both, the cited source should justify the output. Selection provenance claims less: the cited statements were the input to the procedure that produced the output. That is enough for retraction (§7.2). Machine unlearning addresses the complementary problem of removing a training example's influence from the model itself (Bourtoule et al., 2021); cascade retraction removes the model's *stored outputs* that depended on a withdrawn source, and needs no change to the model. It does not remove whatever the model learned from that source during training.

### 2.5 Truth maintenance and deletion propagation

Cascade retraction is closest in spirit to truth maintenance. A justification-based truth maintenance system records, for each belief, the justifications that support it and withdraws a belief when none of its justifications remains valid (Doyle, 1979). Deductive and relational databases face the same problem for materialised views: Gupta et al. (1993) give incremental algorithms that propagate deletions to derived tuples, counting alternative derivations for each derived tuple and, for recursive views, deleting an over-estimate and re-deriving. The backward/forward algorithm of Motik et al. (2015) reduces that over-deletion for Datalog by checking for alternative derivations before deleting. Loka's setting differs in two ways that keep the mechanism simple. Each generated triple has exactly one justification, the set of stored statements its procedure consumed, so removing any one of them removes the triple, and no alternative-derivation counting is needed. And the derived statements are not recomputable from a rule set: they are model outputs, so the dependency record must be stored at write time, which is what the RDF-star annotations do. The propagation idea is theirs; we implement it inside an RDF-star store, bounded to a reserved namespace so that curated data is never treated as derived.

### 2.6 Training from scratch

The models in our case study are trained from scratch on triples, not fine-tuned from a pretrained language model. With a pretrained model, a generated triple can draw on pretraining data the store knows nothing about, so its provenance record would be incomplete by construction; training only on the corpus keeps what the model learned inside a known, released dataset, apart from the property labels fetched from the live Wikidata endpoint (§4.2) and the unpinned source revision (§7.3). Selection provenance does not record that training-time dependence; it records only what the procedure consulted at inference. The schema itself does not depend on this choice.

---

## 3. Architecture

### 3.1 The reserved provenance namespace

Every predicate under `http://loka.dev/provenance/` is system-internal. The names are long (`propositionGeneratedBy`, not `generatedBy`) so that they are easy to recognise in raw triples and unlikely to collide with other predicates. The full namespace currently holds:

| Predicate | Object type | Meaning |
|---|---|---|
| `propositionGenerated` | `xsd:boolean` | This triple was emitted by a model (not curated). |
| `propositionGeneratedBy` | string | The model version (e.g., `wikidata_v13`) that emitted it. |
| `propositionConfidence` | `xsd:decimal` | Mean post-penalty token probability of the prediction; a decoding score, not calibrated (§4.4). |
| `propositionSelectedFrom` | quoted triple | A stored statement the prediction procedure took as input (selection provenance). |
| `propositionPredictedLabel` | string | The raw model output, kept when the object was resolved to an entity IRI (§4.4). |
| `propositionImportedFrom` | URI | Reserved; not currently emitted in production (was found redundant for uniformly-Wikidata corpora). |

`propositionSelectedFrom` was called `propositionInferredFrom` in earlier releases. The stores used for the real-data runs in §6 were written under the old name. Only the name changed: the engine's retraction still follows the old IRI, so those stores behave the same under the current code.

Three checks keep these predicates out of the model's input and output:

**Corpus stripping.** The training corpus extractor issues a SPARQL-star query that excludes any inner triple flagged generated:

```sparql
SELECT ?s ?p ?o WHERE {
  ?s ?p ?o .
  FILTER NOT EXISTS {
    << ?s ?p ?o >> <http://loka.dev/provenance/propositionGenerated> ?_g .
  }
}
```

It also drops any row whose predicate IRI matches the reserved prefix. Both this filter and the retraction sweep of §3.4 match the prefix, not a list of names, so a predicate added to the namespace is covered without further changes.

**Candidate filtering.** The inference loop builds candidate `(subject, predicate)` pairs by intersecting subject-with-graph-neighbor predicates. Reserved-namespace predicates are excluded from `pred_usage` and re-filtered at the candidate list level.

**Emit-time guard.** Each prediction's primary triple is checked against the reserved prefix immediately before it is written to the output stream. A reserved-prefix predicate is logged and dropped.

The checks protect different things:

- *Generated triples stay out of an extracted corpus*: the extractor's generated-flag filter alone. A generated triple uses an ordinary data predicate, so the prefix checks do not see it.
- *Annotation rows stay out of an extracted corpus*: the extractor's prefix filter alone.
- *The model does not propose or write a reserved predicate*: the selector and the emit-time guard, either of which suffices. They are not covered by a test that disables the other.

All of these guards sit in Loka's extractor and inference pipeline, not in the store. In keeping with storing whatever is written, the store accepts any triple over `POST /triples`, so a generated triple that another tool writes without the generated flag is not excluded from a corpus.

### 3.2 Annotating generated triples

Selection provenance records the stored statements that the prediction procedure took as input (§4.4): the ones that led it to propose the (subject, predicate) slot. The schema does not depend on how they are selected: a procedure that selected its evidence differently, or a model that retrieved it, would write the same block.

When the inference layer accepts a candidate `(S, P)` and emits a predicted object `"X"`, it writes a fixed-shape block:

```
<S> <P> "X" .
<<S P "X">> lprov:propositionGenerated     "true"^^xsd:boolean .
<<S P "X">> lprov:propositionGeneratedBy   "wikidata_v13" .
<<S P "X">> lprov:propositionConfidence    "0.43"^^xsd:decimal .
<<S P "X">> lprov:propositionSelectedFrom  <<S existing_p1 existing_o1>> .
<<S P "X">> lprov:propositionSelectedFrom  <<S existing_p2 existing_o2>> .
   ... (one row per subject statement the proposal depended on)
```

`lprov:` abbreviates the reserved namespace `http://loka.dev/provenance/` (not PROV-O's `prov:`). The `propositionSelectedFrom` objects are the subject's statements whose (predicate, object) pair matched a neighbour that has the proposed predicate, plus, for each such neighbour, its statement carrying the proposed predicate (§4.4). Wikidata qualifiers and references are imported with the same RDF-star pattern (a quoted statement as subject), so curated and generated annotations share one shape.

Because the `propositionSelectedFrom` objects are written by the procedure, not generated by the model, they always point at statements that exist in the store. What they cannot guarantee is relevance: a cited statement may have had no bearing on the predicted object (§7.2).

### 3.3 The loop

The store and the model form a closed loop:

1. Curated triples (here, Wikidata) are loaded into the store as RDF-star.
2. A training corpus is extracted from them, with labels substituted for identifiers (§4.2) and every generated triple excluded (§3.1).
3. A role-aware transformer is trained on the corpus (§4.3).
4. The inference procedure proposes (subject, predicate) pairs, the model predicts objects, and each accepted prediction is written back to the store with its annotation block (§3.2, §4.4).

Generated triples land in the store flagged `propositionGenerated true`, and the next corpus extraction's SPARQL-star filter excludes them, so the model never trains on its own output. Training repeatedly on generated data is known to degrade models (Shumailov et al., 2024). Inference can be re-run to add predictions without polluting the training distribution.

### 3.4 Cascade retraction

Because every triple written by the §4.4 procedure carries `propositionSelectedFrom` edges to the statements that procedure took as input, the store can retract by dependency. Given a node to remove, `retract_set` computes:

1. **Depth 0:** every triple whose subject or object is the node. A generated triple among them takes its reserved-namespace annotation rows with it. Curated annotations on a removed triple (Wikidata qualifier and reference rows, whose predicates are outside the reserved namespace) are not swept; they remain as annotations on a quoted triple that is no longer asserted (§7.2).
2. **Closure:** for each removed triple *T*, every generated triple *G* with an annotation `<<G>> propositionSelectedFrom <<T>>` is removed together with all of *G*'s reserved-namespace annotations, and the step repeats on *G*.

As a definition: for a root node *n*, let $R_0$ be the triples with *n* as subject or object, and let *R* be the least superset of $R_0$ that contains every generated triple *G* with some `<<G>> propositionSelectedFrom <<T>>` row for a *T* in *R*. The retraction set is *R* together with the reserved-namespace annotation rows of every generated triple in *R*. A generated triple is removed as soon as any one of its cited sources is in *R*. The only curated triples removed are those in $R_0$.

Retraction removes a node, not a single statement. The closure already works per triple and could start from one statement, but the record cites only one statement of each contributing neighbour (§4.4), so a prediction that depended on another of that neighbour's statements would be missed. Citing every matching statement would fix this, at a median of 105 citations per prediction instead of 9.

Traversal follows only `propositionSelectedFrom` and only sweeps predicates under the reserved namespace, so an ordinary data edge is never treated as a dependency: retracting a curated entity does not chase its curated neighbours. A triple is processed at most once, so cycles in the citation graph terminate. Dereferencing `<<T>>` requires the reverse index from content-addressed quoted-triple ids to (s, p, o) described in §2.1. The computation is read-only; the engine exposes it as a preview, and deletion is a separate, explicitly confirmed operation (dry run is the default at every interface). §6.1–6.2 evaluate its correctness and cost.

### 3.5 A worked example

A small invented graph shows the three uses together. It holds five curated triples:

```
:ada  :worksAt :labX .     :bob  :worksAt :labX .     :bob :livesIn :paris .
:cleo :livesIn :paris .    :cleo :speaks  :french .
```

We add two generated triples by hand, with the annotations the procedure of §4.4 would write. Ada and Bob work at the same place, so Bob's residence leads to the first; that triple then matches Ada with Cleo and leads to the second:

| Generated triple | `propositionSelectedFrom` |
|---|---|
| G1: `:ada :livesIn :paris` | `:ada :worksAt :labX`; `:bob :livesIn :paris` |
| G2: `:ada :speaks :french` | G1; `:cleo :speaks :french` |

With their annotations the store holds 17 rows.

**Find.** This query asks which statements came from a model, and from which one. It returns G1 and G2, each with `wikidata_v13`:

```sparql
SELECT ?s ?p ?o ?m WHERE {
  << ?s ?p ?o >> <http://loka.dev/provenance/propositionGeneratedBy> ?m
}
```

**Keep out of training.** The corpus query of §3.1 omits G1 and G2. It returns 15 rows, of which 10 are annotations that the prefix filter then drops, leaving the five curated triples.

**Withdraw.** Retracting `:bob` removes 14 rows:

| Depth | Rows removed | Reason |
|---|---|---|
| 0 | Bob's 2 triples | they contain the withdrawn node |
| 1 | G1 and its 5 annotations | G1 cites `:bob :livesIn :paris` |
| 2 | G2 and its 5 annotations | G2 cites G1 |

G2 does not mention Bob and cites none of his statements directly, but it is withdrawn because it depends on G1. The three rows that remain are the curated triples about Ada and Cleo. The outputs reported here are from release `v0.4.7`.

---

## 4. Method

### 4.1 Corpus

Source: `philippesaade/wikidata` on Hugging Face, a CC0 conversion of a Wikidata JSON dump with one row per entity, each row a JSON-shaped record with labels (every language), descriptions, sitelinks, and claims. We stream via the `datasets` library, converting each entity to N-Triples-star form: one main triple per claim, plus one RDF-star annotation per qualifier and per reference, all sharing the same `<<S P O>>` quoted-triple subject. Wikidata's `pq:` (qualifier) and `pr:` (reference) namespaces are both written as `wdt:` predicates on the annotation row, so an annotation row does not record whether it came from a qualifier or a reference.

The v3–v6 store (the corpus this section describes): 5,055,385 triples / 1,695,402 RDF-star annotations / 27,780 entities / 770 MB on-disk Loka store, every language label and description Wikidata has. This slice trained v3–v6. Later corpora were rebuilt with catalog datatypes excluded (§5.3), and from v11 on built by streaming the source dump directly (§5.5).

### 4.2 Label substitution

The model is trained on text, not URIs. The corpus extractor walks all `rdfs:label "..."@en` triples, builds a URI → English-label map, then writes each triple with each component resolved through the map:

| Raw triple | After substitution |
|---|---|
| `<wd:Q42> <wdt:P31> <wd:Q5>` | `Douglas Adams <TAB> instance of <TAB> human` |
| `<wd:Q1490> <wdt:P1448> "Tokyo"@en` | `Tokyo <TAB> official name <TAB> Tokyo` |
| `<wd:Q24> <wdt:P40> <wd:Q1049347>` | `Jack Bauer <TAB> child <TAB> Kim Bauer` |

Property labels missing from the store are fetched from Wikidata's public SPARQL endpoint and cached. Two preprocessing steps matter:

1. **Strip `^^<datatype>` suffixes from typed literals.** Loka's SPARQL serialization embeds the datatype URI in the literal value string (e.g., `"+1966-02-18T00:00:00Z\"^^<http://www.w3.org/2001/XMLSchema#dateTime>"`) rather than separating it as `datatype` metadata. Without stripping, datatype-URI fragments (`xmlschema`, `decimal`, `org`) reach the tokenizer as if they were entity content and dominate certain predictions (§5.2).

2. **Drop rows with non-IRI predicates.** RDF does not allow a literal in the predicate position, so any such row is malformed and is dropped.

After these two steps, the training file holds 757,592 lines for our 5M-triple corpus. Catalog identifiers are still present at this stage; they are removed from v7 on (§5.3).

### 4.3 Model and training

Architecture: a role-aware Transformer encoder (Vaswani et al., 2017). Each triple is tokenized as

```
[CLS] s_tokens [SEP_S] p_tokens [SEP_P] o_tokens [SEP_O]
```

Each of the three parts is cut to its first 8 tokens, in training, inference and ranking, so a longer label or literal is seen, predicted and compared only by its beginning.

Token + position + role embeddings sum at each position, where the role is one of `{SPECIAL, S, P, O}`. The classification head is tied to the input embedding for parameter efficiency.

Training objective: masked-token prediction in the style of BERT (Devlin et al., 2019), applied per role: pick one role (S, P, or O) at random per example, mask its tokens with `[MASK]`, predict the originals. Cross-entropy on the masked positions, AdamW, 3e-4 LR, β=(0.9, 0.95), weight decay 0.01, gradient clipping at 1.0.

Two architectures were used; v3 and v4 share one, and their parameter counts differ only through vocabulary size:

| Model | d_model | nhead | layers | params | epochs | final ppl |
|---|---|---|---|---|---|---|
| v3 (early; datatype suffixes kept) | 256 | 8 | 4 | 16,012,800 | 5 | 53.43 |
| v4 (early; datatype suffixes stripped) | 256 | 8 | 4 | 15,967,744 | 5 | 92.48 |
| v5 (early; capacity scale-up) | 512 | 8 | 6 | 44,531,712 | 5 | 84.85 |
| v6–v14 | 512 | 8 | 6 | 44,531,712 | 2–20 | Appendix A |

v3's low perplexity comes from memorising datatype-suffix tokens (§5.2). From v5 on the architecture is fixed, so later versions differ only in corpus, tokenizer (from v6) and training length.

### 4.4 Inference with selection provenance

For each candidate subject in the corpus:

1. **Candidate predicate selection.** Find the subject's graph neighbours: other subjects that share at least one (predicate, object) pair with it, comparing objects by IRI, or for literals by value without datatype or language tag. Rank the predicates that the neighbours have and the subject lacks, and keep at most *N* (default 5).

   *What is cited.* For each candidate predicate, the record holds the subject's statements that matched a neighbour with that predicate, and one statement of each such neighbour (its first with the predicate). One is enough because retraction removes whole nodes, so retracting the neighbour removes the cited statement and reaches the prediction.

   *Bounds.* The selector consults at most 20 of the subject's statements, in store order, and at most 20 neighbours, in the order first matched. A prediction therefore has at most 40 citations. The largest numbers observed are 26 for the v13 model and 36 for the predicate-frequency generator on the 153k-triple graph (§6.5), and 39 on the 2M-triple store (§6.2). Without the bounds, a prediction on the 153k-triple graph cited a median of 105 statements (23 of the subject's, 82 of neighbours'), because almost every statement matched some neighbour. With them the median is 9.

   *What is not recorded.* The record omits the ranking, the top-*N* cutoff, the check that the subject lacks the predicate, and neighbours that were consulted but do not have the predicate, although these may have affected the ranking. It guarantees only that retracting the subject, or any neighbour that contributed the predicate, reaches the prediction.
2. **Masked decoding with cumulative repetition penalty.** Build the input as `[CLS] s_tokens [SEP_S] p_tokens [SEP_P] [MASK]^k [SEP_O]`. At each masked position, the model's logits are turned into a softmax distribution `p`. We apply:

   - Hard skip-set: special tokens never win.
   - Cumulative repetition penalty, a per-occurrence variant of the penalty of Keskar et al. (2019): `p[t] /= penalty^count[t]` where `count[t]` is the number of times `t` has already been emitted in this sequence. Default `penalty = 3.0`. The penalty divides probabilities, which are non-negative, so it can only lower a repeated token; `p` is not renormalised afterwards.
   - Per-token confidence floor: emission halts when the top-token probability falls below 0.05.

   Greedy top-1 selection, no beam search. The prediction's `propositionConfidence` is the mean of the selected tokens' post-penalty probabilities. It is a decoding score used for thresholding, not a calibrated probability that the triple is true; we have not measured its calibration.
3. **Confidence-thresholded emit.** If the confidence of step 2 is ≥ threshold (default 0.4) and the predicted object is not a duplicate of an existing fact for this (S, P), emit the RDF-star block (§3.2).
4. **Entity resolution.** If the predicted label, normalised (BPE word-boundary markers to spaces, case folded), equals the label of exactly one entity in the store, the object is written as that entity's IRI and the raw output is kept under `propositionPredictedLabel`; otherwise the object stays a literal. On the real graphs of §6.2 this resolved 5 of 356 predictions (153k triples) and 8 of 672 (2M triples): the model's outputs rarely equal an entity label exactly.
5. **Optional `--post`.** Write the emitted N-Triples-star to the live Loka store via `POST /triples`. Subsequent training-corpus extractions exclude these via the SPARQL-star FILTER from §3.1.

We first tried a penalty that applied once however often a token had appeared. It did not stop the model from repeating common tokens such as `of`. With the cumulative version, three emissions of `of` divide its probability by 27, which drops it below the floor and ends the loop.

---

## 5. Case study: a model series on cleaned Wikidata

We ran the loop with a series of from-scratch models (v3–v14) trained on progressively rebuilt Wikidata corpora. Every checkpoint and corpus is released (links at the top of the paper); Appendix A lists each version's tokenizer, corpus size, training length and perplexity. The models are used here to generate triples; §6.4 compares their accuracy with baselines. This section summarises how the corpora were built; the examples and probe results behind them are in the repository (`docs/model-history.md`, <https://github.com/EmmaLeonhart/Loka/blob/main/docs/model-history.md>).

### 5.1 Setup

From v5 on, the architecture is fixed at the 44.5 M-parameter configuration of §4.3; from v6 on, the tokenizer is a fixed byte-level BPE vocabulary. Later versions therefore differ only in training corpus and training length. Perplexity is a training diagnostic only: it is not comparable across the word-level (v3–v5) and BPE (v6+) tokenizers, nor across corpora that differ in content as well as size.

### 5.2 Datatype leakage

The first corpus kept datatype IRIs inside literal strings, and the model trained on it (v3) learned to emit them. Stripping datatype suffixes before tokenization (§4.2) removed the pattern and *raised* perplexity (92.5 vs 53.4), because those tokens had been easy for v3 to predict. For this reason we use perplexity only as a diagnostic.

### 5.3 Catalog noise

Catalog cross-reference identifiers (Wikidata's `external-id` datatype: about 80 % of properties and 75.7 % of the v6 training rows) taught v6 to emit confident identifier-shaped strings, including on unrelated predicates. From v7 on, the corpus excludes the datatypes whose values carry no transferable content, keeping 2,231 of 12,756 properties, and normalises time and quantity literals; the specification ships as `training/wikidata_excluded_predicates.json`. On a fixed behavioural probe, the share of emissions on catalog-identifier predicates fell from 40 % (v6) to 0 % (v10), though not steadily: it was 64 % at v7 (9 of only 14 emissions), which we have not explained, then 15 %, 3 % and 0 %; and a date-shaped leak onto `instance of` disappeared from v7 on (`docs/model-history.md`).

### 5.4 Residual failure modes

The cleaned models still fail in narrow, consistent ways: copying the subject as the object on mostly reflexive predicates, following the most frequent predicate template, giving a value of the right type but wrong identity, and numeric-format degeneration. Raw examples are in `docs/model-history.md`.

### 5.5 Building the corpus without the store

Extracting training triples from the store with paged SPARQL (`LIMIT`/`OFFSET`) costs time linear in the offset, which made a 50 M-triple extraction impractical. From v11 on, the corpus is built by streaming the source parquet directly: a first pass caches English labels, a second emits one tab-separated `subject predicate object` line per kept claim, with the same exclusions and normalisations as above and with reserved-namespace triples stripped. The resulting corpora are released as a separate dataset in four sizes (Appendix A). These corpora contain no generated triples because the source dump contains none; the extractor's generated-flag filter of §3.1 applies only when a corpus is extracted from a store.

---

## 6. Evaluation

### 6.1 Retraction correctness

We test `retract_set` against an independent reference on randomly generated provenance graphs. The generator creates curated triples and generated triples; each generated triple cites one to three earlier triples (curated or generated), about 5 % also cite a *later* generated triple so that the citation graph contains cycles, and each carries a `propositionGeneratedBy` annotation. This is a smaller schema than the inference pipeline writes (§3.2 also lists the generated flag, confidence and predicted label); it suffices here because the engine follows only `propositionSelectedFrom` and sweeps every annotation under the reserved prefix alike, and the real-data checks of §6.2 use the full production schema. The reference computes the intended closure (§3.4) by fixpoint iteration over the generator's own lists, without using the store's indexes. We compare the two on 50 small graphs (60 curated and 60 generated triples, 10 roots each) and 10 medium graphs (2,000 and 2,000, 20 roots each).

The comparison found a defect on its first run. When the retracted node was itself the subject or object of a generated triple, that triple was removed at depth 0, but its annotation rows were swept only for generated triples reached through a provenance edge, so they remained as annotations on a triple no longer in the store. Every discrepancy was of this kind. After the fix (depth 0 now sweeps the annotations of its own generated rows, as §3.4 states) the engine and the reference agree on all 700 roots, and a unit test covering the case fails without the fix.

### 6.2 Retraction cost

We time `retract_set` with criterion on generated graphs of four sizes. They use the generator of §6.1, with as many curated as generated triples and a quarter as many entities. The root is the entity with the largest retraction set in a fixed sample of 50. All timings in §6 are from one laptop (AMD Ryzen 7 8845HS, 32 GB RAM, NVMe SSD, Windows 11), using a release build. We ran the benchmark five times and report the median of the five medians and their range. The store is the in-memory index used for retraction in every mode, including the server, which also writes to disk:

| Generated triples | Store rows | Triples removed | Max depth | Median time (5 runs) | Range across runs |
|---|---|---|---|---|---|
| 1,000 | 5,034 | 1,439 | 14 | 0.45 ms | 0.44–0.47 ms |
| 10,000 | 50,484 | 7,367 | 24 | 2.84 ms | 2.57–3.33 ms |
| 100,000 | 504,389 | 120,461 | 34 | 86.3 ms | 82.0–104.6 ms |
| 1,000,000 | 5,050,435 | 106,255 | 39 | 85.0 ms | 80.5–86.2 ms |

Time appears to follow the size of the removed set, not the size of the store. The 0.5M-row and 5M-row stores have removal sets of similar size and take about the same time, 0.7–0.8 µs per removed triple. This comparison rests on two data points. The two small graphs are faster per triple (0.31 and 0.39 µs) and have shallower removal sets, and we have not separated the two effects. Absolute times also vary between sessions, by up to about 1.6× in our runs, so the figures are best compared within one table. Raw output is in the repository under `paper/supplementary/retract-trials/`.

As a baseline, we computed the same sets with plain SPARQL-star through the engine's general query executor. The query collects the rows touching the root and follows `propositionSelectedFrom` with a `*` property path. Loka does not evaluate a path that ends in a quoted pattern, so we wrote the last hop separately. The two methods returned identical sets at every size in every run. We then timed them side by side in one process, five runs each:

| Generated triples | `retract_set` | SPARQL-star closure | Ratio |
|---|---|---|---|
| 1,000 | 0.37 ms (0.36–0.41) | 3.73 ms (3.66–4.00) | 10.0× |
| 10,000 | 2.36 ms (2.30–2.45) | 20.8 ms (20.5–29.8) | 8.8× |
| 100,000 | 71.5 ms (68.7–73.1) | 469 ms (451–483) | 6.6× |
| 1,000,000 | 71.3 ms (70.2–95.1) | 429 ms (415–443) | 6.0× |

The query is 6–10× slower and gives the same result. Any store that holds the annotations could in principle compute the retraction set this way, although we ran the queries only on Loka. The `retract_set` times are about 15–20 % below those in the first table because a separate program measured them minutes later. The ratio is the figure to compare. Raw output is under `paper/supplementary/retract-baseline/`, and the benchmark is `loka-sparql/benches/retract_baseline.rs`.

**Real data.** We repeated the correctness check on two stores of real Wikidata triples. The smaller is a breadth-first neighbourhood of `Q42`. The larger holds 8,806 entities with every claim, label, qualifier and reference. On each we ran the v13 model's inference, stored its predictions, and ran inference again with those predictions visible, so that some second-pass predictions cite first-pass ones. For each entity we compared the server's retraction preview with an independently computed closure. A generated triple must be removed if it touches the entity, cites a statement touching the entity, or cites a removed generated triple.

| | `Q42` neighbourhood | Larger store |
|----------------------------------------------|----------------------|--------------------------------|
| Real triples | 153,185 | 2,000,623 |
| Subjects given to the model | 983 (all) | 3,000 (sampled with a fixed seed) |
| Predictions, first and second pass | 263 and 93 | 526 and 146 |
| Second-pass predictions citing a first-pass one | 83 | 100 |
| Annotation rows | 4,817 | 13,318 |
| Entities checked | 983 | 2,667 |
| Required removals (entity, generated triple) | 4,354 | 8,621 |
| Missed or extra removals | 0 | 0 |
| Preview time, median (p95; maximum) | 1.4 ms (5.6 ms; 42 ms) | 2.3 ms (6.2 ms; 180 ms) |
| Triples removed per preview, median (maximum) | 83 (4,451) | 140 (20,600) |

The importer rejected 2,139 of the 155,324 lines pulled for the smaller store (1.4 %). We did not keep the file and cannot say why. All checks use the imported triples. An earlier run on the smaller store with an unbounded selector (§4.4) produced 371 generated triples with 39,470 annotation rows, and its 27,142 required removals were also matched exactly.

**Committing to disk.** Committing a retraction also deletes the rows from the persistent (sled) store and flushes it before replying. We committed retractions of 30 randomly chosen entities in turn:

| Store | Rows removed | Median per commit | Maximum |
|--------------------------------------------------|----------------|--------------------|------------|
| Smaller store, unbounded selector, one transaction per triple | 43,085 | 140 ms | 30 s |
| Same, one transaction per retraction | 43,085 | 8.3 ms | 0.31 s |
| Smaller store, bounded selector | 6,380 | 4.6 ms | 31 ms |
| Larger store, bounded selector | 5,377 | 24 ms | 43 ms |

The first row is how the engine originally worked. The current engine uses a single transaction. After every restart the store held exactly the expected number of rows (2,009,885 of 2,015,262 on the larger store). The larger store's starting count is 649 rows above the sum of its imported, generated and annotation rows, and the logs do not explain the difference. Inference was much slower than retraction, at about 5 s per subject on CPU on the larger store and about 1 s on the smaller one.

### 6.3 Encoding cost against reification and named graphs

We compare the annotation block with two standard ways of attaching provenance to single statements in plain RDF. The data is a breadth-first neighbourhood of `Q42` (14,819 triples, 169 entities), on which v13 inference wrote 38 generated triples with 181 selection-provenance edges to 113 distinct statements. We encoded the same generated set in two other forms:

- **Reification with PROV-O.** Each generated triple gets an `rdf:Statement` node with the metadata and `prov:wasDerivedFrom` links to `rdf:Statement` nodes for the cited statements. Using `prov:used`, which §2.2 recommends, would need an extra activity node per triple, so this baseline is the smaller choice.
- **One named graph per generated triple.** The cited statements are still reified so that they can be pointed at. Singleton graphs would need fewer rows, so this count is an upper bound for named graphs.

| Encoding | Rows | Bytes (N-Triples / N-Quads) |
|---|---|---|
| RDF-star annotation block (ours) | **333** | **82,839** |
| Reification + PROV-O | 937 | 125,570 |
| Named graph per prediction | 785 quads | 106,767 |

In rows the RDF-star block is 2.8× smaller than reification and 2.4× smaller than named graphs; in bytes the gaps are 1.5× and 1.3×, because the extra rows are short. Most of the difference is the cost of making a curated statement citable: RDF-star quotes it in place, while the other encodings need four extra rows per cited statement.

We also asked the two triple-based stores, for each of the 169 entities X, which generated triples cite a statement whose object is X. The answers were identical, but only 20 of the 169 queries returned any triples, so the check and the median times mostly cover empty results. The reified store was slightly faster, with a median of 0.56 ms against 0.66 ms over HTTP (p95 0.97 and 1.08 ms). The advantage of the RDF-star encoding here is therefore in storage, not query speed. Loka does not support named graphs, so we compared that encoding by size only.

### 6.4 Link prediction

To place the case-study model against standard baselines, we evaluate it on held-out triples. The corpus tiers are prefixes of one stream, so the `v14-1M` corpus contains triples the v13 model never trained on. We keep those whose subject, predicate and object labels all occur in v13's training corpus (the transductive setting): 28,448 unique triples over 542 predicates. For each held-out (s, p, o) we rank candidate objects for (s, p, ?). Candidates are the objects seen with p in training, which excludes 8,762 queries whose true object never occurs with p in training and leaves 19,686. We use the filtered setting (other known true objects of (s, p), from training or held-out data, are removed) and the tie-aware rank of Berrendorf et al. (2020).

The model scores a candidate of L tokens by masking L object positions, exactly as in training, and summing the candidate tokens' log-probabilities; one forward pass per (query, L) scores all candidates of that length. Candidates are cut to 8 tokens (§4.3), so two that begin with the same 8 tokens receive the same score. We compare with a predicate-frequency baseline (rank by how often the candidate occurs as an object of p in training) and with TransE (Bordes et al., 2013) trained with PyKEEN (Ali et al., 2021) on the same training triples (1,663,040 after removing duplicates), with entities identified by label as in the transformer's corpus (dimension 128, 20 epochs, Adam, learning rate 0.001, batch 4,096, PyKEEN defaults otherwise). No model was tuned; there is no validation split.

| Model | Objects | n | MRR | Hits@1 | Hits@3 | Hits@10 |
|---|---|---|---|---|---|---|
| Predicate frequency | all | 19,686 | **0.129** | **0.090** | **0.131** | **0.202** |
| v13 transformer | all | 19,686 | 0.115 | 0.085 | 0.118 | 0.170 |
| TransE | all | 19,686 | 0.074 | 0.044 | 0.079 | 0.133 |
| Predicate frequency | entity-valued | 6,090 | **0.318** | **0.250** | **0.333** | **0.451** |
| v13 transformer | entity-valued | 6,090 | 0.287 | 0.230 | 0.308 | 0.399 |
| TransE | entity-valued | 6,090 | 0.202 | 0.128 | 0.224 | 0.358 |
| Predicate frequency | literal-valued | 13,596 | **0.044** | 0.018 | **0.040** | **0.090** |
| v13 transformer | literal-valued | 13,596 | 0.038 | **0.020** | 0.033 | 0.068 |
| TransE | literal-valued | 13,596 | 0.017 | 0.006 | 0.015 | 0.032 |

Entity-valued objects are those whose label also occurs as a subject in training. Neither learned model beats predicate frequency on this split, with one exception within noise: on literal-valued objects the v13 transformer's Hits@1 is 0.020 against 0.018 (about 27 more queries of 13,596 ranked first), while its MRR and every other column on that subset are lower. The v13 transformer ranks above the untuned TransE, but with no tuning for either model we do not read that as a comparison of methods. The result is consistent with the model's training perplexity (Appendix A): it is a weak completion model. We therefore make no claim about the quality of the predictions.

### 6.5 Independence from the generator

The provenance record depends on the candidate selector, not on the model that fills in the object. To check this, we reran the two-pass pipeline of §6.2 on the 153k-triple graph with the v13 model replaced by the predicate-frequency predictor of §6.4 (for a proposed (s, p), the most frequent object of p that s does not already have), emitting for every proposed pair. Selection, filtering and annotation code were unchanged.

| Generator | Generated triples | Citations per prediction (median / mean / p90 / max) | Required removals checked | Missed / extra |
|---|---|---|---|---|
| v13 model | 356 | 9 / 10.5 / 20 / 26 | 4,354 | 0 / 0 |
| Predicate frequency | 8,637 | 9 / 10.3 / 19 / 36 | 127,958 | 0 / 0 |

Per prediction, the provenance cost is nearly the same under both generators: the medians are equal, the means and 90th percentiles differ by less than one citation, and the maxima are 26 and 36. What differs is mainly the number of predictions. The frequency run produced 3,818 second-pass predictions citing first-pass ones, so its retraction check covered far more chained dependencies, and committed retractions of 30 entities on it (44,131 rows) took a median of 34 ms (maximum 0.25 s), with a restart reloading exactly the expected rows. We did not test stronger learned generators.

---

## 7. Limitations

### 7.1 Model and decoding

- **Weak completion accuracy.** The case-study model does not beat a predicate-frequency baseline on held-out triples (§6.4).
- **Mode collapse on common tokens.** Even with the cumulative penalty, predictions for predicates the model knows weakly fall back to connectors (`of`, `and`) or to format placeholders (`spouse -> "1 ."`, §5.4). The corpus cleanup removed the worst of these (§5.3) but not all.
- **Label-space output.** The model emits subword tokens of an English label. Exact resolution to an entity IRI (§4.4) succeeded for 5 of 356 and 8 of 672 predictions on the two real graphs, so nearly all stored predictions are literals that can contain BPE fragments.
- **Greedy decoding only.** No beam search or sampling.
- **Short text only.** Subjects, predicates and objects are cut to 8 tokens (§4.3), so the model cannot write a longer value.

### 7.2 Provenance

- **A citation does not mean support.** The model sees only the subject and predicate labels, so a cited statement may have played no part in the predicted value.
- **One statement per neighbour.** A proposal depends on several statements of each contributing neighbour; only one is cited (§4.4). Retracting the neighbour node reaches the prediction, but deleting a single other statement of that neighbour would not, if Loka supported statement-level retraction (it retracts nodes).
- **One justification per triple.** The procedure proposes only predicates a subject does not already have, and later passes see earlier predictions in the store, so it never writes the same generated triple twice. If another writer stores an identical triple with its own annotation block, the two citation sets merge, and retracting a source of either removes the triple. That over-deletes relative to a system that counts alternative derivations (Gupta et al., 1993; §2.5), which Loka does not do.
- **Curated annotations outlive their triple.** When retraction removes a curated statement, its Wikidata qualifiers and references stay in the store as annotations on a statement that is no longer asserted. The store is still well-formed, but those rows describe something it no longer holds. Removing them too would leave the correctness results unchanged and would change the row counts and timings of §6.2.
- **Bounded selector.** Provenance is complete relative to what the bounded selector consulted (§4.4); a statement or neighbour beyond the first 20 is not consulted, so it neither influences a proposal nor is cited.
- **The interactive generator is not covered.** The engine also has a tool in which a pretrained language model continues a list of retrieved triples (`tools/retrieval_generate.py`). Its output is flagged as generated and so is kept out of training corpora, but it writes no `propositionSelectedFrom` edges, so cascade retraction does not reach it.
- **Earlier outputs used a cruder rule.** Earlier versions of the procedure cited the first ten of the subject's statements regardless of which ones matched, so it could both cite irrelevant statements and miss the one that mattered. Generated triples produced under that rule should be re-generated before relying on retraction.

### 7.3 Evaluation scope

- The link-prediction set is small (19,686 rankable queries), skewed toward literal-valued predicates, and drawn from the triples a larger label cache newly resolved rather than sampled uniformly from Wikidata. Entities are identified by English label, so distinct entities with the same label are merged, which affects the transformer and TransE alike.
- No model was tuned, and only one checkpoint (v13) has a held-out set that requires no retraining.
- Retraction was evaluated on synthetic graphs of up to 5M rows and on real Wikidata stores of 153k and 2M triples with dependency chains of two generated hops, on one machine; longer real chains were not built, and inference over the 2M-triple store covered a sample of 3,000 subjects.
- The correctness checks (§6.1–6.2) compare retraction with a closure over the recorded `propositionSelectedFrom` links; they test that retraction follows the record, not that the selector recorded every link §4.4 promises. A missing citation would be absent from both sides. An oracle that recomputes the expected citations from the selector's inputs on small graphs would close that gap; we have not built one.
- The source dataset revision was not pinned when the corpora were built (References). The released corpora are fixed, but the path from source dump to corpus cannot be replayed exactly.

---

## 8. Discussion

Two changes would improve the system.

**Ontology templates as the selector.** OWL ontologies can be stored in the engine as triples, though the engine does not reason over them. An ontology could serve as the candidate selector: a class declares the properties its instances are expected to have, the inference loop proposes the missing ones, and `propositionSelectedFrom` cites the class declaration alongside the subject's statements. The citation would then name the reason a predicate was proposed, which the current neighbour heuristic only approximates.

**An entity-space decoder.** The engine's HNSW vector index could resolve a predicted embedding to the nearest known IRI, so that predictions are entities rather than label strings. That would make completion directly comparable with entity-ranking methods and remove BPE artifacts from stored output.

The same store could also be used to train models on its own graph, with the vocabulary keeping each generation's output separate from the data it was trained on. We have not tried this.

---

## 9. Conclusion

We described how a triplestore can hold model-generated statements next to curated ones and still tell them apart. Each generated triple carries RDF-star annotations, in a reserved namespace, that name its model, its confidence and the stored statements its procedure used. The flags keep generated statements out of the corpora Loka extracts, and the dependency edges let the store withdraw everything that depended on a removed node.

Retraction agrees with an independent reference, after one defect that the comparison found was fixed. Computing a 106k-triple retraction in a 5M-row store takes about 85 ms in memory, and in the two large synthetic stores the time followed the size of the removal and not the size of the store. The case-study model is weak at completion, below a frequency baseline, and we make no claim about the quality of its predictions. Code, checkpoints and corpora are released.

---

## AI assistance

Claude Code (Anthropic) was used throughout this project, under the author's direction, to write and test much of the code and to draft and revise the text of this paper. Drafts were also reviewed by language-model reviewers. The author takes full responsibility for the paper's content.

---

## References

- Ali, M., Berrendorf, M., Hoyt, C. T., Vermue, L., Sharifzadeh, S., Tresp, V., Lehmann, J. *PyKEEN 1.0: A Python Library for Training and Evaluating Knowledge Graph Embeddings.* Journal of Machine Learning Research 22(82):1–6, 2021.
- Berrendorf, M., Faerman, E., Vermue, L., Tresp, V. *On the Ambiguity of Rank-Based Evaluation of Entity Alignment or Link Prediction Methods.* arXiv:2002.06914, 2020.
- Bohnet, B., Tran, V. Q., Verga, P., Aharoni, R., Andor, D., Baldini Soares, L., Ciaramita, M., et al. *Attributed Question Answering: Evaluation and Modeling for Attributed Large Language Models.* arXiv:2212.08037, 2022.
- Bordes, A., Usunier, N., Garcia-Durán, A., Weston, J., Yakhnenko, O. *Translating Embeddings for Modeling Multi-relational Data.* Advances in Neural Information Processing Systems 26 (NIPS 2013).
- Bourtoule, L., Chandrasekaran, V., Choquette-Choo, C. A., Jia, H., Travers, A., Zhang, B., Lie, D., Papernot, N. *Machine Unlearning.* IEEE Symposium on Security and Privacy, 2021.
- Buneman, P., Khanna, S., Tan, W.-C. *Why and Where: A Characterization of Data Provenance.* ICDT 2001, LNCS 1973.
- Carroll, J. J., Bizer, C., Hayes, P., Stickler, P. *Named Graphs, Provenance and Trust.* Proceedings of the 14th International World Wide Web Conference (WWW 2005), 613–622.
- Carlson, A., Betteridge, J., Kisiel, B., Settles, B., Hruschka, E., Mitchell, T. *Toward an Architecture for Never-Ending Language Learning.* Proceedings of the AAAI Conference on Artificial Intelligence 24(1):1306–1313, 2010.
- Devlin, J., Chang, M.-W., Lee, K., Toutanova, K. *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* NAACL 2019. arXiv:1810.04805.
- Dong, X., Gabrilovich, E., Heitz, G., Horn, W., Lao, N., Murphy, K., Strohmann, T., Sun, S., Zhang, W. *Knowledge Vault: A Web-Scale Approach to Probabilistic Knowledge Fusion.* KDD 2014, 601–610.
- Doyle, J. *A Truth Maintenance System.* Artificial Intelligence 12(3):231–272, 1979.
- Green, T. J., Karvounarakis, G., Tannen, V. *Provenance Semirings.* PODS 2007.
- Groth, P., Gibson, A., Velterop, J. *The Anatomy of a Nanopublication.* Information Services & Use 30(1–2):51–56, 2010.
- Gupta, A., Mumick, I. S., Subrahmanian, V. S. *Maintaining Views Incrementally.* SIGMOD 1993, 157–166.
- Hartig, O. *Foundations of RDF\* and SPARQL\* — An Alternative Approach to Statement-Level Metadata in RDF.* Proceedings of the 11th Alberto Mendelzon International Workshop on Foundations of Data Management (AMW 2017).
- Keskar, N. S., McCann, B., Varshney, L. R., Xiong, C., Socher, R. *CTRL: A Conditional Transformer Language Model for Controllable Generation.* arXiv:1909.05858, 2019.
- Lebo, T., Sahoo, S., McGuinness, D. (eds.). *PROV-O: The PROV Ontology.* W3C Recommendation, 30 April 2013. https://www.w3.org/TR/prov-o/.
- Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., et al. *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* NeurIPS 2020. arXiv:2005.11401.
- Motik, B., Nenov, Y., Piro, R., Horrocks, I. *Incremental Update of Datalog Materialisation: the Backward/Forward Algorithm.* Proceedings of the AAAI Conference on Artificial Intelligence 29(1), 2015.
- Saxena, A., Kochsiek, A., Gemulla, R. *Sequence-to-Sequence Knowledge Graph Completion and Question Answering.* Proceedings of ACL 2022 (Volume 1: Long Papers), 2814–2828.
- Shumailov, I., Shumaylov, Z., Zhao, Y., Papernot, N., Anderson, R., Gal, Y. *AI Models Collapse When Trained on Recursively Generated Data.* Nature 631:755–759, 2024.
- Sun, Z., Deng, Z.-H., Nie, J.-Y., Tang, J. *RotatE: Knowledge Graph Embedding by Relational Rotation in Complex Space.* ICLR 2019. arXiv:1902.10197.
- Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., Polosukhin, I. *Attention Is All You Need.* NeurIPS 2017. arXiv:1706.03762.
- Vrandečić, D., Krötzsch, M. *Wikidata: A Free Collaborative Knowledgebase.* Communications of the ACM 57(10):78–85, 2014.
- W3C RDF-star Community Group. *RDF-star and SPARQL-star.* Final Community Group Report. https://w3c.github.io/rdf-star/cg-spec/.
- Wylot, M., Cudré-Mauroux, P., Groth, P. *TripleProv: Efficient Processing of Lineage Queries in a Native RDF Store.* WWW 2014.
- Yao, L., Mao, C., Luo, Y. *KG-BERT: BERT for Knowledge Graph Completion.* arXiv:1909.03193, 2019.

**Software and data.**

- Loka engine, release `v0.4.7` (includes the retraction fix of §6.1, the `propositionSelectedFrom` name and the §6.2 baseline benchmark). https://github.com/EmmaLeonhart/Loka/releases/tag/v0.4.7. AGPL-3.0-or-later.
- Model checkpoints: https://huggingface.co/datasets/EmmaLeonhart/loka. Training corpora: https://huggingface.co/datasets/EmmaLeonhart/normalized-wikidata.
- Source data: philippesaade, *wikidata*, Hugging Face dataset, CC0. https://huggingface.co/datasets/philippesaade/wikidata. The dataset revision used for the v11–v14 corpora was not pinned, and the dataset has been updated since.

---

## Appendix A. Model versions

All versions share the role-aware masked-triple objective of §4.3. Perplexity is on the training corpus at the released checkpoint; it is not comparable across the word-level and BPE tokenizers, nor across corpora (§5.1).

| Version | Params | Tokenizer | Training corpus (triples) | Epochs at release | Perplexity |
|---|---|---|---|---|---|
| v3 | 16.0 M | word | same slice, pre-fix extraction (§5.2) | 5 | 53.43 |
| v4 | 16.0 M | word | 757,592 | 5 | 92.48 |
| v5 | 44.5 M | word | 757,592 | 5 | 84.85 |
| v6 | 44.5 M | BPE | 757,592 (catalog identifiers kept, §5.3) | 5 | 194.98 |
| v7 | 44.5 M | BPE | 184,458 | 5 | 192.63 |
| v8 | 44.5 M | BPE | 184,458 | 20 | 64.65 |
| v9 | 44.5 M | BPE | 94,202 | 20 | 57.15 |
| v10 | 44.5 M | BPE | 94,058 | 20 | 55.52 |
| v11 | 44.5 M | BPE | 350,428 | 3 | 279.12 |
| v12 | 44.5 M | BPE | 671,817 | 6 | 250.82 |
| v13 | 44.5 M | BPE | 2,511,771 | 2 | 242.75 |
| v14 | 44.5 M | BPE | 4,021,409 | 4 | 202.01 |

v11–v14 are trained on the four released tiers of the streamed corpus (§5.5: `v11-50k`, `v12-100k`, `v13-500k`, `v14-1M`, named by entity rows read). The released checkpoint is the lowest-perplexity epoch kept, except v12, whose lower epoch-4 checkpoint (226.86) was not retained. Per-epoch checkpoints for v13 and v14 are published separately; v12's were not kept.
