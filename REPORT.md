# Says who? — current status

## Test questions

`questions.csv` contains 10 original questions and 3 reserved questions. The originals include directly answerable cases, cases where a relevant fact is missing, and two delivery-threshold conflicts. The reserved set has one case of each type and has not been run. The supplied headphone scenario is not in the CSV.

Expected responses and policy IDs were recorded before any completed baseline run. The initial question sets are in the Git history.

## Baseline investigation

The required Gemini baseline could not be completed. Google AI Studio reports an age restriction, and Google's Gemini API terms require API users to be at least 18. The attempted run saved only the header in `results/baseline.csv`; it contains no replies. No baseline failure has been counted or repeated, and no changed-detail variants have been run. The headphone scenario illustrates a conditional-policy error, but it is excluded from the tests and has not been measured in this run.

## Fix

`main.py` uses one model call with a general evidence checklist. It tells the chatbot to check policy scope and conditions, request facts that could change the answer, report unresolved conflicts with policy IDs, and avoid adding facts absent from the documents. It does not refer to a specific question or policy number.

The offline `demo` mode passes its format/call-count check. That mode returns a mock reply and does not assess answer quality.

## Comparison and scores

The original and reserved comparisons have not been run. There are no before-and-after labels or scores; the scoring command requires real Gemini result rows. The reserved questions remain unrun.

## Limitation

The fix is a prompt instruction, so a model may still overlook a condition or conflict. Its effect has not been measured on this dataset.

## AI assistance

AI assistance was used to draft the original and reserved questions, the answer prompt, and this report. No Gemini API calls completed for this project.
