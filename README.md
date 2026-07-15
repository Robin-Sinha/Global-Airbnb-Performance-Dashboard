

# Global Airbnb Performance Dashboard

## Project Overview

This project is a guided Power BI dashboard developed using the Airbnb dataset provided by Maven Analytics. The objective was to analyse listing performance, customer ratings, and review activity by applying data modelling, DAX calculations, and interactive visualisations. While the project followed a guided approach, several dashboard design decisions, visual improvements, and business insights were implemented independently.

---

## Business Objectives

The dashboard was designed to answer key business questions, including:

* How has Airbnb listing activity changed over time?
* How do prices vary across different room types?
* What is the distribution of Superhost and Non-Superhost listings?
* Which cities perform best in terms of ratings?
* How has customer review activity evolved over the years?

---

## Project Workflow

The project began with downloading and understanding the Airbnb dataset from Maven Analytics. Each table and its columns were reviewed to understand the business context and identify relationships between datasets. The data was then imported into Power BI, where Power Query was used to validate column quality and inspect missing or invalid values. Since the dataset was already clean, minimal transformation was required.

A semantic model was created by establishing relationships between tables and removing the unnecessary dictionary table. A dedicated Date Table was built using `CALENDARAUTO()` to support time-based analysis. Additional fields such as Year, Quarter, Month, and Month Number were created, with the Month column sorted correctly and the table marked as the official Date Table.

---

## Dashboard Pages

### Executive Overview

The overview page provides a high-level summary of Airbnb performance using five KPI cards:

* Total Listings
* Total Cities
* Total Hosts
* Property Types
* Total Reviews

A line chart was created to analyse price trends over time across different room types.

---

### Ratings Analysis

The Ratings page focuses on comparing listing quality and pricing.

Key DAX measures were created to calculate Total Listings, Superhost Listings, Non-Superhost Listings, City Rank, Cumulative Listings, and Cumulative Percentage.

The page includes:

* A Pareto (Combo) Chart comparing Superhost and Non-Superhost listings with cumulative percentage.
* A bar chart comparing the average room price across four room types.
* Bookmark navigation to switch between Overall Ratings and Detailed Rating Scores (Accuracy, Cleanliness, Communication, Location, and Value) for each city.

---

### Reviews Analysis

The Reviews page was developed using the Reviews table and a dedicated Date Table to analyse customer engagement over time.

Measures created include:

* Total Reviews
* Unique Reviewers
* Total Listings Reviewed
* Average Reviews per Reviewer
* Average Reviews per Listing

The page contains:

* Review Activity by Year
* Unique Reviewer Trend by Month
* KPI cards for Average Reviews per Reviewer and Average Reviews per Listing

The analysis shows that review activity increased consistently until 2019 before declining during 2020–2021, while October recorded the highest reviewer engagement.

---

## Design Approach

The dashboard follows a clean and consistent layout using a limited colour palette inspired by Airbnb branding. Uniform typography, consistent spacing, and simple visual design were used to improve readability. Business insights were included on analytical pages to support data storytelling rather than relying solely on charts.

---

## Tools & Techniques

* Power BI Desktop
* Power Query
* Data Modelling
* DAX
* Date Table
* KPI Cards
* Line Charts
* Combo Charts
* Bar Charts
* Matrix Visuals
* Bookmarks

---

## Key Learnings

This project strengthened my understanding of data modelling, DAX, and dashboard design in Power BI. I gained hands-on experience in building a semantic model, creating reusable measures, implementing bookmarks for interactivity, and designing dashboards around business questions rather than simply creating visuals. The project also reinforced the importance of storytelling by converting analytical findings into meaningful business insights.

---

