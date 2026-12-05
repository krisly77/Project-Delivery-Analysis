# Project Delivery & Delay Analysis

## 1. Project Overview

This project analyses project delivery performance across regions, vendors, and project types within a telecommunications/infrastructure company. It evaluates planned versus actual delivery, monitors completion trends, assesses budget utilisation, and investigates factors contributing to project delays.

The analysis provides management with visibility into delivery performance, outstanding work orders, ageing sites, and areas requiring intervention to improve on-time project completion.

## 2. Business Problem

Telecommunications infrastructure companies manage thousands of site deployment work orders across multiple regions, projects, and vendors. Delays in project execution can affect delivery commitments, resource utilisation, operational efficiency, and budget performance.

Without effective performance monitoring, management may struggle to identify delayed projects, track outstanding sites, assess vendor performance, and prioritise corrective actions.

### Primary Business Question

Which regions, projects, and vendors demonstrate the strongest and weakest delivery performance?

### Supporting Business Questions

- How does actual project delivery compare with planned delivery?
- What is the current completion rate across regions, projects, and vendors?
- Which projects and sites are experiencing significant delivery delays?
- How many pending sites fall into different ageing categories?
- What proportion of pending sites have remained outstanding for more than 60 days?
- How effectively are approved project budgets being utilised?
- Where should management prioritise interventions to improve on-time delivery?

## 3. Tools and Technologies

- Power BI Desktop
- Power Query
- DAX
- Excel

## 4. Data Preparation and Transformation

Data preparation was carried out to ensure the work-order dataset was accurate, consistent, and suitable for analysing project delivery performance.

The preparation process focused on improving data quality, standardising key fields, validating delivery information, and creating the necessary attributes for performance and delay analysis.

### 4.1 Data Inspection and Profiling

The initial dataset was examined to understand its structure, identify relevant fields, and assess data quality.

The review focused on:

- Understanding the available columns and their data types.
- Identifying missing and duplicate records.
- Reviewing work-order status classifications.
- Examining date fields used for delivery and ageing calculations.
- Assessing the consistency of region, vendor, and project-type classifications.

### 4.2 Data Cleaning and Transformation
![Power Query](./Screenshots/Power%20Query_Data%20Transformation.png)
The dataset was prepared for analysis through the following operations, where applicable:

| Transformation | Purpose |
|---|---|
| Data Type Validation | Ensured dates, numerical fields, and categorical attributes had appropriate data types. |
| Duplicate Record Checks | Identified duplicate work-order records that could affect performance calculations. |
| Missing Value Assessment | Reviewed incomplete fields and determined how they should be handled. |
| Text Standardisation | Ensured consistent naming conventions across regions, vendors, project types, and work-order statuses. |
| Date Validation | Reviewed relevant date fields to support accurate delivery and ageing calculations. |
| Derived Attributes | Prepared additional fields required for completion, delivery, and ageing analysis. |

### 4.3 Data Validation

Following the preparation process, the dataset was reviewed to ensure it was suitable for reporting and analysis.

Validation focused on:

- Checking record consistency.
- Verifying work-order status classifications.
- Reviewing date fields for inconsistencies.
- Ensuring that the prepared fields supported the required KPI calculations.
- Confirming that the dataset could be analysed across regions, vendors, project types, and reporting periods.

The resulting dataset was used as the foundation for the DAX analysis and Power BI dashboard development.

## 5. Data Modelling
![Data Model](./Screenshots/Data%20Model_Table%20Relationships.png)

The data model was developed in Power BI to support the analysis of project delivery performance across different regions, vendors, project types, and reporting periods.

The model was structured to support efficient filtering, aggregation, and calculation of key performance indicators used throughout the dashboard.

### 5.1 Data Model Structure

The model consists of the tables required to analyse work-order delivery performance and provide the relevant business dimensions for reporting.

These include:

- **Fact Table:** Contains the work-order records and associated delivery information, including project allocation, completion status, and relevant delivery dates.
- **Dimension Tables:** Provide descriptive attributes used to analyse work-order performance across different business dimensions, such as region, vendor, project type, and date.

### 5.2 Table Relationships

Relationships were established between the relevant tables to enable users to analyse work-order performance across multiple dimensions.

The relationships support:

- Filtering work-order records by region, vendor, and project type.
- Analysing delivery performance across reporting periods.
- Evaluating completed and outstanding work orders.
- Calculating performance metrics within different filter contexts.

### 5.3 Modelling Approach

The data model was designed to support the analytical requirements of the project, with consideration for data integrity, relationship direction, and reporting flexibility.

Where applicable, a dimensional modelling approach was used to separate transactional work-order information from descriptive business attributes.

### 5.4 Model Validation

The model was reviewed to ensure that:

- Relationships connected the intended tables.
- The appropriate cardinality and filter directions were applied.
- Filters produced consistent results across dashboard pages.
- KPI calculations responded correctly to selected reporting dimensions.

The resulting model provides the foundation for the DAX calculations and interactive Power BI dashboard.

## 6. Analytical Methodology

The analytical approach was designed to evaluate project delivery performance, identify performance gaps, and determine areas requiring management intervention.

The analysis combined descriptive and diagnostic techniques to assess delivery performance across regions, project types, vendors, and reporting periods.

### 6.1 Analytical Approach

The analysis followed a structured approach:

- **Descriptive Analysis:** Evaluated overall project delivery performance by comparing planned and actual completions.
- **Comparative Analysis:** Compared performance across regions, project types, and vendors to identify underperforming segments.
- **Trend Analysis:** Examined delivery performance across reporting periods to identify changes in completion trends.
- **Ageing Analysis:** Evaluated outstanding work orders based on how long they had remained incomplete.
- **Performance Assessment:** Compared completion and on-time delivery rates to identify areas requiring further investigation.

### 6.2 Regional, Project and Vendor Performance Analysis

Performance was evaluated across three major business dimensions.

#### Regional Analysis

- Compared regional completion rates against the company benchmark of 80%.
- Identified regions recording below-benchmark performance.
- Examined completion performance alongside site allocations and delivery delays.

#### Project Analysis

- Evaluated completion rates across different project types.
- Compared planned allocations with completed-site volumes.
- Identified project categories requiring additional performance monitoring.

#### Vendor Analysis

- Compared vendor completion rates against the company benchmark.
- Assessed on-time delivery performance.
- Examined the relationship between vendor site allocations, completion volumes, and delivery timeliness.

### 6.3 Delay and Ageing Analysis

Outstanding work orders were analysed to understand the extent and distribution of delivery delays.

The analysis included:

- Categorising pending work orders into ageing groups.
- Evaluating the average ageing of outstanding work orders.
- Examining the distribution of pending work orders by status.
- Identifying delay patterns requiring management attention.

This approach helped distinguish between general outstanding work and work orders that had remained unresolved for extended periods.

### 6.4 Insight Development and Recommendations

The findings were interpreted by considering multiple performance indicators rather than relying on individual metrics.

Performance gaps were assessed against the company benchmark, while comparisons between allocation volumes, completion rates, on-time delivery, and ageing helped identify areas requiring further investigation.

The resulting insights were translated into recommendations focused on regional performance improvement, project-level intervention, vendor accountability, and backlog reduction.

The analytical outputs were incorporated into an interactive Power BI dashboard to support performance monitoring and management decision-making.

## 7. Major KPI Definitions and DAX Measures
[DAX Measures](./DAX%20Measures/Dax%20Measures.csv)

### 7.1 Project Delivery Performance

- Active Project Scope
- Planned Sites
- Completed Sites
- Project Completion Rate
- On-Time Delivery Rate
- Monthly Project Completion Variance
- Cumulative Plan vs Actual

### 7.2 Delay and Ageing Analysis

- Average Delivery Delay
- Average Site Ageing
- Pending Sites
- Pending Sites by Ageing Category
- Percentage of Pending Sites Over 60 Days
- Sites with Issues

### 7.3 Budget Performance

- Approved Budget
- Utilised Budget
- Budget Utilisation Rate

## 8. Dashboard Preview

The dashboard consists of three main analytical pages and a dedicated pending-sites drillthrough page.

### 8.1 Executive Summary
![Executive Overview](./Screenshots/Executive%20Overview.png)

The Executive Summary provides a high-level overview of project delivery performance.

**Key Visualisations and Metrics**

- Plan vs Actual delivery performance.
- Monthly project completion variance.
- Cumulative Plan vs Actual trends.
- Approved Budget vs Utilised Budget by region and vendor.
- Executive KPI cards covering active scope, pending sites, completed sites, average ageing, average delay, and budget performance.

**Purpose**

To provide management with an overview of delivery performance, highlight gaps between planned and actual execution, and support quick assessment of overall project progress.

### 8.2 Performance Analysis
![Performance Analysis](./Screenshots/Perfromance%20Analysis.png)
The Performance Analysis page provides a comparative assessment of delivery performance across regions, project types, and vendors.

**Key Visualisations and Metrics**

- Performance score matrix by region, project, and vendor.
- Completion rate analysis across regions, projects, and vendors.
- Scatter plot comparing completed sites against on-time delivery, with planned sites represented by bubble size.
- Average delay timeline breakdown by region, project, and vendor.
- KPI cards for average on-time delivery, planned sites, and completed sites.

**Purpose**

To identify underperforming regions, project categories, and vendors, while providing visibility into differences in completion and delivery timeliness.

### 8.3 Delay Analysis
![Delay Analysis](./Screenshots/Delay%20Analysis.png)

The Delay Analysis page focuses on outstanding work orders and delivery ageing.

**Key Visualisations and Metrics**

- Breakdown of pending sites by ageing category.
- Average ageing analysis for sites with issues.
- Pending site status distribution.
- Percentage of pending sites outstanding for more than 60 days.
- Detailed table of pending sites for further investigation.
- KPI cards showing average delay, pending sites, and site count with issues.

**Purpose**

To highlight the outstanding work-order backlog, identify ageing patterns, and support the prioritisation of delayed work orders requiring management attention.

### 8.4 Pending Sites Drillthrough
![Drillthrough Page](./Screenshots/Drillthrough_Delay%20Analysis.png)
- Detailed breakdown of pending sites by ageing category.
- Drillthrough capability for investigating outstanding site records.
- Filters for Project Manager, Date, Region, Vendor, and Project Type.

### 8.5 Dashboard Filters and Interactivity

The dashboard incorporates interactive filters for Project Manager, Date, Region, Vendor, Project Type, and Critical Action Owner, allowing users to explore performance at different levels of detail.

### 8.6 Design Considerations

The dashboard layout was structured to prioritise clarity, usability, and ease of interpretation.

Key considerations included:

- Organising visuals according to the analytical objectives of each page.
- Presenting key performance indicators prominently.
- Using comparative visuals to highlight performance gaps.
- Applying consistent formatting across dashboard pages.
- Providing interactive filtering to support detailed performance investigation.

The resulting dashboard transforms project work-order data into an interactive reporting solution that supports performance monitoring, delay identification, and management decision-making.

## 9. Key Insights from Regional, Project and Vendor Performance

### 9.1 Regional Performance Concern

Owerri and Awka require closer performance investigation. Owerri (75.8%) and Awka (76.9%) are 4.2 and 3.1 percentage points below the company average of 80%, respectively. Their underperformance, alongside significant delivery delays, suggests potential regional execution challenges.

Katsina is marginally below the benchmark at 79.7% and should be monitored to prevent further deterioration.

### 9.2 Project Delivery Concern

Base Station deployment is the weakest-performing project category. Both Base Station and Tower Sharing deployments fall below the company completion benchmark of 80%.

Base Station records the lowest completion rate across project categories, while Tower Sharing combines below-average completion performance with the second-highest allocation and completed-site volume. This suggests that the delivery gap in Tower Sharing could have a considerable impact on overall project performance.

### 9.3 Vendor Performance Concern

Bridge presents a potential vendor performance risk. Rapidlink (76.2%), Bridge (75%), and Sterling (74.4%) all fall below the company completion benchmark of 80%.

However, Bridge warrants particular attention. Despite having a considerably smaller site allocation than the other underperforming vendors, its average on-time delivery stands at just 50%, suggesting a potential weakness in delivery reliability.

## 10. Business Recommendations

Based on the findings, management should consider the following interventions:

### 10.1 Regional Performance Intervention

Introducing targeted regional performance reviews, with particular attention to Owerri and Awka. Compare planned versus actual delivery, ageing work orders, and vendor performance to establish the underlying causes.

### 10.2 Project Delivery Intervention

Prioritising Base Station for root-cause investigation and Tower Sharing for backlog reduction and delivery recovery.

### 10.3 Vendor Performance Intervention

Initiating a vendor performance improvement plan for Bridge, with clearly defined delivery milestones, weekly performance monitoring, and accountability for outstanding work orders.

For Rapidlink and Sterling, conduct targeted performance reviews and monitor progress against the 80% benchmark.

## 11. Business Value

The Project Delivery & Delay Analytics solution provides management with a consolidated view of project execution and delivery performance across regions, project types, and vendors.

By transforming work-order data into actionable insights, the dashboard supports more informed performance monitoring and helps management identify areas requiring operational intervention.

The key business benefits include:

### 11.1 Improved Performance Visibility

Provides a centralised view of planned versus actual delivery, enabling management to monitor project progress and identify gaps against delivery targets.

### 11.2 Data-Driven Performance Management

Enables comparative assessment of regional, project, and vendor performance, helping management identify underperforming business segments and prioritise performance reviews.

### 11.3 Proactive Delay Identification

Highlights outstanding work orders and ageing patterns, supporting early identification of delivery backlogs and work orders requiring attention.

### 11.4 Improved Vendor Accountability

Provides visibility into vendor completion and on-time delivery performance, supporting evidence-based vendor evaluations and performance improvement initiatives.

### 11.5 Better Management Decision-Making

Translates operational data into meaningful insights and recommendations, helping management direct attention and resources towards areas with the greatest performance gaps.

Overall, the solution provides a structured approach to monitoring project delivery, identifying performance concerns, and supporting targeted operational improvements.

## 12. Assumptions and Limitations

### 12.1 Assumptions

1. **Data Accuracy:** The source dataset is assumed to contain reasonably accurate and up-to-date information on work-order allocations, execution status, and delivery dates.
2. **Completion Status:** Work orders classified as completed are treated as successfully delivered for the purpose of completion performance analysis.

### 12.2 Limitations

1. **Vendor Performance Assessment:** Completion and on-time delivery rates provide useful performance indicators but may not fully reflect differences in vendor workload, project complexity, or operational constraints.
2. **Management Validation:** Identified performance gaps and proposed interventions may require further operational investigation before implementation.

## 13. Project Repository

The repository contains the following project resources:

| Resource | Description |
|---|---|
| [Power BI Dashboard](./Dashboard/Project%20Delivery%20Dashboard.pbix) | Interactive Power BI report |
| [Project Dataset](./Dataset/0%20Project%20Delivery%20Tracker.xlsx) | Dataset used for the analysis |
| [Dashboard Screenshots](./Screenshots/) | Visual previews of the dashboard |
| [DAX Measures](./DAX%20Measures/Dax%20Measures.csv) | DAX calculations used in the analysis |

## 14. Author

**Crystal Ezeiru**

Data Analyst | Power BI | SQL | Project Operations Analytics
