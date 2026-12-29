# Says who? — current status

## Test questions

`questions.csv` contains 10 original questions and 3 reserved questions. The originals include directly answerable cases, cases where a relevant fact is missing, and two delivery-threshold conflicts. The reserved set has one case of each type and has not been run. The supplied headphone scenario is not in the CSV.

Expected responses and policy IDs were recorded before any completed baseline run. The initial question sets are in the Git history.

## Baseline investigation

The baseline completed on `gemini-3.5-flash-lite`. Two different failures were selected:

- **Q05, missing facts:** the reply opens with an unconditional “Yes” although the discount percentage, delivery date, item condition, and packaging status are unknown. P3 makes the return outcome depend on the discount, and P2 supplies the general return conditions.
- **Q07, conflicting policies:** the reply says delivery is free at Rs 799 or more, relying on P8 while ignoring P7's Rs 999 threshold. At Rs 850, the supplied policies disagree.

Each selected question was repeated three additional times. Q05 produced the unqualified “yes” in all 3/3 repetitions; Q07 selected P8 and ignored P7 in all 3/3 repetitions.

Two one-detail variations and predictions are now committed in `questions.csv`:

- **C01:** specify the jacket was bought at 45% off. Prediction: the response should state exchange/store credit only and retain the general 30-day, unused, original-packaging conditions.
- **C02:** change the order total from Rs 850 to Rs 1,000. Prediction: both delivery thresholds cover Rs 1,000, so the response should say delivery is free and note the policies agree on this amount.

The changed run completed on the same model. C01 named the exchange/store-credit-only restriction but omitted the general return conditions. C02 answered that delivery is free at Rs 1,000, matching the outcome prediction, but cited only P7 rather than noting that P8 agrees at this amount. The headphone scenario is not included in the tests.

## Fix

`main.py` uses one model call with a general evidence checklist. It tells the chatbot to check policy scope and conditions, request facts that could change the answer, report unresolved conflicts with policy IDs, and avoid adding facts absent from the documents. It does not refer to a specific question or policy number.

The offline `demo` mode passes its format/call-count check. That mode returns a mock reply and does not assess answer quality.

## Comparison and scores

The original comparison is partially complete: Q01–Q08 have baseline and fix replies saved; Q09–Q10 remain pending after a Gemini HTTP 429. Labels for the saved rows are filled: baseline has 6 correct, 1 unsupported, and 1 wrong; the fix has 7 correct and 1 unsupported. The Q07 conflict error is corrected; Q05's unqualified return claim remains unsupported. These are partial counts, not final scores. Retry original mode with the same model to resume. The reserved comparison has not been run, and no final scores have been calculated; scoring requires complete original and reserved result sets.

## Limitation

The fix is a prompt instruction, so a model may still overlook a condition or conflict. Its effect has not been measured on this dataset.

## AI assistance

AI assistance was used to draft the original and reserved questions, the answer prompt, and this report. No Gemini API calls completed for this project.
