# Medical Appointment No-Show Analysis

## 📌 Project Overview

This project analyzes **medical appointment records** to investigate why patients miss their scheduled appointments.

The dataset contains patient demographics, health conditions, SMS reminders, and appointment details. The analysis highlights key factors that influence **no-show rates** and presents findings with visual storytelling.

---

## 🛠️ Tools & Libraries

* **Python**
* **NumPy** → numerical operations
* **Pandas** → data cleaning & manipulation
* **Matplotlib** → visualizations

---

## 📂 Project Structure

```
📁 medical-appointment-no-show-analysis
 ┣ 📜 Medical_Appointment_No_Show_Analysis.ipynb   # Jupyter Notebook
 ┣ 📜 medical_appointments_cleaned.csv             # Cleaned dataset
 ┣ 📜 No_Show.csv                                  # Processed no-show data
 ┣ 📊 age_group_no_show.png                        # Visualization
 ┣ 📊 daily_no_show.png                            # Visualization
 ┣ 📊 day_no_show.png                              # Visualization
 ┣ 📊 gender_no_show.png                           # Visualization
 ┣ 📊 health_no_show.png                           # Visualization
 ┣ 📊 sms_no_show.png                              # Visualization
 ┗ 📜 README.md
```

---

## 🔎 Project Workflow

1. **Data Exploration** → explored dataset shape, datatypes, and basic statistics.
2. **Data Cleaning** →

   * Renamed inconsistent column names
   * Removed duplicates and invalid ages
   * Mapped categorical data (e.g., Gender, No-Show)
3. **Feature Engineering** →

   * Calculated `waiting_days` between scheduling and appointment
   * Grouped patients into age categories
   * Extracted appointment day of the week
4. **Exploratory Data Analysis (EDA)** →

   * Created visualizations to compare no-show behavior by gender, age group, waiting days, health conditions, and SMS reminders.
5. **Insights** → Converted findings into a data story with charts.

---

## 📊 Key Visuals & Insights

* **Age Group vs. No-Show** → Younger patients tend to skip more appointments.
* **Gender vs. No-Show** → Female patients dominate the dataset but attendance rates are similar.
* **Day of Week** → Appointments on certain weekdays show higher no-show rates.
* **Health Conditions** → Hypertension and diabetes do not strongly impact attendance.
* **SMS Reminder Effectiveness** → Receiving an SMS does not always guarantee attendance.

---

## 🚀 How to Use

* Open the Jupyter Notebook: `Medical_Appointment_No_Show_Analysis.ipynb`
* Explore datasets (`medical_appointments_cleaned.xlsx`, `No_Show.xlsx`)
* Check `.png` charts for quick insights.

---

## 👤 Author

## **Navin J** – Aspiring Data Analyst | Python, SQL, Power BI, Excel
