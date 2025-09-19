# Expense Tracker

## Overview
My app is a simple and effective expense tracker that helps users record, categorize, and monitor their spending. It gives a clear picture of where money goes, making budgeting easier and smarter financial decisions possible. This is especially useful for anyone who wants to save money, avoid overspending, and stay on top of their finances.

## Problem Statement
Tracking expenses is often tedious and inconsistent — many people rely on notes, spreadsheets, or memory, which leads to errors and overspending. Existing apps can feel bloated, overly complex, or locked behind paywalls. This app focuses on a minimal yet powerful solution: quick entry, clear visualization, and smart categorization, without unnecessary distractions.

## Target Users
-College students who want to budget on a tight allowance.
-Young professionals managing rent, bills, and daily spending.
-Families looking to track household expenses.
-Freelancers/entrepreneurs who need to keep business and personal expenses separate.

## Core Features (MVP)
-[]Add, edit, and delete expenses.
-[]Categorize expenses (e.g., food, transport, rent, etc.).
-[]View daily, weekly, and monthly summaries.
-[]Simple data visualization (charts/graphs).
-[]Local storage persistence (no login required).
-[]Responsive UI for desktop and mobile.

## Technical Stack
| Layer | Technology | Justification |
|-------|------------|---------------|
| Frontend | React | Fast, component-based UI development with flexibility for web/app. |
| Styling | Tailwind CSS | Utility-first, responsive styling for clean UI design. |
| Type Safety | TypeScript | Prevents runtime errors, improves maintainability. |
| State | React Hooks | Lightweight state management for expense data and filters. |
| Data | LocalStorage (MVP), Firebase/SQLite (future) | Start with simple persistence, expand to cloud sync. |
| Deployment | Vercel | Seamless deployment, CI/CD, and scalability. |

## Project Timeline
[TODO: Plan what you'll build each week]
- **Week 1**:
    * Initialize project with React + TypeScript + Vite.
    * Set up Tailwind CSS and basic folder structure.
    * Create a simple homepage layout. 
- **Week 2**: 
    * Build “Add Expense” form (title, amount, category, date).
    * Store expenses in state (React hooks).
    * Add ability to delete expenses.
- **Week 3**: 
    * Implement editing expenses.
    * Persist expenses using LocalStorage.
    * Add basic validation for inputs.
- **Week 4**: 
    * Create category filtering (Food, Transport, Rent, etc.).
    * Add summary view (daily/weekly/monthly totals).
- **Week 5**: 
    * Integrate charts/graphs (Recharts or Chart.js).
    * Show spending breakdown by category.
- **Week 6**: 
    * Make UI fully responsive (desktop + mobile).
    * Polish design with Tailwind utilities.
- **Week 7**: 
    * Add sorting (by date, by category, by amount).
    * Add search functionality for expenses.
- **Week 8**: 
    * Refactor code for scalability (custom hooks, components).
    * Write basic unit tests (Jest + React Testing Library).
- **Week 9**: 
    * Deploy to Vercel.
    * Fix deployment and build issues.
- **Week 10**: 
    * Document everything (README polish, screenshots, demo video).
    * Stretch goals: experiment with Firebase/SQLite for cloud sync.

## Getting Started

git clone https://github.com/<your-username>/expense-tracker.git
cd expense-tracker

npm install

npm run dev


## Development Process
Branching: Use feature branches (feature/add-expense-form, feature/charts) and merge into main.

Commits: Write clear commit messages (feat: add expense form / fix: chart rendering bug).

Reviews: Self-review before merging, open to PRs for feedback.

Testing: Add unit tests for critical functions/components.

Deployment: Auto-deployed to Vercel on merge to main.

## Architecture Decisions
See [docs/decisions](./docs/decisions) for detailed technical decisions.

## Contributing
[TODO: How can others contribute or give feedback?]

## Learning Goals
- [ ] Strengthen React + TypeScript fundamentals.
- [ ] Implement persistent storage with LocalStorage (and explore Firebase later).
- [ ] Gain hands-on experience with Tailwind for responsive design.
- [ ] Practice data visualization with charting libraries.
- [ ] Learn CI/CD basics with Vercel deployment.

## Author
Azm Karim
* GitHub: github.com/azmkarim
* LinkedIn: linkedin.com/in/azmkarim

## License
This project is licensed under the MIT License — free to use and modify.

## Acknowledgments
FreeCodeCamp
* for tutorials.

React Docs
* for guidance on hooks and components.

Tailwind Docs
* for styling help.

Chart.js / Recharts
* for visualization inspiration.