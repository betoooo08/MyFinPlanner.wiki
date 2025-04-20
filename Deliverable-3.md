# Deliverable 3: MVP

## 1. Architecture & Data

### 1.1 Deployment Diagram
Below is the updated deployment diagram, considering the requirements implemented in this sprint.

**Deployment Diagram:**  
![Deployment Diagram](path/to/your/deployment-diagram.png)

**Changes made:**  
- Integrated a client-server architecture with Django backend and SQLite database.
- Included OpenAI and FinHub APIs for intelligent insights and real-time investment tracking.
- Added local/digital hosting components.

---

### 1.2 Component Diagram
This diagram represents the software components and their dependencies.

**Component Diagram:**  
![Component Diagram](path/to/your/component-diagram.png)

**Changes made:**  
- Separated components into `Frontend`, `Backend`, `Financial Insights Engine`, and `External APIs`.
- Added dependencies between Django modules and API services.

---

### 1.3 Data Model
The relational database model was improved to reflect budgets, goals, transactions, and user interactions.

**Entity-Relationship Diagram (ERD):**  
![Data Model](path/to/your/data-model.png)

**Data Dictionary:**

| Table         | Attribute         | Description                                  |
|---------------|-------------------|----------------------------------------------|
| Users         | id                | Unique identifier for each user              |
| Transactions  | amount            | Amount involved in the transaction           |
| Goals         | target_amount     | Target savings amount set by the user        |
| Contributions | date              | Date of contribution to a goal               |
| Budgets       | category          | Category name for budget allocation          |

**Changes made:**  
- Added tables to represent budgets and financial goals.
- Connected contributions to their respective goals via foreign keys.

---

## 2. Corporate Image

- **Logo:**  
![Logo](path/to/your/logo.png)

- **Slogan:**  
_"Your money, your plan, your future 💸📊"_

- **Main Interfaces:**  
Screens where the brand identity is clearly integrated:

**Main dashboard screen:**  
![Dashboard Screenshot](path/to/your/screenshot-dashboard.png)

**Transactions screen:**  
![Transactions Screenshot](path/to/your/screenshot-transactions.png)

**Goals screen:**  
![Goals Screenshot](path/to/your/screenshot-goals.png)

---

## 3. Repository

- **GitHub Repository:**  
[Link to the repository](https://github.com/yourusername/yourproject)

- **Commits:**  
All team members have contributed with clear, descriptive commits.  
Check the commit history for details.

- **`requirements.txt`:**  
Includes all dependencies needed to run the application:
```bash
Django==4.2.5
openai==1.13.3
pandas
matplotlib
...
