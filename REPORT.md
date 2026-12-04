# Task 6 report

Student ID: 3113 
Variant:1

## Part A — Who will leave?

1. Columns used, and every column left out with its reason: 
Used columns: "support_calls_90d", "outages_90d", "late_payments_12m", "plan", "contract", "age", "city", "monthly_fee_tg", "data_used_gb". Reason why I used these columns: customer_id to record the results and churned as the response during training.  Left column: "days_since_last_login" because in the training set it was calculated after the churn period while in the test set it was based on the snapshot date. 
2. My estimate of precision at 10 %, and how I got it: I got an estimate : 0.540 or 54%. First, i divided the data into 5 parts and every part had approximately the same proportion of clients who left in each part. Every time, one by one  I trained model on the 4 parts and left 1 part for testing. And in each testing part I left , I looked at how many clients from the top 10% by risk actually left then averaged the resulting proportions.
3. One limit of my model: The estimate i found only using June clients. If by September the customers behaviour will change   the share of  those who left  those whom the model ranks highest may  be different (smaller,bigger) from 54%.

## Part B — Customer types, and records to check

1. What I did to the columns before clustering, and why: I used 5 indicators: monthly expenses, internet traffic volume, call minutes, days spent in roaming , number of top‑ups. For grouping i didnt use customer_id and account_number because they are identifiers. Limit was from 1 to 99 percentiles, so that  individual outliers would have less impact on the groups. Thn=en i normalized the indicators so that, for example, call minutes wouldnt have greater impact on the grouping than the number of top‑ups just because minutes are usually written in larger numbers.
2. How I chose the number of groups, and one line per group: First i compared the results of K means for groups from 2 to 8, then selected 4 groups with the highestsilhouette score : 0.5444
group 1. The most mobile internet - median 40GB
group 2. The lowest expenses - about 2,983 tenge, little internet - 4 GB 
group 3.The most calls — about 902 minutes
group 4.The highest number of days spent in roaming -  9 days and 6 top‑ups.
3. How I decided which records are suspicious: 
Compared the each clients original value with the medians of their group. And the largest relative deviation was 40 clients with the highest scores in "unusual.csv"  which seemed suspicious.


## Part C — Support messages

1. My estimate of macro-F1, and how I got it: After removing the service labels my estimate of macro - F1 was 0.833. I divided the requests into 5 parts so that  the share of topics was approximately equal.Step by step i trained model in each part while training it on  the other 4.Then F1 I calculated seperately for each topic and took the evarage. 
2. The words my model relies on most for each topic, and what that told me:
Topic of Network - "weekend want", " case already", "service nothing"
Topic of Account - "case have", "to" ,  "arrives my"
Topic of Billing - one of the most important words were "payment" 
Topic of Device - " router", Its easy to associate them with payment and equipment
Its harder to understand from these phrases why the model chose the topic. Before cleaning service codes were among the most important features. After removing them macro-F1 decreased from 0.989 to 0.833.

