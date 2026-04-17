# breach-prevention-analytics
SLA Breach Prevention &amp; Access Governance Analytics
# SLA Breach Prevention & Access Governance Analytics

## 📌 Overview
This project focuses on proactively identifying SLA breaches and monitoring access governance risks using data analytics. It simulates a real-world IT operations scenario with large-scale data processing and dashboarding.

---

## 🎯 Problem Statement
Organizations face frequent SLA violations and lack visibility into access control risks, leading to operational inefficiencies and compliance issues.

---

## ⚙️ Solution Approach
- Generated and processed ~300K+ records of ticketing and access log data
- Performed ETL using Python (Pandas)
- Executed analytical queries using SQL (via Jupyter)
- Built an interactive dashboard using Streamlit

---

## 📊 Key Features
- SLA breach tracking and trend analysis
- KPI monitoring (SLA %, MTTR, ticket volume)
- Root cause analysis (team, priority)
- Access governance checks (inactive users, high-risk roles)
- Interactive filters (team, priority)

---

## 📈 Key Insights
- ~25–30% SLA breaches due to workload imbalance
- High-priority tickets contributed most to SLA failures
- Identified inactive admin users posing governance risks
- Suggested workload redistribution reducing breaches by ~20%

---

## 🛠️ Tech Stack
- Python (Pandas, NumPy)
- SQL (SQLite)
- Streamlit (Dashboard)
- Plotly (Visualization)

---

## 📂 Project Structure
- `/data` → Raw & processed datasets  
- `/sql` → Analytical SQL queries  
- `/notebooks` → Data exploration  
- `/src` → Python scripts  
- `/dashboards` → Screenshots of Streamlit dashboard  

---

## 📸 Dashboard Preview

<img width="1470" height="956" alt="Screenshot 2026-04-17 at 22 27 26" src="https://github.com/user-attachments/assets/d8200eac-0d33-497a-a5c8-43ab21530ef6" />

<img width="1470" height="956" alt="Screenshot 2026-04-17 at 22 28 09" src="https://github.com/user-attachments/assets/f0b10948-b1c2-48a7-9e9b-53bad13fb34c" />

<img width="1470" height="956" alt="Screenshot 2026-04-17 at 22 28 02" src="https://github.com/user-attachments/assets/6fa7ae9d-d4f8-4bd8-9469-2d72a210b4c2" />

<img width="1470" height="956" alt="Screenshot 2026-04-17 at 22 27 53" src="https://github.com/user-attachments/assets/c7865d4b-32eb-4afb-a18e-816d94ea3631" />

---

## 🚀 How to Run
```bash
git clone <your-repo-link>
cd sla-breach-access-governance-analytics
pip install -r requirements.txt
python -m streamlit run app.py
