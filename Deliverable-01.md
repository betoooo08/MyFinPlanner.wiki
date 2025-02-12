# MyFinPlanner Wiki

## 1. Introduction

### 1.1 Purpose

Poor financial management can be one of the most significant mistakes people make, and it can be the difference between success and failure. According to the SCF (Survey of Consumer Finances), **32% of working-age American adults (around 58 million people) have $0 saved for retirement**. Additionally, studies from the US Federal Reserve reveal that while **45% of Americans feel confident managing investments, 55% remain uncertain about their financial decisions**.

**MyFinPlanner** is a web application designed to help individuals track their personal finances through a more intuitive and personalized alternative. By offering tools for **budgeting, expense tracking, and investment monitoring**, the app aims to empower users to make better financial decisions and develop healthy financial habits.

---

### 1.2 Scope

**MyFinPlanner** is a **comprehensive personal finance management tool** that provides a user-friendly interface and personalized insights, enabling users to take control of their finances.

#### **Primary Functionality**
- Set **financial goals**, create **monthly budgets**, and monitor **spending patterns**.
- Utilize **real-time data updates** for accuracy and relevance in financial tracking.

#### **Revolutionary AI Feature**
**MyFinPlanner** introduces **MyFinancePal**, an **AI-powered personal finance manager** with the following features:
- **Automation** – Eliminates manual tracking by automatically categorizing transactions.
- **Insights** – Provides visual financial summaries to help users understand their spending habits.
- **Personalized Recommendations** – Uses **AI analytics** to deliver **tailored budget recommendations**, detect **spending anomalies**, and offer **actionable financial advice**.

Unlike traditional budgeting apps, **MyFinancePal** enhances financial management by leveraging **artificial intelligence** to analyze patterns and provide **real-time, adaptive guidance**, ensuring users stay on track with their financial goals.

---

### 1.3 Product Overview

#### **1.3.1 Product Perspective**
**MyFinPlanner** is a **web application** developed as part of the **Project Integration Course**. It will function as an **independent system** with potential **third-party platform integration** via APIs.

#### **1.3.2 Product Functions**
- Income and expense tracking.
- AI-powered automatic transaction categorization.
- Interactive financial dashboard with visual reports.
- Budget alert notifications.
- Spending pattern analysis.
- AI-generated personalized financial recommendations.

#### **1.3.3 User Characteristics**
The system is designed for users seeking to improve their **personal financial management**, including:
- **Students**
- **Employees**
- **Entrepreneurs**

Users are expected to have basic knowledge of **web applications**.

#### **1.3.4 Limitations**
- Supports **personal accounts only**, not **business accounts**.
- **Advanced AI functionalities** will be available in future versions.
- Requires an **internet connection** for full operation.

---

## 2. References
1. _(To be added)_

---

## 3. Specific Requirements

### 3.1 Key Functional Requirements
- **Transaction Logging** – Users can manually **log income and expenses** by entering the **amount, date, description, and category**.
- **Automated Expense Categorization** – An **AI-driven system** will **automatically classify** transactions into categories like **food, transportation, healthcare**, etc.
- **Budget Configuration** – Users can **set budget limits** per category and receive **alerts** when approaching or exceeding them.
- **Graphical Reports & Dashboards** – Display **interactive graphs** summarizing **income, expenses, and financial trends**.
- **User Authentication & Security** – Implement **secure authentication** (password protection, two-factor authentication) to **safeguard user financial data**.

---

### 3.2 Key Usability Requirements
- **Intuitive Interface** – The UI must be **user-friendly**, allowing users to easily log transactions and monitor finances.
- **Consistent Visual Design** – The application should maintain a **cohesive design** in terms of **colors, typography, and icons** to enhance user experience.

---

### 3.3 Key Performance Requirements
- **Fast Response Time** – Basic operations (e.g., transaction logging, history lookup) must execute in **under 2 seconds**.
- **Concurrent User Support** – The system should support **at least 1,000 concurrent users** without performance degradation.

---

### 3.4 Key Database Requirements
- **Financial Data Retention** – The database should store **at least 5 years** of transaction history per user.
- **Data Security** – Sensitive financial data must be **encrypted both at rest and in transit**.

---

### 3.5 Initial Constraints & Limitations
- **Modern Web Technologies** – The application will be developed using **modern web frameworks** such as:
  - **Frontend:** React, Angular, or Vue.js
  - **Backend:** Node.js, Python, or Java
- **Regulatory Compliance** – The system must comply with **data protection regulations** such as **GDPR** and **ISO 27001** to ensure **user privacy**.
