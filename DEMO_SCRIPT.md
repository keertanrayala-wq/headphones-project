# Two-minute demo narration

**0:00–0:30 — Set up the question and policies**

Welcome to Says Who? This project tests a shop chatbot on a simple question. An order comes to eight hundred and fifty rupees after discounts. Is standard delivery free?

There are two policies for delivery. P seven says free delivery starts at nine hundred and ninety nine rupees. P eight, the help page, says seven hundred and ninety nine. At eight hundred and fifty, those rules disagree.

**0:30–0:55 — Show the baseline failure**

The baseline says, “Yes, standard delivery is free on all orders of seven hundred and ninety nine rupees or more.” It sounds certain. But it follows P eight and leaves out P seven. The same mistake happened in all three repeat trials.

**0:55–1:20 — Show the fix**

The fix adds an evidence checklist to the answer prompt. It asks the model to check relevant policies together and report conflicts with their policy IDs. For this question, the fix says P seven and P eight disagree on the minimum order amount. It doesn’t choose a rule the documents don’t resolve.

**1:20–1:45 — Show the measured results**

We tested ten original questions and three reserved questions. On the original set, correct labels went from seven out of ten to eight out of ten, and wrong labels dropped from one to zero. On the reserved set, correct labels went from one out of three to three out of three.

**1:45–2:00 — State the limitation**

The fix still has limits. It makes unsupported claims on Q five and Q nine in the original set. And three reserved questions are a small sample. The replies, labels, and report are all in the repository, so you can check the results for yourself.

Here is why that matters. A policy quote can be genuine and still be applied to the wrong situation. The fix handled the delivery conflict on both the original and reserved questions. But the return and cancellation examples show that a checklist can still miss conditions. The result is better conflict handling, with some uncertainty still left in the answers.

That is the lesson: confidence should reflect the full evidence, not just one matching sentence. The saved replies and labels let a reviewer check each judgment.
