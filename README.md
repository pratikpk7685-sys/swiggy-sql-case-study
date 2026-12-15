# Swiggy SQL Case Study

A SQL case study on a small sample of Swiggy food delivery data (restaurants, ratings and menu items). I answered 16 business questions using MySQL.

# Demo video (2 min) : [Demo Video](https://github.com/pratikpk7685-sys/swiggy-sql-case-study/blob/main/Swiggy_SQL_Case_Study_Demo_Video.mp4)

## Situation
A food delivery business has 50,046 rows of menu data across 350 restaurants in Bangalore and Ahmedabad. As one long table, it does not tell the business anything yet.

## Task
Answer 16 business questions about restaurants, ratings, prices, menus and food types.

## Action
- Understood the data first: 50,046 rows, 350 restaurants (counted by unique ID), 274 names, 167 cuisine values.
- Prepared the data: converted text prices to numbers, left out 16 extra cost-for-two rows from price results, averaged per restaurant, and handled ties.
- Wrote SQL queries: counting and grouping, filtering, averages, ranking inside each city, and matching restaurants across cities.

## Result (highlights)
- Bangalore has 247 restaurants and Ahmedabad 103, with similar average ratings (4.12 and 4.07).
- 18 restaurants are rated above 4.5.
- North Indian,Chinese is the most common cuisine (21 restaurants).
- 140 restaurants cost more than the average of about ₹356 per person.
- 118 outlets are fully vegetarian.

## Files
- `Swiggydata.sql` : [dataset](https://github.com/pratikpk7685-sys/swiggy-sql-case-study/blob/a802d7e17ae87ae543e232c030004c56bcea4b7f/Swiggydata.sql)
- `Swiggy_SQL_Case_Study.pdf` : [detailed case study with all 16 queries and outputs](https://github.com/pratikpk7685-sys/swiggy-sql-case-study/blob/2feeb5f1c41a715a223ab029ede62910825afd2b/Swiggy_SQL_Case_Study.pdf)
- `Swiggy_SQL_Case_Study_Slides.pdf` : [slide summary](https://github.com/pratikpk7685-sys/swiggy-sql-case-study/blob/099d5ba4b508903269220703070d18fa3912ef0d/Swiggy_SQL_Case_Study_Slides.pdf)

## Tool
MySQL

## Author
Pratik Karande | [LinkedIn](https://www.linkedin.com/in/pratikkarande7685)
