### Hotel Booking Analysis – Exploratory Data Analysis (EDA) Using Python 

 ## Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) on hotel booking data to 
understand booking patterns, reservation cancellations, customer behavior and revenue
related trends. 
The analysis explores the differences between City Hotels and Resort Hotels and identifies 
patterns that can help hotels understand customer booking behavior. 
Business Problem 
In recent years, City hotel and Resort hotel have seen high cancellation rates. Each hotel is now 
dealing with a number of issues as a result, including fewer revenues and less than ideal hotel 
room use. Consequently lowering cancellation rates is both hotels primary goal in order to 
increase their efficiency in generating revenue, and for us to offer thorough business advice to 
address this problem. 
This analysis of hotel booking cancellation as well as other factor that have no bearing on their 
business and yearly revenue generation are the main topics of this report. 

## Objectives- Analyze hotel booking trends. - Understand reservation cancellation patterns. - Compare City Hotel and Resort Hotel bookings. - Identify months with higher cancellation rates. - Analyze the countries with the highest number of cancellations. - Understand the relationship between Average Daily Rate (ADR) and cancellations. 
## Assumptions 
1. No usual occurrences between  2015 and 2017 will have a substantial impact on the data 
used 
2. The information is still current and can be used to analyze a hotel’s possible plans in an 
efficient manner. 
3. There are no unanticipated negatives to the hotel employing any advised technique. 
4. The hotels are not currently using any of the suggested solutions. 
5. The biggest factor affecting the effectiveness ofearning income is booking cancellations. 
## Research Question 
1. What are the variables that affect hotel reservation cancellations? 
2. How can we make hotel reservations cancellations better? 
3. How will hotels be assisted in making pricing and promotional decisions? 
## Hypothesis 
1. More cancellation occur when prices are higher. 
2. When there is a longer waiting list, customers tend to cancel more frequently. 
3. The majority of clients are coming from offline travel agents to make their reservations. 

## Tools & Technologies - Python - Pandas – Data manipulation and cleaning - Matplotlib – Data visualization - Seaborn – Statistical visualization - Jupyter Notebook – Development environment 

 Dataset Information 
The project uses a Hotel Booking dataset containing information about: - Hotel type - Booking status - Arrival dates - Lead time - Number of guests - Country of origin - Market segment - Room type - Average Daily Rate (ADR) - Reservation status 
Initial dataset size: 119,390 rows and 32 columns. 
## Data Cleaning & Preparation 
The following steps were performed: 
1. Imported the required Python libraries. 
2. Loaded the dataset using Pandas. 
3. Inspected the dataset using "head()", "tail()", "shape" and "info()". 
4. Converted "reservation_status_date" into datetime format. 
5. Identified missing values using "isnull().sum()". 
6. Removed unnecessary columns such as "company" and "agent". 
7. Removed rows containing missing values. 
8. Identified and filtered extreme ADR values above 5,000. 

## Exploratory Data Analysis & Findings 
 VISUAL 1 :The accompanying bar graph shows the percentage of reservations that are cancelled and 
those that are not. It is obvious that there are still a significant number of reservations that have 
not been canceled. There are still 37% of clients who canceled their reservation, which has a 
significant impact on the hotels earnings. 

 VISUAL 2 :In comparison to resort hotels, city hotels have more bookings. It’s possible that resort hotels 
are more expensive than those in cities. 

 VISUAL 3 : We have developed the grouped bar graph to analyze the months with the highest and lowest 
reservation levels according to reservation status. As can be seen, both the number of 
confirmed reservations and the number of canceled reservation. 

 VISUAL 4:The bar graph demonstrates that cancellations are most common when prices are greatest and 
are least common when they are lowest. 
 
 VISUAL 5:Following pie chart visual shows that which country has the highest reservation cancelled. The 
top country high reservation percentage is Portugal. 

 VISUAL 6:Checking the area from where guest are visiting the hotels and making reservations. Is it coming 
from Direct or groups. Online or offline travel agents. Around 46% of the clients come from 
online agencies, whereas 27% come from groups. 
 
## Key Findings - Approximately 37% of reservations were cancelled, while 63% were not cancelled. - City Hotels recorded more bookings and cancellations than Resort Hotels. - Online Travel Agencies (Online TA) represented the largest market segment. - Portugal (PRT) had the highest number of canceled reservations. - Average Daily Rate trends varied between canceled and non-canceled reservations. 
## Conclusion 
This EDA project helped identify important patterns in hotel booking behavior, cancellation 
trends, customer segments and pricing. 
The analysis demonstrates how Python libraries can be used to clean, explore and visualize 
real-world datasets to generate meaningful business insights. 
 💻 Author 
Aspiring Data Analyst | Python | SQL | Power BI | Excel 
