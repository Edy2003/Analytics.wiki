# Churn Modelling in Dell [link to dataset](https://www.kaggle.com/datasets/shubh0799/churn-modelling/data)
# [Link to dashboard](https://public.tableau.com/views/Dellsanalytics/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
## The dataset is the details of the customers in a company. The column are about it's estimated salary, age, sex, etc. Aiming to provide all details about an employee.
In this analysis, I tried to reflect some of the main metrics in product analysis, such as churn rate, % of active members, balance rate, and gender prevalence. In my opinion, these metrics help to understand who exactly your target audience is

Before starting work, I analysed the dataset for empty fields and outliers. This helped to balance the data and make the graphs smoother in the future.

For the first visualisation, I calculated the churn rate (by dividing the amount of users who left the company by the total number of users). I also decided to divide users by geo for a clear example. This made it clear in which country the percentage of these users is the highest.
### Churn rate by Geo
![image](https://github.com/user-attachments/assets/f6204147-dde9-44e2-9ea0-b4c96e6df02e)

In the second visualisation, I decided to show the ratio of active users to the total number of users. I made this ratio by the age of users, which made it possible to clearly understand the most active target audience.
### Active users
![image](https://github.com/user-attachments/assets/0543dc07-24b1-4676-894b-60c55d991a72)

I decided to remove the numbers from this graph for a cleaner picture. They are displayed in an interactive line on the dashboard.
### KPIs
![image](https://github.com/user-attachments/assets/fccf6f0c-5182-4612-a5ee-db9f0f743984)

For a clear display of the sex ratio. I created a pie chart that displays this metric in percentage and number.
### Sex ratio
![image](https://github.com/user-attachments/assets/fddc4f31-3a1f-4448-a745-96b79c4c1685)

In the third visualisation, I decided to make a scatter plot that would show the account balance in relation to the credit score. This visualisation also helps to understand the solvency of the audience by dividing it by age.
### Balance rate
![image](https://github.com/user-attachments/assets/9f18ce1c-3716-44d4-9f47-74cf15aea201)

Finally, I grouped all the charts into an interactive dashboard for easy analysis.
### Dashboard
![image](https://github.com/user-attachments/assets/93b308b0-99cd-40f6-b3c5-254a9c3a84b8)

### Based on our analysis, we can say that:
1. The most active and plateaued audience is men aged 28-40
2. The largest audience loss is in Germany - 32.4%
3. 

This is due to a small number of active users and low credit scores.
Also, strong competition with local brands and manufacturers.
German consumers traditionally trust local brands