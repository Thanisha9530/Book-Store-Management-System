# Book Store Management System

A menu-driven console application built with **Python** and **MySQL** to demonstrate basic bookstore operations and relational database connectivity. This academic project was completed in **2024** and is provided as a Google Colab notebook.

## Features

- User signup and login
- Book inventory management, including adding books and checking/searching available books
- Sales processing and stock updates
- Sales record viewing and income calculation
- Staff record management, including adding, viewing, and removing staff
- MySQL database tables for application data

## Technologies

- Python 3
- MySQL
- `mysql-connector-python`
- Google Colab (development and execution environment)
- SQL

## Project file

| File | Description |
|---|---|
| `BookStore_Management.ipynb` | Main Google Colab notebook containing the setup and application code |
| `requirements.txt` | Python package dependency |

## Run the project

1. Open `BookStore_Management.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run the first setup cell. It installs MySQL and the Python connector, starts the MySQL service, and creates a temporary password for the current Colab runtime.
3. Run the application cell.
4. Follow the menu prompts in the notebook output.

You can also install the Python connector in another compatible environment with:

```bash
pip install -r requirements.txt
```

The notebook's database setup commands are written for Google Colab's Linux environment; running it elsewhere requires adapting the MySQL installation and service setup.

## Important limitations

- This is a console-based academic demonstration, not a website, mobile app, or graphical desktop application.
- Google Colab runtimes are temporary. A runtime reset may remove the local MySQL database and its records; run the setup cell again to restart.
- The current application stores user account passwords in plaintext. It is not suitable for real user accounts or production deployment. Password hashing and stronger authentication should be implemented before real-world use.
- Use sample/test data only.

## Project overview and documentation

Built a Python and MySQL bookstore management system (2024) implementing relational schema design, user authentication, and end-to-end CRUD operations across inventory, sales history, and staff records.
