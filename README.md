# What makes customers give one star? Classifying reviews with an LLM

**Python · LLM (Gemini API) · Text classification · Customer experience**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luciallf/customer-reviews-llm/blob/main/notebooks/reviews_llm.ipynb)

> **Result:** late deliveries explain 42.7 % of 1-2 star reviews: 62 % of late orders get 1-2 stars, against 9 % of on-time ones. _[fill in after the LLM run: what the other 57 % complain about, and how reliable and cheap the classification was]_

## Business questions

The customer experience team of Olist, a Brazilian marketplace, reads reviews by hand. I want to answer:

1. How much of the bad reviews is explained by late deliveries?
2. When delivery is on time, what are customers complaining about?
3. Can an LLM classify complaints reliably and cheaply enough to do this every month?

## Data

[Olist Brazilian E-Commerce](https://github.com/olist/work-at-olist-data) (MIT licence): 99,224 reviews (41,000 with a written comment, in Portuguese) and 99,441 orders with promised and real delivery dates, 2016-2018. The notebook downloads it directly.

## Method

| Step | What it does |
| --- | --- |
| 1. Delays vs score | Joins reviews with orders and compares review scores by days late (no AI) |
| 2. LLM classification | 1,500 random 1-2 star reviews with text → Gemini assigns one of 7 complaint categories and a one-line English summary, 25 reviews per request, JSON output, temperature 0 |
| 3. Validation | Checks the LLM's delivery labels against the real delivery dates: an objective test without manual labelling |
| 4. Complaint mix | Share of each complaint, overall and for orders delivered on time |

Categories: late delivery, not received, wrong or missing item, damaged or defective, quality not as described, seller or support, other.

## Results

![Share of 1-2 star reviews by delivery delay](images/delay_vs_score.png)

| Finding | Evidence |
| --- | --- |
| Delay destroys ratings | 1-2 star share: 9 % when delivered 7+ days early, 32 % at 1-3 days late, 68 % at 4-7 days late, 80 % at 8-14 days late |
| Late or missing orders explain 42.7 % of bad reviews | 14,575 reviews with 1-2 stars; 6,410 late orders average 2.3 stars vs 4.3 on time |
| _What on-time bad reviews are about_ | _…_ |
| _LLM reliability_ | _…_ |
| _Cost and time_ | _… tokens, … minutes on the free tier_ |

## Recommendation

_[fill in after the LLM run]_

## How to run it

1. Open the notebook in Colab with the badge above.
2. Create a free API key in [Google AI Studio](https://aistudio.google.com/apikey) and add it in Colab's 🔑 Secrets panel as `GEMINI_API_KEY`.
3. **Runtime → Run all**. The classification takes about 5-10 minutes and is saved to `data/classified_reviews.csv`, so it is not paid twice.

## Limitations

- One main category per review; some reviews mention several problems.
- The sample is 1,500 of 14,575 bad reviews: shares have a margin of error of about ±2.5 points.

---
Lucía López Fuentes · [LinkedIn](https://linkedin.com/in/luciallf) · [Portfolio](https://luciallf.github.io)
