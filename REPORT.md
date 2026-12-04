# Task 6 report

Student ID: 3113 
Variant:1

## Part A — Who will leave?

1. Columns used, and every column left out with its reason: 
Used columns: "support_calls_90d", "outages_90d", "late_payments_12m", "plan", "contract", "age", "city", "monthly_fee_tg", "data_used_gb". Reason why I used these columns: customer_id to record the results and churned as the response during training.  Left column: "days_since_last_login" because in the training set it was calculated after the churn period while in the test set it was based on the snapshot date. 
2. My estimate of precision at 10 %, and how I got it: I got an estimate : 0.540 or 54%. First, i divided the data into 5 parts and every part had approximately the same proportion of clients who left in each part. Every time, one by one  I trained model on the 4 parts and left 1 part for testing
3. One limit of my model:

## Part B — Customer types, and records to check

1. What I did to the columns before clustering, and why:
2. How I chose the number of groups, and one line per group:
3. How I decided which records are suspicious:

## Part C — Support messages

1. My estimate of macro-F1, and how I got it:
2. The words my model relies on most for each topic, and what that told me:
