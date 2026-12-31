# 🎬 Netflix Content Analytics Dashboard | Power BI

An interactive **Netflix Content Analytics Dashboard** developed using Microsoft Power BI as part of my Power BI internship project at **Auspify**.

This project explores Netflix's content catalogue through data cleaning, data modelling, DAX calculations and interactive visualizations. It provides insights into content distribution, movies and TV shows, and country-wise availability.

## 📌 Project Overview

The objective of this project is to transform Netflix catalogue data into meaningful visual insights using Power BI.

**Tools & Technologies**
- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel / CSV
- Git and GitHub

## 📊 Dashboard Pages

### 1. Netflix Content Overview
Provides a high-level overview of Netflix's catalogue.

Key elements:
- Total titles
- Total movies
- Total TV shows
- Total countries
- Movies vs TV Shows distribution
- Top 10 countries by content
- Content added over time
- Content rating distribution
- Interactive slicers and filters

### 2. Global Content Insights
Explores the geographical distribution of Netflix content.

Key elements:
- Global content distribution map
- Country-wise movie and TV show counts
- Top 10 countries by content volume
- Country content percentage
- Interactive country and content-type analysis

## 🧹 Data Preparation

The dataset was prepared using Power Query.

Activities included:
- Importing the Netflix dataset.
- Reviewing column names and data types.
- Cleaning and transforming data.
- Handling missing or unavailable values.
- Checking and removing problematic records.
- Validating the transformed data before visualization.

## 🧮 DAX & Calculations

DAX measures were used to calculate dashboard metrics, including total titles, movies, TV shows, country counts and country-wise content percentages.

Example:

```dax
Country Content per =
DIVIDE(
    [Total Titles],
    CALCULATE(
        [Total Titles],
        ALL('Dataset (1)'[countries])
    ),
    0
)
```

## 🛠️ How to Run the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `.pbix` file inside the `PowerBI` folder.
4. If Power BI asks for the dataset location, select the CSV file inside the `Dataset` folder.
5. Apply the data-source settings and refresh the data.
6. Explore the dashboard pages and interactive filters.

## 📁 Repository Structure

```text
Netflix-Power-BI-Internship/
├── PowerBI/
├── Dataset/
├── Screenshots/
├── README.md
```

## 🖼️ Dashboard Preview

### Netflix Content Overview
![Netflix Content Overview](Screenshots/netflix-content-overview.png)

### Global Content Insights
![Global Content Insights](Screenshots/global-content-insights.png)

### Content Growth & Trend Analysis
![Content Growth & Trend Analysis](Screenshots/Content-Growth-&-Trend-Analysis.png)
## 📚 Dataset

The project uses a Netflix titles dataset containing information such as:

- Show ID
- Content type
- Title
- Director
- Country
- Date added
- Release year
- Rating
- Duration
- Listed genres/categories

Please refer to the dataset's original source and usage terms before redistributing it.

## 🎯 Learning Outcomes

Through this project, I practised:

- Data cleaning and transformation using Power Query.
- Building interactive dashboards in Power BI.
- Creating DAX measures and calculated insights.
- Designing charts, KPI cards, maps and slicers.
- Presenting data through a structured dashboard layout.
- Organizing and documenting a BI project for GitHub.

## 👨‍💻 Author

**Ayush Patel**

Power BI Internship Project – Auspify

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Note:** This project is developed for educational and internship purposes. Netflix is a trademark of its respective owner. This project is not affiliated with or endorsed by Netflix.
