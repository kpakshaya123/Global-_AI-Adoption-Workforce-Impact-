# Global-_AI-Adoption-Workforce-Impact-
##  📌 Project Overview

- This project analyzes global AI adoption and its impact on industries, businesses, and employees from 2024 to 2026 using survey data collected from respondents. It explores how AI is transforming workplaces, automating tasks, creating new job opportunities, and encouraging employees to develop new skills. Finally, we analyze how AI is being adopted globally and what changes it brings to the workforce.

## 🎯 Objectives

- To explore AI adoption levels across different countries worldwide.
- To identify which industries are using AI technology the most.
- To analyze company spending and investment in AI technologies.
- To examine the impact of AI on job creation and job displacement.
- To understand employee satisfaction while using AI tools.
- To analyze how AI is changing the workplace and workforce.

## 📂 Dataset Information

- **Dataset Name:** Global AI Adoption and Workforce Impact Dataset
- **Dataset Source:** Kaggle
- **Dataset Format:** CSV
- **Time Period:** 2024–2026
- **Dataset Size:** 150,000 survey records,43 columns

**Key Columns:**
Country, Region, Industry, AI Adoption Rate, AI Investment, Jobs Created, Jobs Displaced, Employee Satisfaction, and AI Training Hours,etc..

## 🛠️ Tools & Technologies

- **Microsoft Excel** – Data inspection and preparation.
- **SQL** – Creating database tables and importing data from Excel into the SQL database.
- **Microsoft Power BI** – Connecting to the SQL database, loading data, and creating interactive dashboards.
- **Power Query** – Cleaning and transforming data.
- **DAX** – Creating calculated measures and KPIs.

## 🧹 Data Cleaning & Transformation

- Checked and handled missing values.
- Removed duplicate records where necessary.
- Corrected data types and column names.
- Created calculated columns using the following formulas:

  1. **Total AI Investment** = AI Investment per Employee × Total Employees
  2. **Employees Using AI** = (AI Adoption Rate × Total Employees) / 100
  3. **Job Impact** = Jobs Created − Jobs Displaced
  4. **Job Impact Status:**
     - Job Impact > 0 → **Job Created**
     - Job Impact < 0 → **Job Displaced**
     - Job Impact = 0 → **No Net Job Change**

- Transformed and prepared data for analysis using Power Query.

Add a separate section for **Industry AI Adoption** along with your other dashboard pages.

## **📊 Key KPIs**

**1. Global AI Adoption**

- Total AI Investment
- Total Countries
- Average AI Adoption Rate
- Total AI Researchers
- Total Survey Records

**2. Industry AI Adoption**

- Total Employees
- Employees Using AI
- Remote Work Percentage
- Jobs Created
- Jobs Displaced
- Neutral Job Impact

**3. Impact of Jobs in AI**

- Total Companies
- Total Employees
- Total Jobs Created
- Total Jobs Displaced
- Total Employees Reskilled

## **🔍 Key Insights**

**Global AI Adoption**

- AI adoption varies across countries and regions.
- Different regions show different levels of AI development.
- AI policies differ across countries.

**Industry AI Adoption**

- AI usage is increasing across different industries.
- Technology leads in AI investment and revenue.
- Customer Support, HR Automation, and Marketing Automation show higher job impact.
- Jobs created are slightly higher than jobs displaced.
- Companies use AI tools like ChatGPT, Gemini, Claude, and GitHub Copilot.

**Impact of Jobs in AI**

- AI creates new job opportunities and displaces some existing jobs.
- Employee AI usage is increasing over time.
- Employee reskilling helps workers adapt to AI technologies.
- Different companies and industries experience different levels of AI impact.

📝 Conclusion
Through this project, we understand how AI is growing across the world and being used in different industries. We explored how AI supports businesses, creates new job opportunities, affects existing jobs, and encourages employees to learn new skills. Overall, this analysis gives us a better understanding of AI'
