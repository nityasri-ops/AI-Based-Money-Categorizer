# AI-Powered Money Categorizer

> **Understand your money. Spend smarter.**

AI-Powered Money Categorizer is a smart money management website that helps users track income and expenses, automatically sort each transaction into a category, and see clearly **where their money goes**.

This is a college project for **FSFE-Projects**, built as a working front-end prototype with AI-based features planned for future development.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Features](#features)
- [How It Works](#how-it-works)
- [Smart Categorization](#smart-categorization)
- [Dashboard](#dashboard)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Future Enhancements](#future-enhancements)
- [Team](#team)

---

## Problem Statement

- People struggle to track daily expenses.
- Spending is scattered across different categories.
- Users often don't know where most of their money is going.
- Manual expense tracking takes a lot of time.
- It is hard to spot spending patterns.

## Objectives

- Track income and expenses.
- Automatically categorize expenses.
- Understand spending patterns.
- Visualize expenses using charts.
- Provide useful spending insights.
- Help users manage money more effectively.

## Features

| Feature | Status |
|---|---|
| Income & expense tracking | Prototype |
| Keyword-based expense categorization | Prototype |
| Spending dashboard (income, expenses, balance) | Prototype |
| Category-wise analysis with charts | Prototype |
| Budget management and alerts | Planned |
| AI-powered, personalized spending insights | Planned |

## How It Works

```
Add Transaction → Categorize → Analyze → Visualize → Insights
```

1. The user enters a transaction (description and amount).
2. The website identifies whether it is income or an expense.
3. The expense is categorized automatically.
4. The dashboard is updated.
5. Charts show spending patterns.
6. Insights help the user understand their habits.

## Smart Categorization

The prototype reads the transaction description and matches keywords to a category.

| Description | Category |
|---|---|
| Pizza | Food |
| Bus Ticket | Transport |
| Movie | Entertainment |
| Books | Education |
| Electricity Bill | Bills |

> **Current:** keyword-based categorization.
> **Planned:** AI-based categorization that can understand new, unseen transactions.

## Dashboard

The dashboard shows:

- Total Income
- Total Expenses
- Remaining Balance
- Transaction History
- Expense Categories
- Spending Charts

<!-- Add a screenshot of your website here, for example: -->
<!-- ![Dashboard](screenshots/dashboard.png) -->

## Tech Stack

**Prototype (current)**

- HTML
- CSS
- JavaScript

**Planned for future versions**

- React
- Java / Spring Boot
- MySQL
- AI API for intelligent categorization and insights

## Getting Started

> Update these steps if your project is set up differently.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git

# 2. Go into the project folder
cd <your-repo-name>

# 3. Open the website
# Double-click index.html, or run a simple local server:
python -m http.server 8000
# then visit http://localhost:8000
```

No installation or build step is needed for the HTML/CSS/JavaScript prototype.

## Project Structure

> Replace this with your actual files.

```
├── index.html      # Main page
├── style.css       # Styling
├── script.js       # Transaction logic and categorization
└── README.md
```

## Future Enhancements

- AI-powered transaction understanding
- Monthly spending reports
- Personalized financial insights
- Budget alerts
- User login and authentication
- Database storage
- Mobile-friendly design
- Voice-based expense entry

## Team

| Name |
|---|
| T. Nitya Sri |
| D. Bhavya Sree |

**Under the supervision of:** Dr. G. Sudhakar, Assoc. Professor, Dept-CSE
**Subject:** FSFE-Projects

---

*Know where it goes. Make every rupee count.*
