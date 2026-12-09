# Retail Manager — Python Tkinter Point-of-Sale and Inventory App

A desktop retail management system written in Python with Tkinter and SQLite: an employee side that builds a customer bill and saves it, and an admin side that manages products, employees and invoices.

> **Attribution:** this repository is a copy of [`realmacaw/real-mart`](https://github.com/realmacaw/real-mart), a school mini-project written by macaw (the `__author__` in `main.py` is `"macaw"`, and the only commit here is theirs). It is kept as a reference project, not presented as original work.

## What it is and the problem it solves

A small shop needs two things from software: a till that produces a bill and records it, and a way to keep the product list and staff accounts current. This app does both from one SQLite file, with no server and no internet: an employee signs in, searches products by category and subcategory, adds them to a cart, enters the customer's name and number, and saves the bill; an admin signs in and adds, updates, searches or deletes products, manages employees, and looks up saved invoices.

It is a Windows/Linux/macOS desktop app. Every screen is a Tkinter window, and all data lives in `Database/store.db`.

## Tech stack

| Layer | What is used | Version |
|---|---|---|
| Language | Python | 3.7 as stated by the original project; any Python 3 with Tkinter works |
| GUI | Tkinter (`tkinter`, `ttk`, `scrolledtext`) | bundled with Python |
| Database | SQLite via the `sqlite3` standard module | bundled with Python |
| Other imports | `os`, `re`, `random`, `string`, `datetime`, `time` | standard library |

There are no third-party packages: nothing to `pip install`, no requirements file, no virtual environment needed beyond Tkinter being present (on Debian/Ubuntu it is the `python3-tk` package).

## Requirements

- Python 3 with Tkinter available (`python3 -c "import tkinter"` should print nothing).
- A display: this is a desktop GUI, so it will not run over plain SSH without X forwarding.
- The `python` command on your `PATH`: `main.py` opens the other modules with `os.system("python employee.py")` and `os.system("python admin.py")`.

## Run it locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Nourhan392003/real-mart.git
   cd real-mart
   ```

2. Run the entry point **from the repository root**, because every path in the code is relative (`./Database/store.db`, `./images/...`):

   ```bash
   python main.py
   ```

3. On the main window, choose the **employee** side (billing) or the **admin** side.

## Configuration

There is no configuration file and no environment variable. Two things are worth knowing:

- **Database:** `Database/store.db` is committed with the project and holds the schema and sample rows. Back it up before you change anything; deleting it means an empty shop with no tables.
- **Accounts:** there is no sign-up screen. The login reads `emp_id` and `password` from the `employee` table, and the admin side additionally requires `designation` to be `Admin`. The database ships with one seeded employee whose designation is `Admin`; open `Database/store.db` in any SQLite viewer (or with `sqlite3 Database/store.db`) to read its `emp_id` and `password`.

## How to use it

**Employee side (billing).** Sign in with an employee id and password. The billing window searches products by category and then subcategory, adds a selected product to the cart, lets you change quantity, remove lines or clear the cart, shows the running total, and takes the customer's name and phone number. Saving writes one row to the `bill` table (bill number, date, customer name, customer number, the line details) and generates a bill number for the invoice; a lookup field finds a saved bill by its number.

**Admin side.** Sign in with an account whose designation is `Admin`. The admin menu opens:

- **Inventory** — search a product, add a product, update a product, delete a product.
- **Employees** — add and update employee records.
- **Invoices** — look up a saved bill by number.
- **About Us** — the project's info screen.

**Main window.** Two image buttons on a full-window background, one per side, plus a close handler that asks for confirmation.

## Project structure

```
main.py              Entry point: full-window background, the two side buttons, exit confirmation
employee.py          Employee login, billing window, cart, bill save and lookup
admin.py             Admin login, admin menu, inventory and employee management, invoice lookup
Database/
  store.db           SQLite database: employee, inventory, raw_inventory, bill
  raw_inventory.csv  Source rows for the raw_inventory table
images/              Screens for the Tkinter windows (backgrounds and buttons)
fonts/               Podkova and Poppins TTFs (not referenced by the code)
```

Database schema, as it exists in `Database/store.db`:

| Table | Columns |
|---|---|
| `employee` | `emp_id` (primary key), `name`, `contact_num`, `address`, `aadhar_num`, `password`, `designation` |
| `inventory` | `product_id` (autoincrement), `product_name`, `product_cat`, `product_subcat`, `stock`, `cp`, `sp`, `totalcp`, `totalsp`, `assumed_profit`, `vendor`, `vendor_phoneno` |
| `raw_inventory` | `product_id`, `product_name`, `product_cat`, `product_subcat`, `stock`, `mrp`, `cost_price`, `vendor_phn` |
| `bill` | `bill_no` (primary key), `date`, `customer_name`, `customer_no`, `bill_details` |

## Tests

There are no tests: no test file, no test runner and no CI. Verification is manual:

1. `python main.py`, open the admin side, and sign in with the seeded admin account.
2. Add a product in **Inventory**, then search for it and confirm it appears; update its stock and confirm the change; delete it.
3. Open the employee side and sign in, add the product to a cart, change the quantity, and check the total updates.
4. Save the bill with a customer name and number, then look it up by number in **Invoices**.

## Known limits

- Passwords are stored in plain text in the `employee` table. This is fine for a school project on a local machine, and unacceptable for anything real: a production version needs hashed passwords (`hashlib.scrypt` or `bcrypt`) and a proper login session.
- The GUI opens child windows with `os.system("python …")`, so a `python` executable must be on the PATH, and running from a different working directory breaks the relative database and image paths.
- `raw_inventory.csv` and the `raw_inventory` table are import scaffolding; the billing screen reads `inventory`, not `raw_inventory`.
