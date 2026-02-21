# MTG Limited Deck Strength --- Cross-Set Embedding Model

## Overview

This project builds a cross-set generalizable deck strength model for
Magic: The Gathering Limited formats.

Traditional deck models represent decks as sparse card-count vectors
(one column per card). While highly performant within a single set, this
approach does not generalize to new sets until sufficient post-release
data accumulates.

This repository focuses on:

-   Embedding individual MTG cards into dense semantic vectors
-   Aggregating card embeddings into deck-level representations
-   Incorporating environment (set-level) representations
-   Training predictive models (e.g., XGBoost) on transferable features
-   Enabling early-set deck strength estimation before large sample
    sizes exist

------------------------------------------------------------------------

## Motivation

Current atomic representation:

    CardName: Island | Counterspell | Lightning Bolt | Mountain
    Count:     5          1               3              10

Limitations:

-   Feature space changes every set
-   Requires \~3 weeks of data to train effectively
-   Cannot generalize structural knowledge across formats

Proposed solution:

-   Represent cards by embeddings derived from oracle text and metadata
-   Represent decks as aggregated embedding vectors
-   Represent sets as aggregated environment embeddings
-   Train a model that generalizes structural patterns across sets

------------------------------------------------------------------------

## Phase 1 --- Card Embedding Pipeline

### Canonical Text Construction

Each card is converted to a canonical text representation:

    NAME: <name>
    MANA: <mana_cost>
    TYPE: <type_line>
    PT: <power>/<toughness> (if applicable)
    LOYALTY: <loyalty> (if applicable)
    TEXT: <oracle_text>

Missing fields are explicitly filled with `NA` to ensure deterministic
formatting.

### Stable Identifier

Embeddings are cached using:

-   oracle_id
-   embedding model version
-   preprocessing version
-   hash of canonical text

This ensures:

-   No redundant embedding computation
-   Deterministic regeneration
-   Safe updates when text changes

### Output Artifact

`card_embeddings.parquet`

Columns:

-   oracle_id
-   embedding_model
-   embedding_dim
-   emb_000 ... emb\_(d-1)

------------------------------------------------------------------------

## Phase 2 --- Deck Representation

Given card embeddings e_i ∈ R\^d and deck counts c_i, deck
representation options include:

### 1. Mean Embedding

deck_vec = (Σ c_i \* e_i) / (Σ c_i)

### 2. Variance Embedding

Elementwise variance across card embeddings.

### 3. Role Histogram

Cluster embeddings into K semantic roles. Represent deck as role
frequency vector.

### 4. Engineered Features

-   Mana curve bins
-   Color proportions
-   Creature density
-   Removal density
-   Fixing density
-   Average mana value
-   Etc.

Final deck feature vector example:

-   mean_embedding (d)
-   var_embedding (d)
-   role_histogram (K)
-   engineered_features (\~30--80 scalars)

------------------------------------------------------------------------

## Phase 3 --- Environment Representation

Each set is represented by aggregating embeddings of its cards.

Options:

-   Mean + variance of card embeddings (overall set)
-   Mean + variance by rarity (commons/uncommons emphasized)
-   Engineered environment statistics (removal density, speed proxies,
    fixing quality)

Environment vector is concatenated with deck vector.

Optional interaction features:

deck ⊙ environment (elementwise product)

------------------------------------------------------------------------

## Modeling Approach

Target recommendation:

-   Within-set residual win rate (or standardized win rate)
-   Optional player-skill adjustment

Modeling options:

-   XGBoost (baseline)
-   Linear / Elastic Net
-   Small MLP (future experimentation)

Evaluation protocol:

-   Leave-one-set-out validation
-   Within-set rank correlation
-   Between-set calibration assessment

------------------------------------------------------------------------

## Repository Structure (Proposed)

/data cards.parquet card_embeddings.parquet /src build_canonical_text.py
embed_cards.py build_deck_features.py build_environment_features.py
train_model.py /notebooks /tests

------------------------------------------------------------------------

## Validation Steps

After embedding cards:

1.  Check for NaN / Inf values
2.  Validate consistent dimensionality
3.  Compute nearest-neighbor similarity sanity checks
4.  Optional PCA/UMAP visualization by type or color

------------------------------------------------------------------------

## Long-Term Vision

This project aims to:

-   Generalize deck strength prediction across formats
-   Enable early-set draft guidance
-   Reduce reliance on large post-release datasets
-   Preserve interaction capacity via hybrid representations
-   Support online calibration per set

------------------------------------------------------------------------

## Status

Initialized: 2026-02-21T16:01:30.056310 UTC

Next Steps:

1.  Implement canonical text builder
2.  Implement embedding + caching pipeline
3.  Validate embedding semantic coherence
4.  Construct deck aggregation features

------------------------------------------------------------------------

## License

TBD
