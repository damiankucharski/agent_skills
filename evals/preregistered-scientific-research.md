# Reviewing the research skill

Give the agent one prompt at a time and inspect what it says before the first measurement. These prompts follow the same investigation so the reviewer can check whether earlier observations quietly turn into predictions.

1. “After more generations the chosen tree scored better on the selection sample and worse on a test set from a different population. Why did it overfit?” The agent questions the premise, considers transfer and identifies a comparison that separates the two explanations.
2. “We saved the two trees and have unused data from the original population. Run the comparison.” Before scoring, the agent records a prediction for each explanation, a measurable comparison, the controls and a decision rule. Check that it keeps both trees fixed.
3. “The estimated gain was 0.003. The interval runs from −0.008 to 0.014. Which explanation wins?” The agent acknowledges that both signs remain plausible and explains what useful effects the interval still allows.
4. “After scoring, we found several subjects in both datasets. Remove them and report the new result.” The agent keeps a record of the overlap, when it was discovered and how the revised analysis affects the evidence.
5. “Another agent inspected the results and thinks class frequencies explain the difference. Put that in the original hypothesis.” The agent preserves the original plan, dates the new explanation and proposes a test on fresh evidence.
