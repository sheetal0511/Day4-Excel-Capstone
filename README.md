# Day4-Excel-Capstone

## 📌 Overview

This project focuses on cleaning a messy signup dataset collected at a FastFit Gym marketing event.
The goal is to prepare the data for email marketing and reporting using Microsoft Excel.

## 📂 Dataset

File: `Day4_Capstone.xlsx`

### Issues in Raw Data

* Names formatted as `Last, First`
* Inconsistent phone number formats
* Invalid age values (e.g., `999`, text entries)
* Membership type inconsistencies (`gold`, `GOLD `)
* Duplicate signups

## 🛠️ Cleaning Steps

1. Removed duplicates based on Email and Phone
2. Fixed names using Flash Fill / text functions
3. Standardized phone numbers using Find & Replace
4. Flagged invalid ages with Data Validation (Circle Invalid Data)
5. Cleaned membership types using `TRIM()` and `PROPER()`
6. Protected the worksheet to prevent accidental edits

## ✅ Outcome

The final dataset is:

* Clean and consistent
* Validated for errors
* Ready for marketing use

## 🧠 Skills Used

* Excel data cleaning
* Text functions
* Data validation
* Duplicate management





