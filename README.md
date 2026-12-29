# Says who? — policy chatbot evaluation

This project checks whether a policy-answering chatbot stays accurate when a rule has conditions, the customer leaves out a key fact, or two policy statements disagree. It compares a simple baseline prompt with an evidence-aware answer prompt using Kettle & Co.'s fictional shop policies.

**Demo:** [Watch the two-minute narrated demo](demo.mp4). It shows the saved Q07 baseline failure, the evidence-aware fix, repeat evidence, and final scores. The voiceover uses macOS's installed English (India) Siri voice.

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
- In the **10 original comparisons**, correct labels went from **7/10** for the baseline to **8/10** for the fix. The fix corrected Q07's conflict handling. Q05 and Q09 remain unsupported.
- In the **3 reserved comparisons**, correct labels went from **1/3** for the baseline to **3/3** for the fix.

The original and reserved comparisons are complete, and `python3 check.py score` has been run. The reserved set is small, and the fix still makes unsupported claims on two original questions. See [`REPORT.md`](REPORT.md) for details and labels.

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
| [`demo.mp4`](demo.mp4) | Two-minute narrated demo video |
