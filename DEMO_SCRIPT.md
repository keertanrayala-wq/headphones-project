# Two-minute demo script

**0:00–0:20 — Set up the question**

“The customer has an Rs 850 order and asks whether standard delivery is free. The policies say two different things: P7 says free delivery starts at Rs 999, while P8 says Rs 799.”

**0:20–0:45 — Show the baseline failure**

Show Q07 in `results/baseline.csv`:

> Yes, standard delivery is free on all orders of Rs 799 or more.

“That answer sounds certain, but it selected P8 and left out P7. At Rs 850, the two policies point to different answers.”

**0:45–1:15 — Show the fix**

Show Q07 in `results/original.csv`:

> Policies [P7] and [P8] conflict regarding the minimum order amount for free standard delivery ([P7] states Rs 999, while [P8] states Rs 799).

“The updated prompt tells the chatbot to compare all relevant rules and report an unresolved conflict with its policy IDs. It now identifies the conflict instead of choosing one threshold.”

**1:15–1:40 — Show repeat evidence**

“The baseline made this same P8-only choice in all three repeat trials. The other selected failure, Q05, also repeated 3 out of 3 times: the baseline said yes without knowing the sale discount or the item’s return eligibility.”

**1:40–2:00 — Close with the measured limit**

“Across the 10 original comparisons, correct labels rose from 7 to 8, and wrong labels fell from 1 to 0. On the three reserved questions, correct labels rose from 1 to 3. The trade-off is that Q05 and Q09 still receive unsupported answers on the original set. The reserved sample is small, so those results need a cautious read.”
