## 1. Introduction
- **1.1 Purpose**  
Poor financial management can be one of the most significant mistakes people make, and it can be the difference between success and failure. According to the SCF (Survey of Consumer Finances), 32% of working-age American adults (around 58 million people) have $0 saved for retirement. Additionally, studies from the US Federal Reserve reveal that while 45% of Americans feel confident managing investments, 55% remain uncertain about their financial decisions.
MyFinPlanner is a web application designed to help individuals keep track of their personal finances through a more intuitive and personalized alternative. By offering tools for budgeting, expense tracking, and investment monitoring, the app aims to empower users to make better financial decisions and develop healthy financial habits.


- **1.2 Scope**  
**MyFinPlanner** is a comprehensive personal finance management tool designed to deliver a user-friendly interface and personalized insights, empowering users to take control of their finances.

**Primary Functionality:**
The application enables users to set financial goals, create monthly budgets, and monitor spending patterns. With real-time data updates, users can ensure accuracy and relevance in tracking their financial activities.

**Revolutionary AI Feature:**
MyFinPlanner will revolutionize the market with its groundbreaking feature: **MyFinancePal**, an AI-powered personal finance manager with the following characteristics:
1. Automation: MyFinancePal automates financial tracking, eliminating the need for manual data analisis.
1. Insights: It provides visual financial summaries, helping users understand their spending habits with greater clarity.
1. Personalized Recommendations: Leveraging advanced AI analytics, MyFinancePal delivers tailored budget recommendations, detects spending anomalies, and offers actionable advice to optimize financial decisions.
**Unlike traditional budgeting apps**, MyFinancePal elevates personal finance management by using artificial intelligence to analyze patterns and provide real-time, adaptive guidance, ensuring users stay on track with their financial goals.

- **1.3 Product Overview**  
  - **1.3.1 Product Perspective**
MyFinPlanner will be mostly developed using Django Framework, with Python programming language. It will integrate SQLite Databases for storing user data such as username, password, historical financial transactions and investments. Bootstrap will be implemented for compatibility across devices and screen size. Additionally, version control will be managed via GitHub, allowing efficient collaboration and source code management.

While the majority of the interfaces and design will be developed by the team, external APIs will be integrated to enhance the application's functionality. These will include OpenAI ChatGPT, which will provide financial insights and reports, as well as financial APIs like Polygon.io and FinHub, which will keep users' investments and assets up to date.

  - **1.3.2 Product Functions**  
MyFinPlanner takes personal finance management to the next level with the power of AI. This web application aims to teach young individuals how to track and manage their financial lives while ensuring proper organization and decision-making to achieve optimal financial health.
By tracking financial movements, profits, withdrawals, custom budgets, and category creation, MyFinPlanner will help users turn their financial goals — previously seen as unreachable — into tangible and achievable milestones.
Through the integration of various APIs, MyFinPlanner will allow users to track their investments in stocks, funds, cryptocurrencies, and more. Users will have complete control, monitoring current prices, market trends, daily/monthly/yearly profits or losses, ROI, and the current amount invested. Powered by AI, MyFinPlanner will serve as an exclusive financial partner, providing the best suggestions for investments, predicting trends, and advising on whether to withdraw or invest more, as well as offering daily economic news for informed decision-making.
As the cherry on top, MyFinPlanner will generate comprehensive reports on users' financial data, transactions, and investments. These reports will include tailored recommendations and insights, ensuring users gain a deeper understanding of their finances and are equipped to make better decisions.

  - **1.3.3 User Characteristics**  
The target audience of MyFinPlanner includes individuals from various backgrounds, but with a primary focus on:
1. **Young Individuals:** People who are beginning to manage their finances and looking for tools to guide them in building solid financial habits from an early age.
1. **Adults Seeking Financial Change:** Individuals who may be dissatisfied with their current financial situation and are seeking ways to regain control and improve their financial well-being.
1. **People Struggling with Poor Money Management:** Individuals who have experienced challenges in managing their finances effectively, leading to a lack of savings, debt, or other financial concerns.
1. **People with Low Financial Literacy:** Users who may not have formal financial education but want to learn how to budget, save, and make better investment decisions.
1. **Financially Ambitious Individuals:** Those who are actively looking to improve their financial situation, make smart investments, and achieve long-term financial goals.
1. **Tech-Savvy Individuals:** People who are comfortable with digital tools and are looking for a modern, intuitive platform to help them manage their finances.
1. **Individuals Seeking Financial Stability:** People who wish to achieve stability, avoid financial stress, and plan for a secure future through better budgeting and investment practices.
1. **People Interested in Financial Education:** Those who want not only to track and manage their finances but also to learn more about financial planning, budgeting, and investment strategies.

In essence, MyFinPlanner is designed to assist anyone who is determined to improve their financial situation, whether they are beginners or seasoned individuals, by providing accessible tools, personalized insights, and actionable advice.

  - **1.3.4 Limitations**  
MyFinPlanner has several limitations that should be considered:
Internet Dependency – The application requires a stable internet connection for proper functionality, as it is a web-based platform. Users must have access to Wi-Fi or mobile data and a compatible browser to utilize its features, as a result, offline functionality is not implemented. Moreover, users will not be able to access real-time data, track investments, or receive AI-driven recommendations without an internet connection.
Reliance on External APIs – MyFinPlanner depends on third-party APIs for key functionalities, such as AI-driven financial recommendations and real-time stock market tracking. Any disruptions, rate limits, or changes in these external services may affect the availability or accuracy of insights provided by the application.

Scalability Constraints in MVP Phase – As a Minimum Viable Product (MVP), MyFinPlanner will initially support a limited number of users and transactions. The initial release may have restrictions in handling high user traffic or large volumes of financial data.
Financial Data Availability – The accuracy and scope of financial insights rely on the user-provided data and availability of integrated banking APIs. If users do not input complete or accurate financial details, the recommendations and analytics may be less effective.

- **1.4 Definitions**  
1. AI (Artificial Intelligence): The simulation of human intelligence in machines, allowing them to analyze data, learn from patterns, and make decisions or recommendations.

1. API (Application Programming Interface): A set of protocols and tools that allow different software applications to communicate and exchange data. MyFinPlanner uses APIs to retrieve financial data and enhance AI-driven insights.

1. DATABASE: A structured collection of data stored electronically, allowing efficient retrieval, modification, and management. MyFinPlanner uses an SQLite database to store user financial information securely.

1. MyFinancePal: An AI-powered financial assistant integrated into MyFinPlanner, responsible for automating financial tracking, generating insights, and providing personalized budget recommendations.

1. MyFinPlanner: A web-based personal finance management tool designed to help users track their finances, create budgets, and receive AI-powered financial recommendations.

1. Stocks: Shares of ownership in a company that investors can buy or sell. MyFinPlanner provides real-time stock market data and investment tracking.

1. Financial Health: The overall state of an individual’s personal financial situation, determined by factors such as income, expenses, savings, investments, and debt management.

1. Profit: The financial gain obtained when revenue exceeds expenses, investments, or costs.

1. Losses: When expenses or investment costs exceed revenue or returns.

1. Withdrawals: The action of removing funds from an account, budget, or investment portfolio.

1. Budget: A financial plan that allocates income to different expenses, ensuring controlled spending and financial stability.

1. Transactions: Financial operations that involve income or expenses, categorized and recorded to track financial movements.

1. Cryptocurrency: A digital or virtual currency that uses cryptography for secure transactions and operates on decentralized blockchain technology (e.g., Bitcoin, Ethereum).

## 2. References
Federal Reserve. (n.d.). Survey of Consumer Finances (SCF). Board of Governors of the Federal Reserve System. Retrieved from[ https://www.federalreserve.gov/econres/scfindex.htm](https://www.federalreserve.gov/econres/scfindex.htm)
Finnhub. (n.d.). Market News API Documentation. Retrieved from[ https://finnhub.io/docs/api/market-news](https://finnhub.io/docs/api/market-news)
Moneywise. (n.d.). Personal finance statistics. Retrieved from[ https://moneywise.com/research/personal-finance-statistics](https://moneywise.com/research/personal-finance-statistics)
Pew Research Center. (2024, December 9). Roughly half of Americans are knowledgeable about personal finances. Retrieved from[ https://www.pewresearch.org/short-reads/2024/12/09/roughly-half-of-americans-are-knowledgeable-about-personal-finances/](https://www.pewresearch.org/short-reads/2024/12/09/roughly-half-of-americans-are-knowledgeable-about-personal-finances/)
Polygon.io. (n.d.). Real-time and historical market data APIs. Retrieved from[ https://polygon.io/](https://polygon.io/)
PYMNTS. (2025). 78% of U.S. eMerchants want tech upgrades to improve checkout experience. Retrieved from[ https://www.pymnts.com/checkout-conversion/2025/78-of-us-emerchants-want-tech-upgrades-to-improve-checkout-experience/](https://www.pymnts.com/checkout-conversion/2025/78-of-us-emerchants-want-tech-upgrades-to-improve-checkout-experience/)
USA Facts. (n.d.). Retirement savings data project. Retrieved from[ https://usafacts.org/data-projects/retirement-savings](https://usafacts.org/data-projects/retirement-savings)
Alpha Vantage. (n.d.). Stock market and financial data APIs. Retrieved from[ https://www.alphavantage.co/](https://www.alphavantage.co/)
ChatGPT. (2025). Assistance in writing, formatting, and structuring content for MyFinPlanner. OpenAI.

## 3. Specific Requirements
- **3.1 External Interfaces**

EI01 – API Integration for Transaction Import: The system will integrate with third-party APIs to import financial transactions, using secure authentication protocols and standardized data formats.

EI02 – Responsive User Interface: The web application must have a responsive design, ensuring usability on desktops, tablets, and mobile devices.

EI03 – AI-Powered Insights API: The system will integrate with AI APIs to enhance financial insights, including:
1. Automated transaction categorization based on historical spending patterns.
1. Personalized budget recommendations using machine learning models.
1. Anomaly detection to identify unusual spending behavior.

The AI models will be optimized for low-latency predictions, ensuring responses within two seconds for real-time insights.

- **3.2 Functions**  
1. FR01 Sign up: When a user registers a new account, the User Management System MUST create a unique user profile that securely stores the user's email and encrypted password.
1. FR02 Log-in:When a user logs in, the User Management System must authenticate the user's credentials by verifying the email and encrypted password, granting access upon successful validation.
1. FR03 Password Recovery: AFTER a User forgets his password, the system must provide password recovery options through email verification.
1. FR04 Transaction details: When a registered user enters a new Financial Transaction, The system must allow users to input income and expenses with details such as amount, category, date, and description.
1. FR05 Edit/Delete Transactions: IN CASE a registered user wants to edit a transaction, the system should allow users to edit or delete recorded transactions while maintaining a history of modifications.
1. FR06 Categorize Transaction Automation: The Financial Management System could automatically categorize transactions based on predefined categories.
1. FR07 Set Custom Budgets: The budget management system MUST allow registered users to set monthly and custom budgets for different expense categories.
1. FR08 Budget Visual Insights: The Budget Management System COULD provide visual insights on budget consumption through charts and reports.
1. FR09 Budget Limit Alerts: The Budget Management System SHALL send notifications when spending approaches or exceeds set limits.
1. FR10 AI Spending Patterns:  The AI Management System MUST analyze spending patterns using AI to provide personalized financial advice.
1. FR11 Detect Anomalies: The AI Management System must detect anomalies in transactions and alert users of unusual spending behaviors.
1. FR12 Al Suggestions: The AI Management System SHOULD suggest optimized budget plans based on user financial history and goals.
1. FR13 Interactive Reports: The system MUST generate interactive reports on income, expenses, and savings trends based on AI analysis
1. FR14 Graphical Representations: The system COULD provide graphical representations of financial data for better insights.
1. FR15 Investment Management: The system must allow users to register investments, including stocks, cryptocurrencies (e.g., BTC, ETH), mutual funds, and other assets.
1. FR16 Real-time Investment Tracking: The system must provide real-time tracking of investment values through integrated financial APIs.
1. FR17 Label Investments: The system should allow users to categorize and label their investments (e.g., short-term, long-term, high-risk, low-risk).
1. FR18 Export Reports: The system COULD allow users to export reports in formats such as PDF and CSV
1. FR19 Set Financial Goals: The system must allow users to set financial goals (e.g., saving for a house, an emergency fund, or a vacation).
1. FR20 Track Progress Toward FG: The system should track progress toward financial goals and provide AI-driven recommendations to achieve them faster.
1. FR21 Investment Strategies: The system could integrate with investment features to suggest optimal saving or investment strategies based on user goals.

- **3.3 Usability Requirements**  
1. UR01 – Intuitive Interface: The interface must be simple and intuitive, allowing users without financial expertise to navigate and operate the application easily.
1. UR02 – Accessibility: The application must comply with accessibility standards to ensure easy easy access and usability
1. UR03 – Coherent Navigation: Navigation should be structured logically, ensuring users can access any main section within a maximum of three clicks.
1. UR04 – Visual Consistency: The application must maintain a uniform design (colors, typography, and iconography) across all views to enhance usability and recognition.

1. UR05 – Interface Response Time: Common interface operations (loading dashboards, opening transactions) must respond within two seconds.

- **3.4 Performance Requirements**  
1. PR01 – Data Import Time: Importing transactions via external APIs must complete within five seconds, even under variable network conditions.
1. PR02 – Automatic Classification: The AI-based transaction classification should be processed within two seconds.
1. PR03 – Concurrent User Support: The system must support at least 500 concurrent users without noticeable performance degradation (MVP scope adjustment).
1. PR04 – Data Queries: Queries related to basic financial history (e.g., monthly summaries, budget reports) must respond within a maximum of five seconds for average users and up to 10 seconds for users with high data volumes.
1. PR05 – System Scalability: The system architecture should support gradual scalability, allowing an increase in users and transaction volumes without significantly affecting performance.

- **3.5 Logical Database Requirements**  
1. DBR01 – Data Retention: The database must store at least three years of user transaction history 
1. DBR02 – Referential Integrity: The database must maintain referential integrity among tables, ensuring consistency between users, transactions, and budgets.
1. DBR03 – Indexing and Optimization: Frequently accessed data (e.g., monthly budgets, spending categories) must be indexed to ensure response times below 100 milliseconds.
1. DBR04 – Data Security: Since the application does not handle sensitive financial data (e.g., bank account numbers), encryption will be applied only to user credentials and authentication tokens.
1. DBR05 – Scalability and Maintenance: The database structure should support incremental scaling and allow backup and recovery processes without major service interruptions.

- **3.6 Design Constraints**
1. DC01 – Modern Web Technologies: The application will be developed using modern web technologies (HTML5, CSS3, JavaScript, and a framework such as React, Angular, or Vue) to ensure compatibility and maintainability.
1. DC02 – Compliance with Data Protection Regulations: The application must comply with general data protection regulations (such as GDPR) but will not process or store financial account information.
1. DC03 – AI Explainability: The AI-driven financial insights must provide basic explanations for recommendations, allowing users to understand suggested budgets or spending patterns.
1. DC04 – Cross-Browser Compatibility: The application must work properly on major browsers (Chrome, Firefox, Edge, and Safari) and adapt to different screen sizes.
1. DC05 – Availability and Maintenance: The architecture should allow seamless updates and maintenance with minimal downtime.