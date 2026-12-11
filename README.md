# Expense-Tracker

An expense and budget tracker for personal finances. Built with vanilla HTML, CSS and JS.

## About

Do you know where your money goes every month?
Expense tracker helps you record your expense and income, see your spending by category, and stay within your monthly.

## MVP (v0.1)

- Add an expense with amount, category, date and description.
- See the list of this month's expenses.
- Edit and delete an expense.
- See the total spent this month.
- Save data in the browser so it stays after closing it.
- Validate the form: amount, category and description are required.

## Data model

| Field       | Type   | Description                |
| ----------- | ------ | -------------------------- |
| id          | string | Unique identifier (UUID)   |
| amount      | number | Amount in cents            |
| category    | string | Category key (e.g. "food") |
| date        | string | ISO date (YYYY-MM-DD)      |
| description | string | What the expense was for   |

## Wireframe

![MVP wireframe](docs/wireframe.png)
