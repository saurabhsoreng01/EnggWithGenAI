# Assignment 1: Detecting Scientific Conflicts with Prompting

Engineering with Generative AI, RPTU, WS 2026/27.

The notebook gives a model the text of two papers that disagree and asks it to name the conflicting claim, classify the conflict type and explain it. It compares three prompting strategies on three paper pairs, using the same paper text for every strategy.

## Paper pairs

| Pair | Paper A | Paper B | Field | Gold type |
| --- | --- | --- | --- | --- |
| soreng-pair1 | Reinhart & Rogoff 2010, *Growth in a Time of Debt* | Herndon, Ash & Pollin 2013, *Does High Public Debt Consistently Stifle Economic Growth?* | Economics | replication_failure |
| soreng-pair2 | Nielsen, Guffanti & Sarkar 2016, *Marginal evidence for cosmic acceleration from Type Ia supernovae* | Rubin & Hayden 2016, *Is the expansion of the universe accelerating? All signs point to yes* | Cosmology | methodological_disagreement |
| soreng-pair3 | Gilovich, Vallone & Tversky 1985, *The Hot Hand in Basketball* | Miller & Sanjurjo 2018, *Surprised by the Hot Hand Fallacy?* | Psychology / statistics | contradictory_results |

Gold labels (claim, type, explanation) were written by hand before any model was run. They are in the `GOLD` dictionary in the notebook.

## Strategies

- **zero_shot:** instruction, the six conflict-type definitions, the two paper texts, and the JSON format.
- **few_shot:** the same prompt plus one worked example (an invented drug-trial pair of type `effect_size_disagreement`, which is not the gold type of any of the three pairs).
- **structured_comparison:** the same prompt, but the model first compares claim, evidence and conditions of both papers, then returns only the final JSON.

Each answer is JSON with `conflicting_claim`, `conflict_type` (one of the six types) and `explanation`.

## Repository layout

```
notebooks/Assignment1_Prompting.ipynb   all code: paper texts, gold labels, prompts, model calls, evaluation
outputs/                                9 JSON files: <pair>__<strategy>.json (prompt, raw reply, parsed JSON)
results/results.csv                     results table: one row per pair x strategy
requirements.txt                        groq, deepeval
```

## How to run and reproduce the outputs

1. Open `notebooks/Assignment1_Prompting.ipynb` in Google Colab.
2. Create a free Groq API key and add it as a Colab secret named `GROQ_API_KEY` (or paste it when the notebook asks).
3. Run all cells from top to bottom. The notebook installs the packages itself (`pip install groq deepeval`).
4. The cell "Call the model and parse the JSON" makes the 9 model calls (3 pairs x 3 strategies) and writes one file per call to `outputs/`.
5. The evaluation cells build the results table and save it to `results/results.csv`.

Settings: model `openai/gpt-oss-120b` on Groq, temperature 0, `reasoning_effort="low"`, `max_completion_tokens=2048`. If that model fails, the notebook falls back to `qwen/qwen3.8-27b`. The `model` field in each output file shows which one answered.

Temperature 0 makes the answers very close between runs, but Groq does not guarantee identical output, so a re-run can differ slightly in wording or, rarely, in the chosen type.

## Evaluation

- **Conflict type:** compared automatically with the gold label (`type_correct`).
- **Conflicting claim:** true/false, scored by hand against the gold claim.
- **Explanation:** 1 (wrong) to 5 (as good as the gold explanation), scored by hand.

The manual scores are set in the `MANUAL` dictionary in the evaluation cell. An optional Gemini judge cell exists but is switched off (`RUN_JUDGE = False`), and the reported scores do not use it.

## Results

| Strategy | Type accuracy | Claim accuracy | Mean explanation score |
| --- | --- | --- | --- |
| zero_shot | 0.67 | 1.00 | 3.67 |
| few_shot | 1.00 | 1.00 | 4.00 |
| structured_comparison | 0.67 | 1.00 | 3.33 |

Both zero_shot and structured_comparison labelled pair 2 `contradictory_results` instead of `methodological_disagreement`. See the report for the failure-case discussion.
