# MediTrack – Every Medicine, Every Expiry

MediTrack is an intelligent medicine inventory management and expiry prediction system for pharmacies, medical stores, clinics and hospitals.

Its goal is to reduce medicine wastage, prevent stock shortages, reduce financial losses and improve inventory decisions through automation, data analysis and prediction.

> **Project status:** Documentation and team role allocation are complete. The application is not built yet. This README describes the planned system, design and build steps.

---

## Table of Contents

1. [Real-Life Problem](#real-life-problem)
2. [Proposed Solution](#proposed-solution)
3. [Team Roles](#team-roles)
4. [Core Features](#core-features)
5. [Technology Stack](#technology-stack)
6. [Application Pages](#application-pages)
7. [Database Design](#database-design)
8. [Calculation Logic](#calculation-logic)
9. [User Interface Plan](#user-interface-plan)
10. [Security and Reliability](#security-and-reliability)
11. [Expected Output](#expected-output)
12. [Planned Project Structure](#planned-project-structure)
13. [Installation Instructions](#installation-instructions)
14. [Execution Instructions](#execution-instructions)
15. [Testing Instructions](#testing-instructions)
16. [Sample Data](#sample-data)
17. [Development Notes](#development-notes)

---

## Real-Life Problem

Pharmacies and medical stores manage hundreds or thousands of medicine products. Each product has different batch numbers, quantities and expiry dates.

Manual inventory management causes these problems:

1. Medicines expire without being noticed.
2. Pharmacies lose money on expired stock.
3. Essential medicines go out of stock without warning.
4. Manual expiry checking takes time and effort.
5. Pharmacies buy extra stock even when stock is already enough.
6. There is no clear way to find the batches with the highest expiry risk.
7. Small pharmacies cannot afford costly inventory systems.

## Proposed Solution

MediTrack is one central platform that does these tasks:

- Records medicines and batches in a persistent database.
- Tracks stock at batch level.
- Calculates remaining shelf life and expiry risk automatically.
- Analyses sales data to predict demand and stock shortages.
- Recommends batches using the First Expiry, First Out (FEFO) method.
- Creates alerts that need action.
- Shows financial loss from expired and at-risk stock.
- Provides an analytics dashboard and reports.

## Team Roles

| Name | Role | Main Responsibilities |
| --- | --- | --- |
| Rithga S | Frontend, Team Lead | Streamlit pages, UI design, planning and team coordination |
| Lokitha | Backend | Python logic: expiry monitoring, stock prediction, FEFO and alerts |
| Sajitha | Database | SQLite schema, queries, sample data and backup features |
| Harshavarathan | QA | Quality review, requirement checks and defect tracking |
| Naveen | Testing, PPT | Test cases, feature verification and presentation |

## Core Features

### 1. Smart Medicine Registration

- Add medicine name, category and manufacturer.
- Record batch number, manufacturing date and expiry date.
- Record purchase price and selling price.
- Enter available stock quantity.
- Support barcode or QR-code input where possible.

### 2. Medicine Inventory Management

- Show all registered medicines.
- Track available quantity for each batch.
- Update stock after sales and purchases.
- Show stock movement history.
- Find out-of-stock medicines.

### 3. Intelligent Expiry Monitoring

- Calculate remaining shelf life for each batch.
- Find expired medicines.
- Find medicines that expire in 30, 60 or 90 days.
- Generate expiry alerts automatically.
- Estimate the purchase value of stock at risk.
- Block expired stock from sale or dispensing.

### 4. Stock Shortage Prediction

- Analyse past sales.
- Calculate average daily demand.
- Estimate future stock needs.
- Find medicines that may run out.
- Calculate reorder levels with supplier lead time and safety stock.
- Generate low-stock and reorder alerts.

### 5. FEFO Stock Management

First Expiry, First Out means the batch with the earliest expiry date is used first.

- Show recommended batches for dispensing.
- Sort usable batches by expiry date, earliest first.
- Never recommend expired or quarantined stock.
- Help reduce expiry waste.

### 6. Smart Alert Centre

Create alerts for:

- Medicines that approach expiry.
- Medicines that are already expired.
- Low-stock medicines.
- Predicted stock shortages.
- Medicines that need urgent attention.

### 7. Financial Loss Analysis

- Calculate the purchase value of expired stock.
- Estimate the value of stock at risk of expiry.
- Show monthly inventory loss reports.
- Find medicines that are wasted most often.
- Give recommendations to improve purchasing.

### 8. Analytics and Reports

Show these values on an interactive dashboard:

- Total registered medicines.
- Total inventory quantity.
- Number of expired batches.
- Number of medicines near expiry.
- Number of low-stock medicines.
- Monthly medicine sales.
- Stock shortage trends.
- Expiry-related financial losses.

### 9. Expiry Exchange Network (Advanced)

This future-ready module finds surplus stock. It lets authorised pharmacies or organisations explore compliant stock transfers.

Every transfer must follow applicable pharmaceutical regulations, product integrity, storage conditions, remaining shelf life and authorised verification.

## Technology Stack

| Part | Tools |
| --- | --- |
| Frontend | Streamlit, HTML, CSS |
| Backend | Python |
| Database | SQLite |
| Data analysis | Pandas, NumPy |
| Charts | Plotly |
| Prediction | Scikit-learn (optional) |
| Scanning | Barcode or QR-code input |

## Application Pages

| No. | Page | Purpose |
| --- | --- | --- |
| 1 | Login and Authentication | Secure sign-in with role-based access |
| 2 | Main Dashboard | Key numbers and charts at a glance |
| 3 | Add Medicine | Register a medicine and its first batch |
| 4 | Medicine Inventory | View and update batch-wise stock |
| 5 | Expiry Monitoring | Expiry status, risk values and disposal |
| 6 | Stock Prediction | Demand, reorder level and shortage risk |
| 7 | Smart Alerts | View, acknowledge and resolve alerts |
| 8 | Sales and Purchase Management | Record sales with FEFO and record purchases |
| 9 | Financial Analysis | Expired value, at-risk value and waste reports |
| 10 | Reports and Analytics | Charts and downloadable reports |
| 11 | Settings | Thresholds, users and database backup |

## Database Design

### Medicines

| Column | Description |
| --- | --- |
| `medicine_id` | Primary key |
| `medicine_name` | Name of the medicine product |
| `category` | Product category |
| `manufacturer` | Manufacturer name |

### Medicine_Batches

| Column | Description |
| --- | --- |
| `batch_id` | Primary key |
| `medicine_id` | Link to `Medicines` |
| `batch_number` | Batch number; unique for each medicine |
| `manufacturing_date` | Date of manufacture |
| `expiry_date` | Expiry date |
| `purchase_price` | Purchase price per unit |
| `selling_price` | Selling price per unit |
| `available_quantity` | Units in stock; never negative |

### Sales

| Column | Description |
| --- | --- |
| `sale_id` | Primary key |
| `medicine_id` | Link to `Medicines` |
| `batch_id` | Batch used for this sale |
| `quantity_sold` | Units sold |
| `sale_date` | Date of sale |

### Purchases

| Column | Description |
| --- | --- |
| `purchase_id` | Primary key |
| `batch_id` | Link to `Medicine_Batches` |
| `medicine_id` | Link to `Medicines` |
| `quantity_purchased` | Units purchased |
| `purchase_date` | Date of purchase |
| `supplier_name` | Supplier name |

### Users

| Column | Description |
| --- | --- |
| `user_id` | Primary key |
| `username` | Unique login name |
| `password_hash` | Hashed password, never plain text |
| `role` | `admin` or `pharmacist` |

### Alerts

| Column | Description |
| --- | --- |
| `alert_id` | Primary key |
| `medicine_id` | Link to `Medicines` |
| `batch_id` | Link to `Medicine_Batches` (empty for medicine-level alerts) |
| `alert_type` | Type of alert |
| `alert_message` | Message shown to the user |
| `created_at` | Date and time the alert was created |
| `status` | `Open`, `Acknowledged` or `Resolved` |

### Planned Support Data

To support the features, the build may add these tables:

- **Settings:** stores configurable thresholds, lead time, safety stock, currency and pharmacy name.
- **Stock_Movements:** stores every stock change (purchase, sale, disposal, transfer) for history.
- **Exchange_Listings:** stores surplus stock listings and compliance checks for the Expiry Exchange Network.
- **Batch status:** a quarantine flag on `Medicine_Batches` to block unsafe stock.

## Calculation Logic

### Expiry Risk

```
Days Remaining = Expiry Date − Current Date
```

| Class | Days Remaining |
| --- | --- |
| Expired | Less than 0 |
| Critical | 0 to 30 |
| Warning | 31 to 60 |
| Approaching | 61 to 90 |
| Safe | More than 90 |

All thresholds must be configurable in Settings.

### Stock Reorder Level

```
Reorder Level = (Average Daily Sales × Supplier Lead Time) + Safety Stock
```

Create a reorder alert when usable stock is at or below the reorder level.

### Expiry Loss Estimation

```
Estimated Expiry Loss = Quantity at Risk × Purchase Price per Unit
```

This value is an estimate, not an actual realised loss.

### Stock Shortage Prediction

Use past sales to estimate future demand. The calculation considers:

- Average daily sales.
- Past sales trends.
- Seasonal demand, when enough data exists.
- Current usable stock.
- Supplier delivery time.
- Safety stock.

Show the predicted demand and explain the calculation to the user.

```
Average Daily Demand = Units Sold in Period ÷ Number of Days
Days of Cover = Usable Stock ÷ Predicted Daily Demand
Predicted Stockout Date = Today + Days of Cover
```

A medicine is at shortage risk when days of cover is less than the supplier lead time.

## User Interface Plan

- Modern, professional pharmacy dashboard.
- Clean and simple design.
- Blue, white and green colours.
- Easy sidebar navigation.
- Responsive layout.
- Clear data tables.
- Interactive charts.
- Colour-coded alerts.
- Simple forms for medicine registration.
- Easy-to-read numbers for small pharmacy owners.

## Security and Reliability

- Secure login with hashed passwords.
- Input checks on all forms.
- No duplicate batch entries for the same medicine.
- Batch-level stock accuracy.
- No negative stock quantities.
- Expired stock cannot be sold or dispensed.
- Database backup function.
- Full transaction history.
- Role-based access for administrators and pharmacists.

## Expected Output

A working MediTrack prototype with:

1. Working medicine registration.
2. Persistent medicine database.
3. Batch-wise inventory tracking.
4. Automatic expiry calculations.
5. Stock shortage predictions.
6. FEFO recommendations.
7. Interactive alert centre.
8. Financial loss analysis.
9. Interactive dashboard and reports.
10. Sample pharmacy data for demonstration.

All features must use real database data. The project must not be a static dashboard or a visual mock-up.

## Planned Project Structure

This is the planned layout. The files are not created yet.

```
MediTrack/
├── app.py                  # Main entry point and sidebar navigation
├── requirements.txt        # Python packages
├── README.md               # Project documentation
├── database/
│   ├── db.py               # Connection and helper functions
│   └── schema.sql          # Table creation script
├── modules/
│   ├── auth.py             # Login, password hashing, roles
│   ├── inventory.py        # Medicine and batch management
│   ├── expiry.py           # Expiry classification
│   ├── fefo.py             # FEFO recommendation and dispensing
│   ├── prediction.py       # Demand and shortage prediction
│   ├── alerts.py           # Alert creation and updates
│   ├── finance.py          # Loss analysis
│   ├── exchange.py         # Expiry Exchange Network
│   ├── backup.py           # Database backup
│   └── seed.py             # Sample demonstration data
├── views/                  # One file per application page
├── scripts/
│   ├── init_db.py          # Create the database
│   └── seed_data.py        # Load sample data
├── tests/                  # Automated tests
└── docs/
    └── screenshots/        # Application screenshots
```

## Installation Instructions

These steps apply when the code is ready.

1. Install Python 3.10 or newer.
2. Open a terminal in the `MediTrack` folder.
3. Create a virtual environment:

   ```bash
   python -m venv venv
   ```

4. Activate it:

   - Windows: `venv\Scripts\activate`
   - macOS or Linux: `source venv/bin/activate`

5. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

6. Create the database:

   ```bash
   python scripts/init_db.py
   ```

7. Load sample data:

   ```bash
   python scripts/seed_data.py
   ```

## Execution Instructions

1. Start the application:

   ```bash
   streamlit run app.py
   ```

2. Open the local address shown in the terminal (usually `http://localhost:8501`).
3. Log in with the demo account given in the README when the build is ready.
4. Change the demo password after first login.

## Testing Instructions

These checks are planned for the build:

| Area | What to check |
| --- | --- |
| Login | Correct login works; wrong password is rejected |
| Roles | Pharmacist cannot open admin-only settings |
| Registration | Duplicate batch for the same medicine is blocked |
| Stock | Stock never becomes negative |
| Expiry | Expired batch is classed as Expired; thresholds change with Settings |
| Sales | Expired and quarantined batches cannot be sold |
| FEFO | Earliest expiry batch is used first |
| Prediction | Reorder level and days of cover match the formula |
| Alerts | Alerts are created and resolved when the condition changes |
| Finance | Loss value equals quantity × purchase price |
| Backup | Backup file is created and can be downloaded |

Commands for automated tests will be added when the test files exist, for example:

```bash
python -m unittest discover tests
```

## Sample Data

The demo data will use clearly fictional product names (for example "Demo Tablet 01") with categories such as Tablet, Capsule, Syrup, Injection and Ointment. It will include:

- Medicines with several batches.
- Expired batches, critical batches and safe batches.
- Low-stock and out-of-stock medicines.
- Several months of sales for prediction.
- Purchases from sample suppliers.

No real medicine details or medical advice will be included. MediTrack is an inventory tool only.

## Development Notes

- Build the application in small, modular Python files.
- Use clean, reusable and commented code.
- Connect every feature to the database.
- Use only test or demo data for medicines.
- Do not give medical treatment advice.
- Take screenshots of each main page and save them in `docs/screenshots/` when the build is ready.
