---
name: preregistered-scientific-research
description: Use when planning or running experiments, interpreting unexpected findings, reviewing evidence or deciding what to test next. Record predictions before seeing the results and use them to judge what the experiment actually established.
---

# Preregistered scientific research

An agent can often give a convincing explanation for either outcome of an experiment. Before you run it, write down which outcome you expect, why you expect it and what you would conclude if the opposite happened.

## Planning the next experiment

Start with the observation that prompted the question. Read the earlier work so you know which explanations the team has already considered and which results helped shape them.

Suppose a longer search finds a model that scores better on the examples used to select it and worse on a test set from a different population. Overfitting seems plausible. The model might also have learned a pattern that holds in the original population and changes in the new one. Both explanations fit the result we already have.

A useful next experiment is to compare the same two models on fresh examples from the original population. If the later model still wins there, at least some of its gain generalizes. If it loses there too, the change in population alone cannot explain the reversal. The [worked example](references/worked-example.md) shows what to do when the comparison is too close to call.

Look for that distinction in the user’s own problem. If every plausible outcome would lead you to the same conclusion, change the experiment while you still have the chance.

## Before you run it

Save a [short plan](assets/study-record.md) in the project’s research log or, if you only have the conversation, in a message before the first measurement. A colleague reading it should be able to repeat the comparison, tell which result would change your mind and recognize when the evidence is too weak to decide.

If you are exploring where a method fails, describe what you will examine and when you will stop. You can use those observations to develop a hypothesis and reserve fresh evidence to test it.

## Interpreting the result

Report what you predicted alongside what you observed. Explain how much uncertainty remains and which explanations the comparison could rule out. Keep the original plan and the results of failed attempts. If a control failed or you changed the procedure, record what you knew at the time and how that affects the conclusion.

**An explanation that first occurred to you after seeing the result becomes a hypothesis for the next experiment.** Write down what it predicts on fresh evidence before testing it. The same rule applies when another agent made the discovery. When reviewing completed work, check which predictions were actually recorded before the measurements.

Daniel Lakens explains [why timing matters](https://lakens.github.io/statistical_inferences/13-prereg.html#the-value-of-preregistration), [how to report deviations](https://lakens.github.io/statistical_inferences/13-prereg.html#deviating-from-a-preregistration) and [when to explore](https://lakens.github.io/statistical_inferences/13-prereg.html#sec-readytopreregister).
