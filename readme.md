## 📊 Technical Learning Summary – Power BI Data Analytics Project

This project demonstrates an end-to-end implementation of data analytics concepts using **Microsoft Power BI**, focusing on data preparation, modeling, calculation logic, visualization design, and interactive reporting. The objective of this project was not limited to creating dashboards, but to understand how analytical thinking, business logic, and visualization principles combine to deliver meaningful insights.

---

###  Data Ingestion & Preparation

The project begins with raw job market datasets imported into Power BI from structured sources. Using **Power Query (M language)**, extensive data transformation was performed, including data type standardization, duplicate removal, null handling, and column normalization. Text fields such as job titles and locations were cleaned to ensure consistency across visuals. These steps ensured high data quality before moving into modeling and analysis.

Key transformations included:
- Removing duplicate job records
- Standardizing country and job role naming
- Creating derived columns for analysis readiness
- Optimizing datasets for performance and aggregation

---

###  Data Modeling & Relationships

A structured data model was created to support efficient analysis. Relationships were carefully defined to maintain correct filter propagation across visuals. Understanding one-to-many relationships and cardinality was essential to avoid incorrect aggregations.

Best practices followed:
- Star-schema–like modeling where applicable
- Minimizing bi-directional relationships
- Using measures instead of calculated columns for aggregations

![Data Model Overview](images/data_model.png)

---

###  DAX Measures & Business Logic

A major learning outcome was the implementation of **DAX (Data Analysis Expressions)** to calculate meaningful metrics. Instead of relying on default aggregations, custom measures were created to reflect real-world business logic.

Key measures implemented:
- Median Salary (preferred over average to reduce skew)
- Average and hourly salary calculations
- Job posting counts by role and geography
- Context-aware calculations respecting slicers and filters

Example concepts applied:
- Filter context vs row context
- Measure reusability
- Aggregation selection based on analytical intent

![DAX Measures](images/dax_measures.png)

---

###  Visualization Design & Chart Selection

Multiple pages were created to explore different visualization types, including column charts, bar charts, line charts, area charts, tables, cards, and map visuals. Each chart type was chosen based on the question being answered rather than aesthetics alone.

Key visualization principles applied:
- Avoiding over-cluttered visuals
- Using consistent color themes
- Selecting median metrics for salary comparisons
- Aligning charts to support comparison and trend analysis

Separate pages were created for:
- Column & Bar Charts
- Line & Area Charts
- Common Charts
- Map-Based Analysis
- Tables and Cards
- Slicer and Interaction Demonstrations

![Dashboard Overview](images/dashboard_overview.png)

---

###  Geospatial Analysis & Mapping

Geographic insights were explored using **map visuals**, including ArcGIS and alternative map tools. Countries were color-coded based on median salary, enabling quick identification of high- and low-paying regions. This introduced the concept of **choropleth mapping** and the importance of classification and color scales in geographic analytics.

Key learnings:
- Location field accuracy is critical
- Median salary provides better regional comparison
- Map visuals require careful legend and scale design

![Map Visualization](images/map_visual.png)

---

###  Interactivity, Slicers & UX Optimization

Interactive elements such as slicers, bookmarks, and buttons were implemented to enhance user experience. Slicers allowed dynamic filtering by job role, country, and other dimensions. Bookmarks were used to implement advanced interactions such as a **“Clear All Filters”** button.

Important UX learnings:
- Buttons require Ctrl+Click in Desktop but single-click in Service
- Bookmark data settings control filter state resets
- Visual interactions must be intentionally configured

![Slicer Interaction](images/slicer_interaction.png)

---

###  Performance & Layout Considerations

Challenges related to card visuals, spacing, and responsiveness were encountered and resolved. Multi-row cards were replaced with slicer-driven single-value cards or tables where appropriate to optimize screen space. This reinforced the understanding that Power BI visuals have inherent layout constraints that must be considered during design.

Key layout optimizations:
- Avoiding multi-row cards for compact layouts
- Using tables for dense information
- Aligning visuals for readability and consistency

---

###  Analytical Thinking & Storytelling

Beyond tools, the project emphasized **data storytelling**—transforming numbers into insights. Each dashboard page was designed to answer a specific analytical question, ensuring the report communicates insights clearly to non-technical stakeholders.

This project reinforced that effective analytics is not about the number of visuals, but about clarity, relevance, and decision-making impact.

---

###  Overall Outcome

By completing this project, we developed a strong foundation in:
- Data preparation and modeling
- DAX-based analytical calculations
- Visualization best practices
- Interactive dashboard design
- Business-focused analytical reasoning

This project demonstrates practical, job-ready Power BI skills combined with analytical thinking and professional dashboard design principles.