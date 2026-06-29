# TakeMeter: Hip-Hop Discussion Classifier

TakeMeter is a text classifier for hip-hop discourse. It classifies mock Reddit-style posts and comments into three labels: `analysis`, `hot_take`, and `fan_reaction`.

## Community

This project simulates hip-hop discussion across `r/hiphopheads` and artist-focused Reddit communities for Kendrick Lamar, Drake, Kanye West / Ye, Travis Scott, and Tyler, the Creator.

## Label Taxonomy

| Label | Definition | Example |
|---|---|---|
| `analysis` | Explains a view using specific reasoning, such as lyrics, production, artist history, comparisons, chart context, rollout context, or cultural context. | "The reason Kendrick's verse lands so hard is that he switches from personal accusation to industry-wide critique." |
| `hot_take` | Makes a bold, confident, or ranking-style opinion without enough supporting reasoning. | "Drake has not made a great album since 2015." |
| `fan_reaction` | Mainly expresses hype, disappointment, surprise, jokes, stan behavior, or an immediate emotional response without developing an argument. | "That verse made me lose my mind." |

## Data Collection

This run uses `data/synthetic_labeled_simulation.csv`, a mock Reddit-style dataset with 209 labeled examples. The examples are pretend hip-hop discussion posts/comments written to simulate the kinds of discourse found in hip-hop Reddit communities.

The smaller file `data/synthetic_labeled_practice.csv` was used only for early CSV-format testing. The main dataset for this run is `data/synthetic_labeled_simulation.csv`.

### Label Distribution

| Label | Count |
|---|---:|
| `analysis` | 69 |
| `hot_take` | 70 |
| `fan_reaction` | 70 |
| **Total** | 209 |

### Difficult Labeling Examples

| Text | Possible Labels | Final Label | Why |
|---|---|---|---|
| "The criticism makes sense if you focus on lyrics, but the album is clearly aiming for texture and momentum more than dense writing." | `analysis`, `hot_take` | `analysis` | It contains an opinion, but it explains the reasoning behind the distinction. |
| "This album is proof that popularity and quality are completely different." | `hot_take`, `analysis` | `hot_take` | It makes a broad claim without giving evidence or examples. |
| "The crowd is going to lose it when this comes on." | `fan_reaction`, `hot_take` | `fan_reaction` | It predicts fan excitement but does not make a broader quality claim. |

## Fine-Tuning Approach

Base model: `distilbert-base-uncased`

Training setup:

- Platform: Google Colab with T4 GPU
- Train/validation/test split: 70% / 15% / 15%
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16

Hyperparameter decision: I kept the default 3 epochs, learning rate of 2e-5, and batch size of 16 because the dataset is small and DistilBERT can overfit quickly. These settings are a standard conservative starting point for fine-tuning a transformer classifier.

## Baseline

The baseline used Groq's `llama-3.3-70b-versatile` as a zero-shot classifier on the same test set.

Prompt used:

```text
You are classifying public Reddit posts and comments from hip-hop discussion communities.

The communities include r/hiphopheads and artist-focused communities for Kendrick Lamar, Drake, Kanye West / Ye, Travis Scott, and Tyler, the Creator.

Assign each post to exactly one of the following labels.

analysis: The post explains a view using specific reasoning, such as lyrics, production choices, artist history, comparisons, chart context, rollout context, or cultural context.

hot_take: The post makes a bold, confident, or ranking-style opinion without enough supporting reasoning.

fan_reaction: The post mainly expresses hype, disappointment, surprise, jokes, stan behavior, or an immediate emotional response without developing an argument.

Respond with ONLY one label name.
Valid labels: analysis, hot_take, fan_reaction
```

### Baseline Results

| Metric | Value |
|---|---:|
| Accuracy | 1.000 |
| Macro F1 | 1.000 |

| Label | Precision | Recall | F1 |
|---|---:|---:|---:|
| `analysis` | 1.00 | 1.00 | 1.00 |
| `hot_take` | 1.00 | 1.00 | 1.00 |
| `fan_reaction` | 1.00 | 1.00 | 1.00 |

## Fine-Tuned Model Results

| Metric | Value |
|---|---:|
| Accuracy | 0.781 |
| Macro F1 | 0.775 |

| Label | Precision | Recall | F1 |
|---|---:|---:|---:|
| `analysis` | 0.67 | 1.00 | 0.80 |
| `hot_take` | 0.86 | 0.55 | 0.67 |
| `fan_reaction` | 0.90 | 0.82 | 0.86 |

### Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True \ Predicted | `analysis` | `hot_take` | `fan_reaction` |
|---|---:|---:|---:|
| `analysis` | 10 | 0 | 0 |
| `hot_take` | 4 | 6 | 1 |
| `fan_reaction` | 1 | 1 | 9 |

The saved image version is included in `confusion_matrix.png`.

### Wrong Predictions

| Text | True Label | Predicted Label | Analysis |
|---|---|---|---|
| TODO: copy from the notebook's wrong-predictions cell after rerunning on `synthetic_labeled_simulation.csv`. | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |

### Sample Classifications

| Text | Predicted Label | Confidence | Notes |
|---|---|---:|---|
| TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO |

## Reflection

The fine-tuned DistilBERT model learned the broad surface differences between the three labels, especially `analysis` and `fan_reaction`. It correctly identified every `analysis` example in the test set and performed strongly on `fan_reaction`.

The main weakness was `hot_take`: four true `hot_take` examples were predicted as `analysis`. This suggests the model may treat confident claims about music quality as analysis when they contain music-related vocabulary, even if the post does not actually support the claim. The intended distinction was not topic alone, but whether the post develops reasoning.

## Spec Reflection

The planning spec helped by forcing the labels to be mutually exclusive before training. The clearest decision rule was the boundary between `analysis` and `hot_take`: evidence and reasoning should matter more than whether the opinion sounds smart.

The implementation diverged from the original collection plan because Reddit API access and scraping were blocked. I used a mock Reddit-style dataset to test the full fine-tuning and evaluation workflow while keeping the label task and model pipeline the same.

## AI Usage

AI was used to help draft the label taxonomy and stress-test the boundaries between `analysis`, `hot_take`, and `fan_reaction`. The generated edge cases helped clarify that a post with music vocabulary should not automatically count as analysis.

AI was also used to generate the mock Reddit-style dataset and format it as a CSV. The examples were reviewed to keep the labels balanced and to make sure each row matched one of the three label definitions.

## How to Reproduce

To reproduce this run in the Colab notebook, upload:

```text
data/synthetic_labeled_simulation.csv
```
