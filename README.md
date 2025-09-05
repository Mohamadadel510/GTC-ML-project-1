
# 📊 Hotel Booking Cancellations — Data Cleaning & Preprocessing

## 📌 Project Overview

This project prepares the **Hotel Booking Dataset** for a machine learning model that predicts **booking cancellations**.
The revenue team wants to reduce the impact of **last-minute cancellations** on profitability, so the quality of data preprocessing is critical.

## ⚙️ Workflow

The preprocessing pipeline was divided into several phases:

### **1. Data Inspection**

* Loaded the raw dataset (`hotel_bookings.csv`).
* Checked for missing values.
* Identified columns with high sparsity (`company`, `agent`, `country`).

### **2. Missing Value Handling**

* Dropped the `company` column (too sparse).
* Filled:

  * `agent` → 0 (no agent).
  * `children` → 0.
  * `country` → most frequent value (`PRT`).
  * Other categorical columns → filled with mode.

### **3. Outlier Detection & Treatment**

* **Lead Time** and **ADR (Average Daily Rate)** showed extreme outliers.
* Applied **capping**:

  * `lead_time` capped at 365 days.
  * `adr` capped at 99th percentile.
* Dropped rows with invalid values (e.g., `adults=0`, `babies > 10`, `children > 10`).

### **4. Feature Engineering**

Created new features:

* `total_guests = adults + children + babies`
* `total_nights = stays_in_weekend_nights + stays_in_week_nights`
* `is_family = 1 if (children + babies) > 0 else 0`

### **5. Encoding Categorical Variables**

* **Low-cardinality features** (`meal`, `market_segment`, `distribution_channel`, `hotel`) → One-Hot Encoding.
* **High-cardinality features** (`country`) → Frequency encoding.

### **6. Data Leakage Prevention**

Dropped:

* `reservation_status`
* `reservation_status_date`
  (both contain future information not available at booking time).

## 📂 File Structure

* `Project_1.ipynb` → Jupyter Notebook with cleaning & preprocessing.
* `hotel_bookings.csv` → Raw dataset (not included here).
* `README.md` → This file.
