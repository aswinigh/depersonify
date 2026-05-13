# Depersonify Seed Dataset

This directory contains the hand-curated seed dataset used to define the Depersonify rewrite style and evaluate trained models.

## Files

| File | Rows | Purpose |
|---|---|---|
| `depersonify_seed_51.csv` | 51 | Full seed set with `split` column indicating use |
| `depersonify_eval_20.csv` | 20 | **Frozen** held-out eval set — do not modify |
| `depersonify_fewshot_31.csv` | 31 | Few-shot pool for teacher-model prompting |

### Columns

- `id` — stable identifier
- `split` — `eval` or `fewshot`
- `length_bucket` — `short` / `medium` / `long`
- `has_code`, `has_list`, `has_quotes`, `syco_opener`, `has_hedge`, `adversarial` — content flags used for stratified sampling
- `pronoun_count` — raw count of first/second-person pronouns in `input`
- `input` — original chatbot response (sourced from WildChat-1M; see attribution below)
- `output` — hand-written depersonified rewrite (this work)
- `notes` — annotations on edge cases (mostly empty)

## How this dataset was built

1. Sampled 200 candidate assistant responses from WildChat-1M using stratified sampling across length and content flags (`scripts/sample_wildchat.ipynb`)
2. Hand-selected 51 responses spanning eight categories: simple, long-form, code, quoted-speech, structured, sycophantic, hedged, and adversarial (dialogue, math/tables, multilingual, code-heavy)
3. Hand-wrote a "depersonified" rewrite for each response following the style guide (`docs/style_guide.md`)
4. Stratified-split into a 20-row eval set and 31-row few-shot pool, ensuring every content flag has at least 2 examples in eval

The eval set is locked. The few-shot pool will be sampled (8–12 at a time, with rotation) when generating the full training dataset via a teacher model.

## Sources and licensing

### `input` column — sourced from WildChat-1M

The original assistant responses in the `input` column are sampled from the **WildChat-1M** dataset (Zhao et al., 2024), released under the [Open Data Commons Attribution License (ODC-BY 1.0)](https://opendatacommons.org/licenses/by/1-0/). WildChat is a collection of 1 million user-ChatGPT conversations collected with consensual opt-in. The version used here is the non-toxic public release.

Per ODC-BY, this redistribution:
- Attributes the source (see citation below)
- Notes that the data has been modified (sampled, paired with rewrites, annotated with flags)

**Citation:**

```bibtex
@inproceedings{zhao2024wildchat,
  title={WildChat: 1M ChatGPT Interaction Logs in the Wild},
  author={Wenting Zhao and Xiang Ren and Jack Hessel and Claire Cardie and Yejin Choi and Yuntian Deng},
  booktitle={The Twelfth International Conference on Learning Representations},
  year={2024},
  url={https://openreview.net/forum?id=Bl8u7ZRlbM}
}
```

Original dataset: https://huggingface.co/datasets/allenai/WildChat-1M

### `output` column — this work

The `output` column (hand-written rewrites) and the associated annotations (`split`, `category` flags, `notes`) are original to this project and released under the same license as the repository code (**MIT**).

When using this dataset, please cite WildChat (for the source responses) and this repository (for the rewrites and methodology).

## Content advisory

These responses are sampled from real chatbot interactions and reflect the natural distribution of WildChat usage. Some rows contain:

- Mild suggestive language in fantasy/roleplay contexts (rows involving fictional realms such as "Mysticon" and "Enchantara")
- Meta-discussion of AI refusals (e.g., an assistant declining to write adult content)
- Dialogue/roleplay scenes from existing fictional universes (e.g., a Gendry/Arya exchange)
- Fictional violence in game-design contexts

Nothing in the dataset is explicit, illegal, or content-policy-violating. The selection reflects realistic chatbot output rather than a curated G-rated subset, because the rewriter needs to handle the kinds of content users actually paste into chatbots.

## Reproducing the sampling

The Colab notebook `scripts/sample_wildchat.ipynb` reproduces the candidate sampling from WildChat-1M. Note that WildChat-1M is gated on Hugging Face — access requires a request that typically takes one business day.

## Eval set protocol

`depersonify_eval_20.csv` is frozen as of the date of first commit. Any change to this file should be treated as creating a new, separately-versioned eval set. The eval set composition:

- 7 short / 3 medium / 10 long
- 3 has_code, 5 has_list, 8 has_quotes, 3 syco_opener, 3 has_hedge, 3 adversarial
- Flags overlap (one row can have multiple); coverage is the minimum guarantee per flag