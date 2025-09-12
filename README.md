📄Global Medical Education Analytics Dashboard (Power BI)  
- Designed and implemented a Power BI dashboard to track medical education program performance, learner engagement, data quality, and automation workflows.
- Collected and transformed 7 CSV data sources (Programs, Learners, Enrollments, Assessments, Surveys, Data Quality Issues, Automation Workflows) into a structured star schema model.
- **Built relationships** between dimension and fact tables (Programs, Learners ↔ Enrollments ↔ Assessments/Surveys), applying Many-to-one cardinality and controlled filter directions for accurate reporting.
- Created a Calendar table for time intelligence and implemented inactive relationships with USERELATIONSHIP for Data Quality and Automation trend analysis.
- **Authored DAX measures for key KPIs:** Completion Rate, Knowledge Improvement, Average Satisfaction, Net Promoter Score (NPS), Automation Success %, and Data Quality Issues (30D).

⚡Developed multiple report pages:  
**Overview:** executive KPIs and enrollment trends  
**Engagement & Outcomes:** funnel and performance metrics  
**Data Quality:** monitoring issues by type, system, severity  
**Automation:** workflow success, duration, and processing metrics  
**Documentation:** clear descriptions of sources, KPIs, and refresh steps  
- Applied a custom healthcare theme (blue/teal/white palette) to ensure professional, domain-aligned design.
- Published and tested in Power BI Service, demonstrating efficiency in overcoming platform limitations (Dataflow/Lakehouse setup vs direct CSV import) to deliver a working solution.
- Key skills demonstrated: Data modeling, DAX, data transformation, star schema design, KPI definition, time intelligence, dashboard storytelling, Power BI Service & Desktop workflows.

📊 Data Model (Star Schema)  
This project uses a star schema design to organize the data for efficient reporting and clear relationships.  
This schema supports:  
Engagement analytics (completion, attendance, satisfaction)  
Learning outcomes (pre/post assessment improvement)  
Data governance (data quality issue tracking)  
Process automation monitoring (workflow success rates)
