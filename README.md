
# Mobile Money Financial Hardship Prediction

> Can we spot early signs of financial hardship from mobile money transactions — before a customer defaults?

Machine Learning model that predicts which customers are likely to experience financial stress in the next 30 days, using 6 months of mobile money transaction history.

**Use Case:** Early Warning System for Banks, Fintechs & Mobile Money Operators in Africa.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Evaluation](#evaluation)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Business Impact](#business-impact)

---

## Overview
Mobile money is central to everyday financial life across Africa. Millions of households and small businesses use it to receive income, send money, pay bills, access services, and manage day-to-day expenses.

But when financial pressure begins to build, customers often show early warning signs in their transaction behaviour — before any formal default occurs.

Detecting these signals early can help financial institutions provide timely support, offer restructuring, and reduce the risk of deeper financial hardship.

This project builds an end-to-end ML pipeline to predict financial stress 30 days ahead.

## Problem Statement
**Task:** Binary Classification  
**Target:** `financial_stress_next_30d` (1 = Will experience financial stress, 0 = Will not)  
**Input Window:** 6 months of mobile money transaction history  
**Prediction Window:** Next 30 days

Can we predict financial hardship early enough to intervene?

## Dataset

### Transaction History (6 Months)
Each row = one customer, with aggregated features from 6 months of transactions.

**1. Transaction Volume & Frequency**
- Total number of transactions
- Avg transactions per week / month
- Days since last transaction
- Trend: transaction count Month 1 vs Month 6

**2. Money Flow Features**
- Total inflow (money received)
- Total outflow (money sent / spent)
- Net flow = Inflow - Outflow
- Inflow / Outflow ratio
- Avg transaction amount, Max transaction amount

**3. Behavioural / Stress Signals**
- Drop in inflow (salary / income drop)
- Increase in small withdrawals (cash-out frequency)
- Increase in borrowing / airtime credit / loans
- Failed transactions / declined transactions
- Late bill payments
- Balance volatility

**4. Customer Profile**
- Account age / tenure
- Agent location (urban / rural)
- Account type

