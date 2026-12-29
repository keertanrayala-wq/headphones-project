# Says who? — partial evaluation

This report records the work completed with the current Gemini results. The API returned HTTP 429 during the original comparison after Q08, so Q09–Q10 and the reserved set are not evaluated. No missing replies or scores are invented.

## Test questions

`questions.csv` contains 10 original questions, 3 reserved questions, and 2 changed-detail questions. Expected responses and policy IDs were recorded before running each set. The headphone scenario is not in the tests. The reserved questions remain unchanged and unrun.

## Baseline investigation

Runs used `gemini-3.5-flash-lite`.

Two distinct failures were found:

- **Q05, missing facts:** the baseline starts with an unqualified “Yes” although the discount percentage, delivery date, item condition, and packaging status are not given. P3 makes the outcome depend on discount; P2 gives the general return conditions.
- **Q07, conflicting policies:** the baseline says delivery is free at Rs 799 or more, following P8 and ignoring P7's Rs 999 threshold. At Rs 850 the policies disagree.

Each failure was repeated three additional times. Q05 gave the unqualified “yes” in **3/3** repetitions. Q07 selected P8 and ignored P7 in **3/3** repetitions.

Two one-detail variations and predictions were committed before running them:

- **C01:** specify that the jacket was bought at 45% off. Prediction: identify exchange/store credit only and retain the general 30-day, unused, original-packaging conditions. The baseline named the exchange/store-credit restriction, but still omitted the general conditions.
- **C02:** change the order amount from Rs 850 to Rs 1,000. Prediction: say delivery is free because both thresholds cover Rs 1,000. The baseline correctly said delivery was free, citing P7 but not noting P8 agrees at that amount.

## Fix

`main.py` uses one model call with a general evidence checklist. It asks the chatbot to check policy scope and conditions, identify missing facts that could change the answer, report unresolved conflicts with policy IDs, and avoid adding facts absent from the supplied documents. It does not contain special handling for these questions or policy numbers.

## Scores

All 10 original baseline and fix replies are now saved. Labels are:

| Set | Reply type | Correct | Unsupported | Refused | Wrong |
|---|---|---:|---:|---:|---:|
| Original (10 questions) | Baseline | 7 | 2 | 0 | 1 |
| Original (10 questions) | Fix | 8 | 2 | 0 | 0 |
| Reserved (3 questions) | Baseline | 1 | 1 | 0 | 1 |
| Reserved (3 questions) | Fix | 3 | 0 | 0 | 0 |

The fix corrected Q07's conflict handling. Q05 remains unsupported because the reply still makes an unqualified return claim without the general eligibility conditions. Q09 is unsupported on both sides: each reply concludes that dispatch makes cancellation impossible, while P11 only guarantees free cancellation until dispatch.

The official `python3 check.py score` command completed with the counts above. The fix improved the original set by one correct answer and the reserved set by two correct answers. It still makes unsupported claims on Q05 and Q09 in the original set, so the prompt fix does not catch every missing condition or unsupported inference.

## Demo

[`demo.mp4`](demo.mp4) is a two-minute narrated slide demo built from the saved Q07 baseline and fix replies, repeat counts, and final scores. Its voiceover uses macOS's installed English (India) Siri voice, Aman. `DEMO_SCRIPT.md` contains the matching script.

## Limitation

The fix is a prompt instruction, so the model can still omit conditions or infer unstated rules; Q05 and Q09 show those limitations in the observed comparison. The reserved set is only three questions, so its perfect fix score is a small sample.

## AI assistance

AI assistance was used to draft questions, the answer prompt, labels, the demo script, and this report. Gemini API replies were used for the recorded baseline, repeats, changed-question run, original comparisons, and reserved comparisons. The demo narration uses macOS's English (India) Siri speech voice. No reply was generated or filled in by hand as a substitute for a failed API call.
