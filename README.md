# 🛒 Online Shopping System

A command-line Online Shopping System written in Python. It allows users to browse a product catalog, manage a shopping cart with stock validation, and complete orders with automatic receipt generation and JSON persistence.

## ✨ Features

* **Product Catalog:** Browse available products with live pricing and stock quantities.
* **Shopping Cart Management:** Add items, specify quantities, remove items, and view itemized subtotals.
* **Stock Validation:** Prevents users from adding more items than available in inventory and automatically deducts stock upon checkout.
* **Order Processing & Receipts:** Generates unique Order IDs, timestamps, and customer receipts.
* **Persistent Data Storage:** Automatically saves inventory updates in `products.json` and completed transactions in `orders.json`.

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Storage:** JSON (Standard `json`, `os`, and `datetime` modules—zero external dependencies required)

## 🚀 Getting Started

### Prerequisites
* Python 3.6 or higher installed on your system.

### Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com<your-username>/online-shopping-system.git
   cd online-shopping-system
   ```

2. **Run the program**
   ```bash
   python shop.py
   ```

## 📂 Project Structure

```text
online-shopping-system/
├── shop.py             # Main application source code
├── products.json       # Auto-generated product inventory file
├── orders.json         # Auto-generated order history file
└── README.md           # Project documentation
```

## 📄 License

This project is licensed under the MIT License.

