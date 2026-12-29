# SKLS RMS Desktop

A restaurant management program for one Windows computer, in use at a restaurant. It works without internet, in Arabic and English.

**Built with:** Python, PySide6, Qt Quick (QML), SQLAlchemy, SQLite, PyInstaller · **Version:** 3.0

![Point of sale](images/point-of-sale.png)

This is a separate product from [SKLS RMS](https://github.com/mabdelmoneim/skls-rms-showcase), the web system that runs online.

## What it does

- **Orders:** dine-in, takeaway and delivery, with a normal and a touch-screen point of sale. Orders can be held, edited, refunded and reprinted.
- **Kitchen tickets:** when an order changes, the kitchen gets only what was added or cancelled, not the whole order again.
- **Tables and reservations:** table status, running balance and bookings.
- **Delivery offices:** tracks what an outside delivery office collected and still owes the restaurant.
- **Stock:** ingredients, recipes, automatic deduction on each sale, waste, suppliers and purchases on credit.
- **Money:** cash shifts, expenses, salaries and advances, profit reports and Excel export.
- **Control:** roles and permissions, an audit log, backup and restore.

| Dashboard | Delivery office |
| --- | --- |
| ![Dashboard](images/dashboard.png) | ![Delivery office](images/delivery-office.png) |

Arabic, right to left, in the dark theme:

![Point of sale in Arabic](images/point-of-sale-arabic.png)

## How it is built

```mermaid
flowchart TD
    A[QML screens] --> B[View models<br/>one per page]
    B --> C[Application services]
    C --> D[Business rules]
    C --> E[SQLAlchemy and SQLite]
    C --> F[Background thread:<br/>printing, backup, Excel]
```

- **The screens hold no rules.** QML only draws. Permissions, prices and stock are checked in Python, and each change is saved in one transaction.
- **An order is saved before it is printed.** If a printer fails, nothing is lost and the ticket can be printed again.
- **Slow work runs in the background,** so the window does not freeze.
- **Activation uses Ed25519 signatures.** The program holds only the public key.
- Automated tests cover selling, stock, recipes, permissions and both languages.

## About this repository

This page describes the project. All names and figures in the pictures are sample data. The source code is private because it is a commercial product.

Developed by [Mohamed Abdel-Moneim](https://github.com/mabdelmoneim) at [SKLSTECH](https://sklstech.org).
