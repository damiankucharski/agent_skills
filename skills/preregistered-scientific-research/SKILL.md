---
name: preregistered-scientific-research
description: Plan, run, interpret or audit scientific investigations in any field. Use for hypotheses, experiment requests, replications, unexpected results and decisions about the next study. Record predictions and decision rules before collecting or inspecting the evidence that will test them. For predictive modeling, combine with ml-experimental-design when available.
---

# Preregistered scientific research

Before you run a study, write down what you expect to observe and which finding would change your mind. If the same explanation can accommodate every outcome, design a sharper comparison.

## Establish what is still unknown

Read the research log, prior plans, results and any relevant primary sources. Check what the user, collaborators and previous agents have already seen, including aggregate scores and selection decisions. Record gaps in that history. A new agent or a new analysis of the same observations does not make the evidence independent.

Choose the mode that matches the question.

- **Exploration or pilot.** State the question, what the pilot will measure, the budget and which decision it will inform. Use it to learn about feasibility, plausible effects or failure modes. Carry any new explanation forward as a prediction for a fresh test.
- **Confirmation.** Identify the untouched observations or other independent evidence, then save the plan below before collection or access to the relevant outcomes. For existing data, document who has seen what and how the analysis was chosen.
- **Review of completed work.** Find the plan that existed at the time. If none survives, describe the evidence and its limits, then propose a prospective check. Never backdate a prediction.

## Make the prediction testable

Use the [study record](assets/study-record.md) for a substantive experiment. A short investigation can fit in a few lines if another researcher could execute it and reach the same decision. For an example, see [testing a documentation change](references/worked-example.md).

1. Specify the population, claim and effect of interest. Explain why the effect would matter. For a mechanism claim, write the strongest plausible rival explanation and a comparison where their predictions differ.
2. Describe the intervention, baseline, controls and measurements. Check that the manipulation actually changes the intended property. Identify the independent unit and any dependencies. A more precise measurement of the wrong quantity cannot settle the question.
3. Predict the direction and, where justified, the magnitude or ordering of effects. Write the conclusion and next action for support, contradiction, ambiguous evidence and failed controls **before running**. If the rivals make the same prediction, narrow the claim or change the experiment.
4. Specify how observations become a result. Resolve choices about sampling, stopping, exclusions, missing data, repeated looks, multiple comparisons and uncertainty. Justify statistical thresholds with the application and design. For a deterministic claim, specify the domain, exact check or counterexample and what cases remain uncovered.
5. Try to break the plan with hypothetical results. Could two analysts choose different metrics or exclusions and both claim they followed it? Could a broken intervention pass? Resolve these issues while the outcomes are still hidden.

## Preserve the order of events

Save the dated plan in the project's research log with a stable identifier and the code and data versions. If only chat is available, put the plan in a visible message before executing. A local note or Git commit is an internal record. Claim public registration only when a registry record exists. Respect the project's sharing permissions.

For a series of experiments, distinguish the fixed comparisons from the decisions you intend to make adaptively. Keep one ledger of tried variants, including trials run by other agents. If the next question depends on this result, write the next plan after closing this round and before opening its new evidence.

When the plan is ready and the user requested execution, proceed within the agreed budget. Preserve raw outputs, failures and the exact run instructions. Link each run to the original plan. If an assumption fails, record what changed, when, why, which outcomes were visible and how the change affects the inference. Keep the original result where meaningful. Explain why an invalid analysis was abandoned.

## Draw the narrowest justified conclusion

Report the original prediction beside the observation, uncertainty and control results. Apply the saved decision rule even when the result disappoints. Distinguish an interval that rules out a useful effect from one too wide to decide. A successful prediction supports a mechanism only to the extent that the design separates it from its rivals.

If a surprise suggests a mechanism, label it a new hypothesis. Describe one observation on which it disagrees with a rival and start a new record before collecting that evidence. When the evidence is inconclusive, identify whether the next step requires a better measurement, a stronger control or greater precision. Stop when the budget is spent or no available comparison can resolve the question.

For a handoff, leave the plan, deviations, results, unresolved alternatives and remaining untouched data together. Include null results and abandoned attempts.

## Methodological basis

Daniel Lakens, [Preregistration and Transparency](https://lakens.github.io/statistical_inferences/13-prereg.html), especially §§13.2, 13.5–13.7, discusses what makes a test informative, how to disclose changes and when exploration is appropriate. The handoff procedure above adapts those ideas to work shared across agents.
