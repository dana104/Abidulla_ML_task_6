# Task 6 report

Student ID: 3113 
Variant:1

## Part A — Who will leave?

1. Columns used, and every column left out with its reason: 
Used columns: "support_calls_90d", "outages_90d", "late_payments_12m", "plan", "contract", "age", "city", "monthly_fee_tg","tenure_months", "data_used_gb". Reason why I used these columns: I kept "customer_id" to record the results and used "churned" as the training target. Left column: "days_since_last_login" because in the training set it was calculated after the churn period while in the test set it was based on the snapshot date. 
2. My estimate of precision at 10 %, and how I got it: I got an estimate : 0.540 or 54%. First, i divided the data into 5 parts and every part had approximately the same proportion of clients who left in each part. Every time, one by one  I trained model on the 4 parts and left 1 part for for validation. And in each validation fold I left , I looked at how many clients from the top 10% by risk actually left then averaged the resulting proportions.
3. One limit of my model: The estimate i found only using June clients. If by September the customers behaviour will change   the share of  those who left  those whom the model ranks highest may  be different from 54%.

## Part B — Customer types, and records to check

1. What I did to the columns before clustering, and why: I used 5 indicators: monthly expenses, internet traffic volume, call minutes, days spent in roaming , number of top‑ups. For grouping i didnt use customer_id and account_number because they are identifiers. Limit was from 1 to 99 percentiles, so that  individual outliers would have less impact on the groups. Then I standardized the indicators so that, for example, call minutes wouldnt have greater impact on the grouping than the number of top‑ups just because minutes are usually written in larger numbers.
2. How I chose the number of groups, and one line per group: First i compared the results of K means for groups from 2 to 8, then selected 4 groups with the highestsilhouette score : 0.5444
Segment 1. The most mobile internet - median 40GB
Segment 2. The lowest expenses - about 2,983 tenge, little internet - 4 GB 
Segment 3.The most calls — about 902 minutes
Segment 4.The highest number of days spent in roaming -  9 days and 6 top‑ups.
3. How I decided which records are suspicious: 
Compared the each clients original value with the medians of their group. I used the largest relative deviation as each customer's score and saved the 40 customers with the highest scores in "unusual.csv".


## Part C — Support messages

1. My estimate of macro-F1, and how I got it: After removing the service labels my estimate of macro - F1 was 0.833. I divided the requests into 5 parts so that  the share of topics was approximately equal.Step by step Then I trained the model on four folds and predicted the remaining fold, repeating this for all five folds. F1 I calculated separately for each topic and took the avarage. 
2. -Network — “weekend want,” “case already,” and “service nothing.” Based on these phrases, it is difficult to understand what network issue is being referred to.
- Account — “case have,” “to,” and “arrives my.” Their connection to questions about the account is not obvious.
- Billing — “payment,” “service it,” and “was.” The word “payment” directly indicates a question about payment.
- Device — “team it,” “router,” and “afternoon same.” The word “router” indicates equipment.
Before the cleanup, service codes, such as “K4” and “T9,” were among the most important features. After their removal, the macro-F1 score decreased from 0.989 to 0.833. This shows that the codes helped the model identify topics during verification.


