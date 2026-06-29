# TakeMeter Planning

## Community

This project simulates hip-hop discussion across `r/hiphopheads` and artist-focused Reddit communities for Kendrick Lamar, Drake, Kanye West / Ye, Travis Scott, and Tyler, the Creator. Hip-hop discourse is a good fit for TakeMeter because these spaces contain close listening, artist comparison, cultural argument, chart/sales debate, hype, disappointment, jokes, and bold unsupported claims.

The classifier will evaluate the form of a take rather than whether the opinion is correct. A post can praise or criticize any artist and still belong to any label depending on how the idea is expressed.

## Labels

### `analysis`

A post is `analysis` when it explains a view using specific reasoning, such as lyrics, production choices, artist history, comparisons, chart context, rollout context, or cultural context.

Clear examples:

- "The reason Kendrick's verse lands so hard is that he switches from personal accusation to industry-wide critique, so the track feels bigger than a normal diss."
- "Travis uses the beat switch to change the energy from floating to aggressive, which is why the second half gets quoted more even though the hook is simpler."

### `hot_take`

A post is `hot_take` when it makes a bold, confident, or ranking-style opinion without enough supporting reasoning.

Clear examples:

- "Drake has not made a great album since 2015."
- "Kanye is the most overrated producer in hip-hop history."

### `fan_reaction`

A post is `fan_reaction` when it mainly expresses hype, disappointment, surprise, jokes, stan behavior, or an immediate emotional response without developing an argument.

Clear examples:

- "This rollout is insane, I am so ready."
- "That verse made me lose my mind."

## Hard Edge Cases

Some posts will sit between `analysis` and `hot_take`, especially when they include one piece of evidence but mostly rely on a bold claim. Decision rule: if the evidence would still support the claim after removing the emotional framing, label it `analysis`; if the evidence is vague, decorative, or cherry-picked without explanation, label it `hot_take`.

Some posts will sit between `hot_take` and `fan_reaction`, especially short negative comments. Decision rule: if the post makes a general claim about quality, ranking, or legacy, label it `hot_take`; if it is mostly immediate emotion, hype, disappointment, or a joke, label it `fan_reaction`.

I will document at least three difficult real examples during annotation.

## Data Collection Plan

For this simulation run, I will use mock Reddit-style posts and comments inspired by:

- `r/hiphopheads`
- Kendrick Lamar communities
- Drake communities
- Kanye West / Ye communities
- Travis Scott communities
- Tyler, the Creator communities

The dataset file is `data/synthetic_labeled_simulation.csv`. Each example is assigned exactly one label: `analysis`, `hot_take`, or `fan_reaction`.

Target distribution:

- `analysis`: about 65-75 examples
- `hot_take`: about 65-75 examples
- `fan_reaction`: about 65-75 examples

If one label is underrepresented, I will add more mock examples for that discourse type. For example, album discussion and review-style examples provide more `analysis`, while release-day and artist-community examples provide more `fan_reaction`.

## Evaluation Metrics

I will report overall accuracy because it gives a simple view of how often the model predicts the correct label. Accuracy alone is not enough because a model could perform well overall while failing on one label.

I will also report per-class precision, recall, and F1. F1 is especially useful because the project cares about all three labels, not just the most common one. I will include a confusion matrix to show which label boundaries the model struggles with.

## Definition of Success

The classifier will be successful if the fine-tuned DistilBERT model beats the Groq zero-shot baseline on the same test set and reaches at least 0.65 macro F1, with no individual class below 0.50 F1. For a real community tool, I would want stronger performance, around 0.75 macro F1 or better, plus careful review of mistakes before using it to moderate or rank posts.

## AI Tool Plan

### Label Stress-Testing

I will ask an AI tool to generate borderline hip-hop discussion examples between `analysis`, `hot_take`, and `fan_reaction`. If I cannot classify those examples consistently using the decision rules above, I will revise the label definitions before finishing annotation.

### Annotation Assistance

I may use an AI tool to suggest preliminary labels for some examples, but I will manually review and correct every label. If I use AI pre-labeling, I will disclose it in the README and note that final labels were human-reviewed.

### Failure Analysis

After model evaluation, I will use an AI tool to look at misclassified examples and suggest possible error patterns. I will verify those patterns myself by rereading the examples before including them in the final evaluation report.
