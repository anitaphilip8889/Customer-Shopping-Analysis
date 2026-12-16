# customer-shopping-analysis


This project was created in a jupyter notebook using python and python libraries like pandas,numpy and seaborn to create an analytics project about customer shopping behavior 
through different demographics. 

## Motivation:
When I was brainstorming on what data I wanted to visualize and understand, I thought most commonly about how the current climate centers alot on consumer culture
and spending habits. So my goal became to find dataset that many observations with an equal parts of quantitative and qualitative data to analyze different spending habits.
After some searching through kaggle I found one that pleased me, unfortunately this data lacks information about its original source and gives no accreditation, from assumptions
its either synthetic data or its from an ecommerce/supplier from istanbul.

## Link to dataset: https://www.kaggle.com/datasets/mohamedhany777/customer-shopping-data

This project was broken down into four stages as follows

## STAGE 1:
For stage one we simply had to find a dataset with enough observations from 100s to 100,000, that had both numerical and categorical columns. When it came to working in a 
notebook we had freedom to choose the platform whether it be Google Colab, DeepNote, Anaconda Cloud, etc. I choose jupyter notebook because of experiance and its
easy accessibility. Lastly as a reminder throughout the whole project it was advised to use markdown, which became very handy for orgainizing and keeping track of what point 
I was at.

## StAGE 2:
For stage 2 of my project, I started by counting the missing values, since I did not have any, I replaced values in 3 columns with NaN. Then each of these values were replaced with the mean value of age while testing different thresholds. Then I decided to save my orignal data as a csv and then my new operations as a seperate csv called "retaile_age_replaced". For the second half of this project, the first plot I did was to divide the payment column based of its three conditions: cash, debit, and credit, and then look at its distribution across my category column. Second plot I added was a line graph using "age" and "average price" which I used a group by to do. For my third plot, the multi-line graph, I compared the averages of three different numerical columns and colored each line. The final plot compared the average price for each category using a bar plot.

## STAGE 3:
In stage three, I organized my customer shopping dataset by using two columns: category and gender. This way, I can compare shopping patterns by category for each gender. Then I displayed using two groups in the category index, first one is clothing and the second one is Shoes to see Male vs Female purchasing. Then two aggregate functions were used: first is max, to find the max value for each category and then mean to see the average for the two genders in each numerical column. Then the .stack() method rearranges the summarized DataFrame by moving the columns into an additional level of the index. A  bar plot is made to visualize the maximum values for each numeric column within each product category. Lastly, I split the columns evenly in two subsets, then deleted some rows based of two columns, after merging the subsets, the deleted values turned into nan values.

## STAGE 4:
This notebook is combinations of stages 1-4, in stage four I used pivot,seaborn and crosstab as new additions. For the first pivot_table I used the "gender" and "category" column to evaluate the 'sum' of 'price' across all categories for females and males. Then I imported seaborn to display a heatmap of the pivot-table. Second pivot_table uses same values but uses margin is true to show the total elements for each row and column. The third pivot table, gathered the 'mean' value of 'price' for every "category" across all "age"s. This was the most useful pivot because I can see the specfic amount and which ages are spending more in a particular product category. Lastly before using the cross tab I created a variable that put all the ages into age groups or 'bins' so that I could use it to generalize the categories across the different age groups. Making it easier to interpret and read. 

## KEY FINDINGS:
1. Product category matters: Clothing, shoes, and technology account for the largest portions of total customer spending.

2. Gender spending differences are relatively small per transaction: Although female customers account for more total spending, average purchase prices are nearly identical between genders.

3. Older customers represent a substantial portion of transactions: Customers over 50 account for approximately 36% of all recorded transactions.

4. Cash remains the most frequently recorded payment method: Approximately 45% of transactions were completed using cash.

5. Customer purchasing behavior can be segmented: Combining age, gender, product category, and payment method provides a more comprehensive understanding of retail transactions.

 <img width="695" height="468" alt="image" src="https://github.com/user-attachments/assets/29abf446-8b3b-4f31-8e3d-fcc4ea261b3a" />
