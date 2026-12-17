# Online Book Store — Test Plan, Test Cases & Execution Report

**Author:** Muhammad Saad Khan  
**Program:** 10Pearls SHINE Internship — Quality Assurance (Manual + Automation)  
**Test Management Tool:** Testworthy  
**Repository:** `https://github.com/msaadkhan54/qa-online-bookstore-test-plan-and-cases`

---

## Project Overview

This repository contains the complete **Assignment No. 2** QA deliverables for an **Online Book Store** e-commerce web application. It includes a High-Level Test Plan, 16 structured test cases across 4 test suites (exported in CSV format), and execution reports generated from **Testworthy**.

The test suite validates core user journeys from email OTP onboarding and personalized dashboard retrieval to multi-criteria catalog search, shopping cart quantity management, checkout, and persistent session recovery.

---

## Repository Deliverables

| File | Format | Description |
| :--- | :---: | :--- |
| `Online_Book_Store_Test_Plan_Muhammad_Saad_Khan.docx` | Word (`.docx`) | High-Level Test Plan covering scope, objectives, test environment, testing types, entry/exit criteria, risks, assumptions, and deliverables. |
| `Online_Book_Store_Test_Cases_Export.csv` | CSV (`.csv`) | 16 structured test cases (`TC-01`–`TC-16`) with Test Suite, Scenario, Steps, Expected Result, Priority, Test Type, and Execution Status. |
| `Online_Book_Store_Testworthy_Report.json` | JSON (`.json`) | Native project/execution report exported directly from Testworthy. |
| `Online_Book_Store_Test_Execution_Report.pdf` | PDF (`.pdf`) | *(Optional / if generated)* Visual Test Execution Report PDF exported from Testworthy's **Reports** tab. |

---

## Test Scope & Suite Breakdown (16 Test Cases)

| Test Suite | Test Cases | Coverage Areas |
| :--- | :---: | :--- |
| **User Authentication and Onboarding** | `TC-01` – `TC-04` (4) | Email OTP registration, green-checkmark UI validation, missing field alerts, expired/invalid OTP handling, login, and user-specific dashboard data. |
| **Catalog Search Filtering and Book Details** | `TC-05` – `TC-09` (5) | Keyword search, multi-criteria filtering (Author, Genre, Rating, Price, Latest), zero-result states, book details/reviews/stock count, and out-of-stock handling. |
| **Shopping Cart and Checkout Flow** | `TC-10` – `TC-13` (4) | Hover highlight & Add to Cart, `+`/`-` quantity updates, stock-limit enforcement, and end-to-end home delivery checkout confirmation. |
| **Session Persistence and Non-Functional Checks** | `TC-14` – `TC-16` (3) | Persistent shopping cart across browser close/reopen, cached catalog search response time (< 1.5s via Redis), and HTTPS/password masking checks. |

---

## Test Execution Summary

* **Test Run:** `Online Book Store - Sprint 1 & 2 Execution Run`
* **Total Test Cases:** `16`
* **Passed:** `14`
* **Failed:** `1` (`TC-09`: Out-of-stock book indicator and disabled purchase state)
* **Pending / Blocked:** `1` (`TC-13`: Home delivery checkout & order confirmation)

*(Note: Testworthy natively exports project data in JSON and PDF formats. `Online_Book_Store_Test_Cases_Export.csv` mirrors the exact 16 test cases structured and executed in Testworthy.)*

---

## How to Review This Repository

1. Open **`Online_Book_Store_Test_Plan.docx`** for the full QA strategy, scope, and entry/exit criteria.
2. Open **`Online_Book_Store_Test_Cases_Export.csv`** in Excel or directly on GitHub to review every test case, step, expected result, and status.
3. Review **`Online_Book_Store_Test_Execution_Report.json`** for the Testworthy execution output.