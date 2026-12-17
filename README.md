# TezBozor — Product Analytics Module

A Python-based product analytics module for an online grocery store. It processes product inventory data and generates useful insights about pricing, ratings, stock availability, discounts, and warehouse value.

## Overview

TezBozor demonstrates how Python's functional programming tools can simplify data processing and product analytics.

## Features

- Sort products by price.
- Identify top-rated products.
- Filter products by stock availability.
- Filter products by category.
- Extract product names.
- Calculate discounted prices.
- Find the cheapest and most expensive products.
- Calculate total warehouse inventory value.
- Classify products by price.
- Identify low-stock products.
- Sort products by category and price.

## Technologies

- Python 3
- Lambda Functions
- `sorted()`
- `filter()`
- `map()`
- `max()` and `min()`
- `sum()`

## Project Structure

```text
tezbozor-lambda/
├── data.py
├── analytics.py
├── main.py
├── README.md
└── .gitignore
```

## Installation and Usage

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Open the project directory:

```bash
cd tezbozor-lambda
```

3. Run the application:

```bash
python main.py
```

## Example Output

```text
=== TezBozor report ===
1. By price: ['Bread', 'Milk', 'Sugar', 'Apple', 'Juice', 'Banana', 'Rice', 'Tea', 'Cheese', 'Honey']
2. Top 3 rated: ['Bread', 'Honey', 'Cheese']
3. In stock: ['Apple', 'Bread', 'Rice', 'Milk', 'Cheese', 'Tea', 'Honey', 'Juice']
4. Drinks: ['Tea', 'Juice']
5. 10% discount: [('Milk', 12600), ('Cheese', 85500)]
6. Most expensive: Honey | Cheapest: Bread
7. Stock value: 5931000 UZS
8. Labels: [('Apple', 'cheap'), ('Banana', 'cheap'), ('Bread', 'cheap'), ('Rice', 'expensive')]
9. Low stock: ['Cheese', 'Honey', 'Juice']
10. Category, then price: ['Bread', 'Milk', 'Cheese', 'Juice', 'Tea', 'Apple', 'Banana', 'Sugar', 'Rice', 'Honey']
```

## Author

Muhammadali Tillabayev

## Learning Objectives

This project was developed as a practical exercise in Python lambda functions, functional programming, and data processing.
