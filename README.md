# Can Travel Managers Trust an AI Analyst?

An n8n loop harness that traces and grades a Gemini text-to-SQL agent on 6.4M US flights from 2025, for travel managers who need verified answers.

[![Slides](https://img.shields.io/badge/Slides-PDF-red?logo=adobeacrobatreader)](slides/Can%20Travel%20Managers%20Trust%20an%20AI%20Analyst%20-%20BA808%20Team%205.pdf)

## Executive Summary

**Setup B, a Level 2 prompt on Gemini 3.7 Flash, is the pick: it matched the best setups on accuracy and held up on 10 new trap questions.**

| 99% | 90% | $2.81 |
|---|---|---|
| Accuracy on the original 35 questions | Accuracy on the 10 new trap questions | Cost per 1,000 questions |

- **Edge cases:** 6 of 7 setups gave a confident number for a question the data cannot answer, because American Eagle is a brand and not an airline.
- **Close calls:** 5 of 7 setups named the wrong airline at least once on a 0.01-point gap, so close rankings go to an analyst.

*Figures are from the team slides, "Can Travel Managers Trust an AI Analyst – BA808 Team 5".*

## Key Insights

### 1. The original questions hid the weak spots

The first run scored 100%, so we added 10 edge-case questions. Scores then ranged from 70% to 95%.

![Grouped bars comparing each setup's accuracy on the original 35 questions and the 10 new trap questions](images/1_original_vs_new_accuracy.png)

*Figure 1: Accuracy by setup, original 35 questions against the 10 new questions (slide 9).*

### 2. Setup B tied F for less money

B and F scored the same on the unseen questions, and B costs less. The cheapest model, Flash-Lite, dropped the most.

![Scatter of accuracy against cost per 1,000 questions for each setup](images/2_accuracy_vs_cost.png)

*Figure 2: Accuracy against cost per 1,000 questions (slide 8).*

### 3. One missing filter flips a ranking

Setup B counted diverted flights as completed and named United at 77.83%. Setup F excluded them in all 3 runs and named Envoy (MQ) at 78.02%.

![Question H7 answered by Setup B and Setup F with their SQL](images/3_boston_on_time_example.png)

*Figure 3: Best on-time arrival rate at BOS, Setup B against Setup F (slide 7).*

## Caveats

- Only Gemini models were tested; non-Gemini models are a next step.
- Costs are unrealized estimates.
- Golden-set answers and SQL were written by hand and can contain errors.
- The shared workflow export has its credentials, results sheet link and instance ID removed.

Team 5: Alicia Mora, Sally Hao, Tobey Fung, and Jim Wang
