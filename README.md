# Bookstore Management System

## About the Project
The Bookstore Management System is a Python-based project that helps manage book inventory, record sales, generate sales reports, and visualize sales data.

The project uses Object-Oriented Programming (OOP), Pandas, Matplotlib, and Seaborn.

## Features
1. **Add Book** – Add new books to the inventory.
2. **Remove Book** – Remove books from the inventory.
3. **Update Stock** – Add or remove book quantities.
4. **Record Sales** – Record book sales and automatically update inventory.
5. **Display Inventory** – View all available books.
6. **Generate Sales Report** – Calculate total transactions, books sold, revenue, best-selling books, and genre-wise revenue.
7. **Data Visualization** – Display sales data using:
   - Bar Chart – Total sales by genre and author.
   - Line Graph – Monthly sales trends.
   - Pie Chart – Revenue share by genre.
   - Heatmap – Correlation between book prices and sales volumes.

## Technologies Used
- Python
- Object-Oriented Programming (OOP)
- Pandas
- NumPy (imported; no direct NumPy operations currently)
- Matplotlib
- Seaborn
- CSV File Handling

## Project Structure
```text
Bookstore-Management-System/
│
├── main.py
├── inventory.csv
├── sales.csv
└── README.md
```

## How to Run

1. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn
```

2. Keep `main.py`, `inventory.csv`, and `sales.csv` in the same project directory.

3. Run the Python program:

```bash
python main.py
```

## Data Storage
- `inventory.csv` stores book details such as title, author, genre, price, and quantity.
- `sales.csv` stores sales records, including date, book title, quantity sold, and total revenue.

## Author
**Jay Prajapati**