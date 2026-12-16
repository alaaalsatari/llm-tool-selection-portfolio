# LLM Tool Selection Evaluation

**Graduate research portfolio | University of Ottawa | MIA 5150, Fall 2026**

A collaborative benchmark study of how candidate-set size, semantic similarity and tool representation affect tool-selection accuracy in small language models.

## Research question

Does tool selection deteriorate primarily because there are more competing tools, or because those tools resemble the correct tool?

## Methodology

- MetaTool benchmark; 199 sampled requests, matched candidate lists and two sampling seeds.
- Qwen2.5-3B-Instruct and Qwen2.5-7B-Instruct; 33,432 prompts in the full matched grid reported in the project README.
- Candidate sets of 5, 10, 20 and 50 tools; random and semantically similar distractors.
- Name-only, name-plus-description and JSON representations; paired bootstrap uncertainty estimates.

## Selected results

Name-plus-description condition:

| Metric | 3B | 7B |
|---|---:|---:|
| Accuracy, 5 random tools | 91.7% | 96.2% |
| Accuracy, 50 random tools | 65.1% | 78.9% |
| Count effect (percentage points) | 26.6 | 17.3 |
| Similarity effect (percentage points) | 17.8 | 16.3 |

The count effect exceeded the similarity effect for the 3B model in all three formats. The 7B name-plus-description comparison was inconclusive. These findings support investigating retrieval-based candidate reduction, rather than assuming similarity is the primary cause of errors.

## Portfolio contents

- [Analysis script](7B_grid/updated_results/followup/scripts/analyze.py)
- [Experiment runner](7B_grid/updated_results/followup/scripts/run.py)
- [Shared utilities](7B_grid/updated_results/followup/scripts/common.py)
- [Accuracy grid](7B_grid/updated_results/followup/analysis/accuracy_grid.csv)
- [Paired comparison results](7B_grid/updated_results/followup/analysis/decision_rule.csv)
- [Neutral-name robustness check](7B_grid/updated_results/followup/analysis/contamination.csv)

This is a curated portfolio excerpt, not a complete standalone reproduction package. Full prompt logs, notebooks, binary assets and supporting datasets are not included here. The scripts may require those original inputs to run. Results are limited to the tested benchmark, models and experimental conditions.

## Authors and attribution

Ala'A Ahmad Alsatari, Sharan Rohit Raj Natarajan, and Leo Da Cunha Fonseca — School of Electrical Engineering and Computer Science, University of Ottawa.

This portfolio presents collaborative graduate research, not sole-authored work. Original project authorship is retained. Individual contribution details are not asserted here pending confirmation of the final contribution statement.

## Third-party resources

[MetaTool](https://github.com/HowieHwong/MetaTool) (MIT; [license](data/LICENSE-MetaTool)), Qwen2.5 models (Apache 2.0), and BGE-small-en-v1.5 (MIT). Third-party licenses remain applicable; no new blanket license is asserted for the collaborative project.
