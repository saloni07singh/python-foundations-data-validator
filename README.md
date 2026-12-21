# Python Foundations: Data Quality & Transaction Validator

A beginner-friendly Python project that validates transaction records, handles invalid inputs, and calculates total revenue using fundamental Python programming concepts.

## Project Overview

This project simulates a basic transaction-processing system used in an e-commerce environment.

It accepts transaction amounts as strings, converts valid values into floating-point numbers, identifies invalid records, and generates a transaction summary.

The project was developed as an independent practical exercise alongside an Artificial Intelligence and Machine Learning internship.

## Objectives

- Understand Python data types and type conversion.
- Implement input validation using conditional statements.
- Handle conversion errors using exception handling.
- Process records using loops and functions.
- Calculate total revenue from valid transactions.
- Generate a structured transaction-processing report.

## Technologies Used

- Python 3
- Google Colab
- GitHub

## Concepts Implemented

| Concept | Application |
|---|---|
| Variables and data types | Storing transaction information |
| Lists | Managing transaction records |
| Type casting | Converting strings into floats |
| Functions | Organising processing logic |
| For loops | Iterating through records |
| Try-except | Handling invalid inputs |
| Dictionaries | Storing processing results |
| F-strings | Formatting the output report |

## Sample Input

```python
transactions = [
    "150.50",
    "200.00",
    "invalid",
    "89.90",
    "hello",
    "0.00"
]
```

## Sample Output

| Metric | Result |
|---|---:|
| Total records | 6 |
| Valid records | 4 |
| Invalid records | 2 |
| Total revenue | ₹440.40 |

## Project Structure

```text
python-foundations-data-validator/
│
├── README.md
├── 01_transaction_validator.ipynb
├── .gitignore
├── LICENSE
└── screenshots/
```

## How to Run

1. Open the notebook using Google Colab.
2. Select Runtime → Run all.
3. Observe the transaction-processing report.
4. Modify the sample transaction records to experiment with different inputs.

## Learning Outcomes

Through this project, I practised Python fundamentals, data validation, type conversion, exception handling, and structured reporting.

I also gained practical experience developing a notebook-based project and publishing it using GitHub.

## Future Improvements

- Read transaction records from CSV files.
- Add more comprehensive input validation.
- Generate downloadable processing reports.
- Introduce automated unit tests.
- Explore precise decimal arithmetic for financial calculations.

## Disclaimer

This is an independent educational project developed for learning and portfolio-building purposes. It is not a production financial transaction-processing system.

---

**Project Category:** Python Fundamentals / Data Validation  
**Development Environment:** Google Colab  
**Status:** Completed
