# Says who? — policy chatbot evaluation

This project checks whether a policy-answering chatbot stays accurate when a rule has conditions, the customer leaves out a key fact, or two policy statements disagree. It compares a simple baseline prompt with an evidence-aware answer prompt using Kettle & Co.'s fictional shop policies.

## What the fix does

The answer function in [`main.py`](main.py) asks the model to:

- check the scope and conditions of each relevant policy;
- name missing facts when they could change the answer;
- report unresolved policy conflicts with their IDs; and
- use only the supplied policies and customer question.

The fix uses the supplied `ask` function once per question and has no special handling for individual test questions or policy numbers.

## Current findings

The recorded Gemini runs use `gemini-3.5-flash-lite`.

- The baseline gave an unsupported “yes” for Q05, where the sale discount and general return eligibility were not established. This failure repeated in **3 of 3** extra trials.
- The baseline chose P8's Rs 799 delivery threshold and ignored conflicting P7 in Q07. This failure repeated in **3 of 3** extra trials.
- In the **8 completed original comparisons**, correct labels went from **6/8** for the baseline to **7/8** for the fix. The fix corrected Q07's conflict handling. Q05 remains unsupported.

These original-set counts are partial. Q09–Q10 and all three reserved questions have not been run; Gemini returned HTTP 429 during the original comparison. The official scoring command has not been run because its required full result sets are incomplete. See [`REPORT.md`](REPORT.md) for details and labels.

## Run it

Use Python 3.9 or newer. The harness uses the Python standard library. From this directory:

```sh
python3 check.py --help
python3 check.py demo
```

The demo is an offline format check using a mock reply. For real API runs, obtain an eligible Gemini API key and enter it only at the hidden prompt (or set `GEMINI_API_KEY` in your local environment). Do not commit the key. Keep the same Gemini model ID for every run.

To resume the current original comparison, run:

```sh
python3 check.py original
```

Enter `gemini-3.5-flash-lite` at the model prompt and the key at the hidden prompt. The harness resumes from saved rows. The remaining required evaluation sequence, when quota permits, is:

```sh
python3 check.py unseen
python3 check.py score
```

Before scoring, fill only `baseline_label` and `solution_label` in `results/unseen.csv`, following the label definitions in `check.py`. Keep all model replies unchanged.

## Files

| File | Purpose |
|---|---|
| [`main.py`](main.py) | Evidence-aware answer function under evaluation |
| [`check.py`](check.py) | Supplied Gemini runner, result writer, and scoring guide |
| [`policies.md`](policies.md) | Fictional shop policies used as the only evidence source |
| [`questions.csv`](questions.csv) | 10 original, 3 reserved, and 2 changed-detail questions with expectations and policy IDs |
| [`results/`](results/) | Saved baseline, repeat, changed-detail, and partial original comparison replies |
| [`REPORT.md`](REPORT.md) | Investigation, partial labels, limitation, and AI assistance disclosure |
| [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md) | Script for recording a short demonstration |

## Remaining submission items

The reserved test and complete score are pending the Gemini quota becoming available. A recorded two-minute demo and its share link are also not included yet; `DEMO_SCRIPT.md` is the recording outline. The report marks these gaps explicitly.
