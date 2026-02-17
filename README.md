# 🗓️ Simple Employee Vacation Tracker  
![EXCEL](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)

This project presents a professional **Excel-based vacation management system** designed to efficiently track, calculate, and visualize employee vacation periods.

The solution is fully automated using advanced Excel formulas, structured tables, and dynamic visual components — built to support **clear vacation planning, historical tracking, and formal approval processes** within a company.

---

## 🎯 Project Objectives

- Maintain a structured and reliable vacation history per employee  
- Automatically calculate available vacation days based on years of service  
- Provide a dynamic and adjustable vacation calendar  
- Improve internal planning and absence management  
- Generate a printable and formal vacation approval document  

---

## 🗂 Workbook Structure

The solution contains **2 main worksheets**:

### 📅 Vacation Calendar (Interactive Format)

This sheet contains the visual and interactive vacation management interface.

![Vacation Calendar](https://github.com/fcosolis/Simple-Employee-Vacation-Tracker-/blob/main/Screenshot%20(2).png)

#### Key Features:

- Adjustable calendar title  
- Configurable analysis year  
- Selectable starting month  
- Customizable first day of the week  
- Employee selection dropdown  
- Automatic visualization of vacation days taken  
- Employee information panel displaying:
  - Employee Number  
  - Name  
  - Position  
  - Hire Date  
  - Total Vacation Days  
  - Used Vacation Days  

The calendar automatically highlights vacation days taken by the selected employee, making internal planning simple and intuitive.

It also includes a **printable approval section** with designated signature spaces for:
- Employee  
- Team Leader  
- Manager  

This allows the document to serve as a formal vacation request format.

---

### 📊 2️⃣ Records Sheet

This sheet contains the structured database of the system, organized into three main tables:

![Records Sheet](https://github.com/fcosolis/Simple-Employee-Vacation-Tracker-/blob/main/Screenshot.png)

#### 👥 Employees Table

| ID | Employee No. | Name | Position | Hire Date | Total Vacation Days | Used Days |
|----|--------------|------|----------|------------|---------------------|------------|

Stores all employee master data and automatically reflects vacation balances.

---

#### 📝 Vacation Records Table

| ID | Employee No. | Name | Start Date | End Date | Days Used |
|----|--------------|------|------------|----------|------------|

Tracks each vacation period taken by employees and feeds the calendar visualization.

---

#### 📆 Vacation Policy Table

| ID | Years of Service | Vacation Days |
|----|------------------|---------------|

Defines the number of vacation days employees are entitled to based on their years of service.  
This structure enables automatic calculation of available days according to company policy or labor regulations.

---

## 🛠️ Tools & Technologies

- **Microsoft Excel**
  - Structured Tables
  - Advanced formulas
  - Dynamic calculations
  - Conditional formatting
  - Data validation
  - Interactive calendar design

> ⚠️ This project does **not** use VBA or macros.  
> All automation is achieved using advanced Excel functionality only.

---

## 📌 Key Skills Demonstrated

- Structured workbook architecture  
- Automated vacation day calculation logic  
- Policy-based entitlement modeling  
- Dynamic calendar design  
- Data validation and integrity control  
- Business-oriented document formatting  
- HR process optimization through Excel  

---

## 📎 Disclaimer

This project was created for **educational and portfolio purposes only**.  
The data used in this project is fictional and does not represent any real company or employees.

---

## 👤 Author

**Francisco Solis**  
Data Analyst | Excel | Business Process Optimization  
