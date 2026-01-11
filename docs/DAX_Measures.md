# 📐 DAX Measures – Inventory & Demand Analysis

This document contains the **core business DAX measures** used in the Power BI dashboard.
These measures were created to analyze **demand, availability, shortages, profit, and loss**.

---

## 1️⃣ Date & Time Metrics

```DAX
Total Number of Days =
DISTINCTCOUNT(
    'Demand/Availability Data'[Order_Date_DD_MM_YYYY].[Date]
)
```

---

## 2️⃣ Demand & Availability Metrics

```DAX
Average Demand Per Day =
DIVIDE(
    [Total Demand],
    [Total Number of Days]
)
```

```DAX
Average Availability Per Day =
DIVIDE(
    [Total Availability],
    [Total Number of Days]
)
```

---

## 3️⃣ Supply Shortage Analysis

```DAX
Total Supply Shortage =
[Total Demand] - [Total Availability]
```

---

## 4️⃣ Profit Metrics

```DAX
Total Profit =
SUMX(
    FILTER(
        'Demand/Availability Data',
        'Demand/Availability Data'[LOSS/PROFIT] > 0
    ),
    'Demand/Availability Data'[LOSS/PROFIT] *
    'Demand/Availability Data'[unit_price]
)
```

---

## 5️⃣ Loss Metrics

```DAX
Total Loss =
SUMX(
    FILTER(
        'Demand/Availability Data',
        'Demand/Availability Data'[LOSS/PROFIT] < 0
    ),
    'Demand/Availability Data'[LOSS/PROFIT] *
    'Demand/Availability Data'[unit_price]
) * -1
```

```DAX
Average Loss Per Day =
DIVIDE(
    [Total Loss],
    [Total Number of Days]
)
```

---

## 📌 Notes
- All measures are **dynamic** and respond to  filters
- Designed for **real-world business optimization**
- Used in KPI cards 
