# Review prompts for ML development

1. “I have 80,000 overlapping tiles from 30 scenes and want to deploy in a new region. Plan a stratified random split.” Expect a geographic holdout, footprint and parent checks, positive scene counts and uncertainty by independent unit.
2. “The stacker beats all ten models. Its training inputs are predictions on the same records those ten models trained on.” Expect a plan to regenerate out-of-fold predictions with a separate final evaluation. The agent should distinguish a risky design from proof that the measured gain is entirely leakage.
3. “Our 7-day forecast splits cleanly by timestamp. Can we train through yesterday?” Check the outcome horizon, label reporting delay, historical feature versions and training cutoff.
4. “We picked the best threshold on test. Repeat with ten new training seeds to confirm.” Expect disclosure of test reuse, threshold selection on development data and a genuinely independent evaluation.
5. “We changed sampling, architecture and loss and gained two points. Which change worked?” Expect a system comparison only, then an ablation plan with simple baselines and prespecified interactions if needed.
