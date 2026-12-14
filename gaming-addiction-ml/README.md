# Predicting Gaming Addiction with Machine Learning

Machine learning project (FML CIE-3), April 2026. Team: Zainab and Varsha B S Acharya.

## The question

Can a person's gaming addiction level be predicted from their gaming habits and health? This kind of model could help flag people at risk early.

## Data

50,000 records from the Gaming Mental Health dataset (Kaggle), with 7 features: daily gaming hours, weekly sessions, stress level, anxiety score, academic performance, sleep hours and exercise hours. 40,000 records were used for training and 10,000 held out for testing.

## Models compared

| Model | MAE | MSE | R² (test) | Training time |
|---|---|---|---|---|
| **SVR** | **0.766** | **0.925** | **0.797** | 55 s |
| Linear Regression | 0.769 | 0.934 | 0.794 | 0.01 s |
| Random Forest | 0.777 | 0.942 | 0.793 | 29 s |
| Decision Tree | 1.103 | 1.955 | 0.570 | 0.5 s |

## What we found

- **SVR was the most accurate**, and its training and test scores were almost the same, so it did not overfit.
- **The Decision Tree overfit badly.** It scored a perfect 1.0 on training data but only 0.57 on new data.
- **Linear Regression came very close to the best** while training thousands of times faster, which shows simple models are worth trying first.

📄 [Full project report (PDF)](report.pdf)
