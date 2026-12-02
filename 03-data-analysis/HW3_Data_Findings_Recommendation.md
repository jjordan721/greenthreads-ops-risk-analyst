# HW#3: Empirical Shipment Audit & Split-Shipment Recommendation

## 1. Methodology & Data Hygiene
Audited all **96 purchase orders** in `GT_Ops_Inbound_Shipments.csv` across GreenThreads' 12 existing stores, strictly separating **80 `Received` POs** (completed deliveries with actual receipt dates) from **16 `In transit` POs** (excluded from delay averages to avoid skewing historical performance).

## 2. Empirical Supplier Performance (80 Completed POs)
- **Network-Wide Late Rate:** **71.25%** (`57 of 80` received POs arrived after their promised date).

| Supplier | Country | Launch SKU | Completed POs | Late POs | Late Rate | Mean Days Late | Max Delay |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Song Hong Apparel** | Vietnam | Bamboo Joggers (`GT-JOG-03`) | 12 | 12 | **100.0%** | **+12.08 d** | 19 d |
| **Mekong Textile Co.** | Vietnam | Active Shorts (`GT-SHT-02`) | 17 | 17 | **100.0%** | **+6.94 d** | 12 d |
| **Delta Organics** | India | Classic Tee (`GT-TEE-01`) | 28 | 16 | 57.1% | +0.75 d | 2 d |
| **Andes Knitworks** | Colombia | EcoFleece Hoodie (`GT-HOD-04`) | 23 | 12 | 52.2% | +0.52 d | 1 d |

![Vietnam Suppliers Miss 100% of Delivery Dates](./supplier_delay_chart_clean.png)

## 3. Operational Impact & Recommendation
- **True Lead Time:** Adding Song Hong's +12.08-day empirical delay (and SOP OPS-04's mandatory 14-day buffer) pushes Bamboo Joggers from a 65-day contractual lead time to an **80-day planning requirement**.
- **Recommended Action:** Execute an immediate **hybrid air-ocean split** on PO SH-2291—expediting **300 units via air freight** to an off-site Denver cross-dock ahead of launch while keeping 650 units on ocean freight—funded via the **$20,000 launch contingency budget** (requiring CFO Jennifer Morales sign-off) to protect **$23,400 in opening-week retail revenue** (`300 units × $78 MSRP`).
