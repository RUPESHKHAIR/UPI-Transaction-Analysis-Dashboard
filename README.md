# UPI Transaction Analysis Dashboard

## Project Overview

This project is an interactive **UPI Transaction Analysis Dashboard** developed using **Power BI** and transaction data to analyze digital payment behavior across different cities, age groups, banks, payment methods, and transaction purposes.

The dashboard provides a comprehensive view of transaction trends, customer demographics, account balances, and payment activities. It helps identify usage patterns, monitor transaction volumes, and gain insights into customer behavior through dynamic and interactive visualizations.

---

## Aim of the Project

The primary aim of this project is to analyze UPI transaction data and transform it into meaningful insights using Power BI.

The dashboard helps organizations and analysts:

* Monitor transaction activity and account balances.
* Analyze customer behavior across different age groups.
* Understand payment method preferences.
* Track city-wise transaction trends.
* Compare bank-wise transaction performance.
* Identify spending patterns based on transaction purpose.
* Support data-driven financial decision-making.

The ultimate goal is to provide a clear understanding of digital payment trends and customer transaction behavior.

---

## Project Objectives

* Analyze UPI transaction patterns.
* Monitor monthly transaction amounts and balances.
* Study customer demographics using age groups and gender.
* Compare transaction behavior across cities.
* Analyze payment methods and transaction types.
* Evaluate bank-wise transaction activities.
* Identify major transaction purposes.
* Build an interactive dashboard for transaction monitoring.

---

## Tools & Technologies Used

* Power BI Desktop
* Microsoft Excel Dataset
* DAX (Data Analysis Expressions)
* Power Query
* Data Modeling
* Bookmarks
* Sync Slicers
* Selection Pane
* Data Visualization Techniques

---

## Dataset Information

The dataset contains information related to:

* Customer Account Number
* Customer Age
* Age Group
* Gender
* City
* Transaction ID
* Transaction Date
* Transaction Time
* Transaction Type
* Transaction Amount
* Remaining Balance
* Payment Method
* Device Type
* Merchant Name
* Merchant Account
* Bank Name Sent
* Bank Name Received
* Currency
* Purpose

These attributes help analyze customer transaction behavior and digital payment trends.

---

## Data Preparation Steps

### 1] Data Loading

Imported the transaction dataset into Power BI Desktop and verified:

* Data types
* Column formats
* Data quality

---

### 2] Data Cleaning

Performed using Power Query:

* Removed duplicate records
* Checked missing values
* Corrected data types
* Standardized categorical values
* Validated transaction fields

---

##@ 3] Age Group Creation

Created age segments for customer analysis.

Example DAX:

```DAX
Age Group =
SWITCH(
TRUE(),
Sheet1[CustomerAge] <= 32,"Young",
Sheet1[CustomerAge] <= 45,"Middle",
"Pre-retirement"
)
```

---

### 4] Data Transformation

Prepared the data for reporting by:

* Creating calculated measures
* Building age-based categories
* Creating date hierarchies
* Organizing transaction dimensions
* Enabling time-based analysis

---

## Dashboard Features

### 1] Monthly Balance Analysis

Displays monthly remaining balances throughout the year.

Purpose:

* Monitor account balances over time.
* Identify balance fluctuations.
* Track financial activity trends.

---

### 2] Transaction Amount Analysis

Analyzes transaction amounts across different months.

Purpose:

* Understand transaction volume trends.
* Compare monthly payment activity.
* Identify peak transaction periods.

---

### 3] Customer Distribution by Age Group

Visualizes customer accounts across:

* Young
* Middle
* Pre-retirement

Purpose:

Understand customer demographics and user segmentation.

---

### 4] Payment Method Analysis

Analyzes transaction amounts across:

* UPI ID
* QR Code
* Phone Number

Purpose:

Identify the most preferred payment methods.

---

### 5] City-wise Customer Analysis

Compares customer counts across cities such as:

* Mumbai
* Delhi
* Bangalore
* Hyderabad

Purpose:

Understand regional transaction distribution.

---

### 6] Transaction Purpose Analysis

Analyzes spending categories including:

* Bill Payment
* Food
* Shopping
* Travel
* Others

Purpose:

Understand customer spending behavior and transaction intent.

---

### 7] Bank-wise Transaction Analysis

Compares transactions between:

* Bank Name Sent
* Bank Name Received

Purpose:

Monitor transaction flow between banks.

---

### 8] Interactive Filtering System

The dashboard includes:

* City Filters
* Gender Filters
* Age Group Filters
* Bank Filters
* Device Type Filters
* Transaction Type Filters
* Merchant Filters

Purpose:

Allow users to perform customized analysis based on business requirements.

---

## Advanced Power BI Features Implemented

### Sync Slicers

Implemented Sync Slicers to maintain consistent filtering across multiple report pages, improving user experience and navigation.

---

### Bookmarks

Used Bookmarks to switch between different visual views such as:

* Line Chart Amount
* Column Chart Amount
* Line Chart Balance
* Column Chart Balance

This creates a more interactive and dynamic dashboard experience.

---

### Selection Pane

Used Selection Pane to manage visual visibility and support bookmark-based navigation efficiently.

---

## Key Insights

### Stable Monthly Balances

Monthly account balances remain relatively stable throughout the year with minor fluctuations.

---

### Digital Payments Dominated by UPI Channels

UPI IDs, QR Codes, and Phone Numbers contribute significantly to transaction volumes.

---

### Customer Distribution

Young and middle-aged customers represent a major share of digital payment activity.

---

### Regional Transaction Activity

Major metropolitan cities account for a significant portion of transactions.

---

### Spending Behavior

Bill payments, shopping, and travel are among the most common transaction purposes.

---

### Bank Transaction Flow

Transactions are distributed across multiple banking channels, helping identify major transaction networks.

---

## Power BI Visuals Used

* KPI Cards
* Column Charts
* Line Charts
* Matrix Tables
* Slicers
* Interactive Buttons
* Bookmarks
* Cards
* Cross Filters

---

## Dashboard Design Features

* Interactive Filters
* Dynamic Visualizations
* Responsive Layout
* Multi-page Dashboard
* Bookmark Navigation
* Sync Slicers Across Pages
* Selection Pane Management
* Cross Filtering
* User-Friendly Design

---

## Business Benefits

This dashboard helps:

* Financial institutions analyze transaction behavior.
* Businesses understand customer payment trends.
* Analysts monitor digital payment activity.
* Management make data-driven decisions.
* Improve understanding of customer spending patterns.
* Track transaction performance effectively.

---

## Skills Demonstrated

* Data Cleaning
* Data Transformation
* Data Modeling
* DAX Calculations
* Power Query
* Dashboard Design
* Data Visualization
* Sync Slicers
* Bookmark Navigation
* Selection Pane Management
* Financial Analytics
* Business Intelligence

---

## Conclusion

The **UPI Transaction Analysis Dashboard** transforms raw transaction data into actionable business insights using Power BI. By analyzing customer demographics, transaction behavior, payment methods, banking activity, and spending patterns, the dashboard provides a comprehensive view of digital payment trends and supports informed decision-making through interactive reporting and advanced Power BI features.
