# 📸 Instagram Clone Database (MySQL)

## Overview
This project is a complete **Instagram Clone relational database** designed and implemented using **MySQL Workbench**. It models core Instagram features such as users, posts, comments, likes, and hashtags, and includes SQL-based analytics for engagement insights and fake account detection. The full database is shared as a self-contained SQL dump for easy import.

## Technologies
- MySQL Server  
- MySQL Workbench  
- SQL (DDL, DML, Joins, Aggregations)

## Database Design
Tables included:
- users
- posts
- comments
- likes
- hashtags
- post_hashtags (many-to-many mapping)

Primary and foreign keys ensure data integrity and proper relationships.

## Data Summary
- 5000+ users  
- 3000 posts  
- 5000 comments  
- 7000 likes  
- 10 hashtags  

## Analytics
- Highest and lowest commented posts  
- Most liked posts  
- Trending hashtags  
- Fake/inactive account detection  

**Result:** 177 fake accounts identified using activity-based SQL filtering.

## Repository Contents



## Usage
Import the `instagram_clone_full.sql` file into MySQL Workbench using **Server → Data Import** to recreate the complete database.

## Author
**Saikumar Sunnam** – Aspiring Data Analyst / SQL Developer

