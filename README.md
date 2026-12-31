# Task 5: Travel.pk FAQ Chatbot

A simple chatbot that answers questions about flights, Umrah, visas and refunds, and says **"I don't know"** when it has no answer.

> Student project, not an official Travel.pk product.

## Data source
- `faqs.csv`: 29 FAQs (including 2 contact FAQs). Answers are paraphrased from public pages, checked on 31 December 2026:
  [home](https://travel.pk/), [refund policy](https://travel.pk/refund-policy/), [Umrah](https://travel.pk/umrah/), [visa](https://travel.pk/visa/).
- **Made-up data:** the `variants_made_up` column in `faqs.csv` and every row of `test_questions.csv` were written for this project (with AI help).
- No passwords, API keys or customer data are used.

Fees, rules and health requirements change. Confirm them on the official source.

## Method
1. TF-IDF on each question and its variants (word 1-2 grams and character 3-5 grams).
2. Cosine similarity picks the closest FAQ (60% word, 40% character).
3. Below a threshold (chosen on 14 validation questions) the bot says "I don't know".
4. It also says "I don't know" if the question has an important word not found in the FAQs.

## Results
| Question set | Bot | Answered correctly | Refused correctly | Overall |
|---|---|---|---|---|
| test (24) | score only | 15/16 | 3/8 | 75% |
| test (24) | score + word check | 14/16 | 8/8 | 92% |
| fresh test (18) | score only | 10/10 | 2/8 | 67% |
| fresh test (18) | score + word check | 10/10 | 7/8 | 94% |

The word check was added after seeing the mistakes on the first test set, so the **fresh test** result is the fairer one.

## Limitations
- The test sets are small and made-up, and their author knew the FAQs. Real users would likely score lower.
- The word check can refuse valid questions that use different words (for example "purchase" instead of "buy").
- It can still answer wrongly: "how much does a 21 day umrah cost" was matched to a visa fee.
- English only, and no conversation memory.

## How to run
1. Open [Google Colab](https://colab.research.google.com) and upload `travel_pk_faq_chatbot.ipynb`.
2. Choose **Runtime > Run all**.
3. When asked, upload `faqs.csv` and `test_questions.csv`.
4. Type questions in the last cell. Type `quit` to stop.
