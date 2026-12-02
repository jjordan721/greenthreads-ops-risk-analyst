# HW#1: Operations Function Workflow & Bottleneck Analysis

## 1. Functional Mandate & Launch Constraints
- **Objective:** Open GreenThreads Store #13 in Denver (2500 W 32nd Avenue, Suite 120) on a 90-day clock with a **$450,000 total budget** and **zero new corporate hires**.
- **Opening Inventory Scope:** $110,000 at wholesale cost ($287,800 at retail) across **4 core launch SKUs** (roughly six weeks of stock):
  - **Classic Tee** (`GT-TEE-01`) — Delta Organics (India), 45-day lead time, 500 MOQ ($14.25 cost / $38 MSRP)
  - **Active Shorts** (`GT-SHT-02`) — Mekong Textile Co. (Vietnam), 60-day lead time, 300 MOQ ($22.00 cost / $58 MSRP)
  - **Bamboo Joggers** (`GT-JOG-03`) — Song Hong Apparel (Vietnam), 65-day lead time, 250 MOQ ($30.00 cost / $78 MSRP)
  - **EcoFleece Hoodie** (`GT-HOD-04`) — Andes Knitworks (Colombia), 30-day lead time, 200 MOQ ($38.00 cost / $98 MSRP)
- **Catalog Boundary:** Four additional SKUs (`Performance Polo`, `Organic Tank Top`, `Slim Chino`, `Recycled Denim Jacket`) are marked `In_Denver_Launch = N` and excluded from Denver launch planning.

## 2. Core Workflow Bottleneck
- **Manual, Reactive Tracking:** GreenThreads has no dedicated data or analytics team; inbound shipment tracking is performed ad hoc on Friday afternoons using disconnected spreadsheets and PDFs.
- **High-Risk Vietnam Exposure:** Half of Denver's opening inventory buy (**$54,900 of $110,000**) originates from two Vietnam suppliers during active typhoon season, led by Bamboo Joggers (65-day stated lead time, leaving only a 25-day order window).
- **Zero-Headcount Design Constraint:** Any AI solution must be operable by existing full-time Operations staff rather than requiring a dedicated technical operator.

## 3. Scoped AI Role
- **Assistant Name:** GreenThreads Ops Inbound Risk Analyst
- **Purpose:** Absorb recurring inbound risk monitoring by automating supplier lead-time audits, cross-checking PO dates against contracts and receiving SOPs, and flagging dock or inventory bottlenecks before stockouts occur.
