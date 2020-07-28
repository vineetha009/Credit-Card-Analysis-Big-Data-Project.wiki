# Welcome to the Credit-Card-Analysis-Big-Data-Project wiki!

## OBJECTIVE: To collect data, store it in a data warehouse and perform analytics on it to give us  meaningful insights.

## Steps for the Project:
1.	Download Pcard data from data.gov on local system.

2.	Load Pcard data from local system to cloudera local file storage using WinSCP at location tmp/sdc:
 
3.	Load from cloudera local storage to HDFC using StreamSets
4.	Create Impala table from HDFS data using queries
5.	Load HDFS data to Impala table as using query:
6.	Used Tableau for generating different reports of Impala Pcard data table


## Queries for generating reports:

### top 10 vendors with highest transactions
select vendor, count(*)
from ts51786p.pcard_stage
group by vendor
having count(*) > 20
order by count(*) DESC
LIMIT 10;

### top 10 vendors with highest sales
select  vendor, sum(amount) 
from ts51786p.pcard_stage 
group by 1
having sum(amount)>10000
order by sum(amount) DESC
LIMIT 10;

### bottom 10 vendors with lowest transactions 
select vendor, count(*)
from ts51786p.pcard_stage
group by vendor
order by count(*) ASC
LIMIT 10;

### bottom 10 vendors with lowest sales 
select  vendor, sum(amount) 
from ts51786p.pcard_stage 
group by 1
order by sum(amount) ASC
LIMIT 10;

### Top 10 vendors with highest merchant_category_codes 
select vendor, count(distinct merchant_category_code),group_concat(distinct merchant_category_code)
from ts51786p.pcard_stage
group by vendor
order by count(distinct merchant_category_code) DESC
LIMIT 10;

### Top 10 purchases with highest sales 
select description, sum(amount)
from ts51786p.pcard_stage
group by 1 
having sum(amount)>100
order by sum(amount) DESC
LIMIT 10;

### Bottom 10 purchases with lowest sales 
select description, sum(amount)
from ts51786p.pcard_stage
group by 1 
having sum(amount)> 0
order by sum(amount) ASC
LIMIT 10;

### Top 10 customers with highest purchases 
select card_holder_last_name, card_holder_first_name, sum(amount)
from ts51786p.pcard_stage
group by 1,2
having sum(amount) > 100
order by sum(amount) DESC
limit 10;

### top 10  agencies which  sold most credit cards
select agency_number, agency_name, 
count(distinct card_holder_last_name, card_holder_first_name) as count1
from ts51786p.pcard_stage
group by 1,2 
having count1 > 1 
order by count1 DESC
limit 10;

/*Top purchaser of each vendor with amount of purchase > 10000*/
select card_holder_last_name, card_holder_first_name, vendor, sum(amount)
from ts51786p.pcard_stage
group by 1,2 ,3
having sum(amount) > 10000
order by sum(amount) DESC

/*Top 10 days when purchase was the highest*/
select transaction_date, sum(amount)
from ts51786p.pcard_stage
group by 1
having sum(amount) > 1
order by sum(amount) DESC
LIMIT 10;

/*Which day had highest sale for each vendor*/

select transaction_date, vendor, rank1, sum_amt
from (
select transaction_date, vendor, rank() over (partition by vendor order by sum(amount) DESC) as rank1, sum(amount) as sum_amt
from ts51786p.pcard_stage
group by transaction_date,vendor
having sum(amount) > 1
order by sum(amount) DESC
)a
where rank1 = 1
