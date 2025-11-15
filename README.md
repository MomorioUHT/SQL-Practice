# SQL Practice
---
## Initial Table 'smartphones' contains smartphone sales data in 2025 by month
![initial table image](initial-table.png)

## 1 ดึงยอดขายของแต่ละ brand ในแต่ละเดือน
เรียงชื่อ brand ตามตัวอักษร และเรียงเดือน
```sql
SELECT 
	brand,
    release_month,
	SUM(price_usd) AS total_revenue
FROM smartphones
GROUP BY brand, release_month
ORDER BY
	brand ASC,
    FIELD(release_month, 'January', 'February', 'March', 
    'April', 'May', 'June', 'July', 'August', 'September', 
    'October', 'November', 'December');
```
### ผลลัพท์<br/>
![result table 1](image-1.png)
---

## 2 หาราคาเฉลี่ยของแต่ละ brand
โดยเรียงราคาจากแพงสุดไปถูกสุด
```sql
SELECT
	brand,
    AVG(price_usd) as average_price
FROM smartphones
GROUP BY brand
ORDER BY
	average_price DESC;
```
### ผลลัพท์<br/>
![result table 2](image-2.png)
---

## 3 ดูข้อมูลเฉพาะมือถือที่รองรับ 5G และชาร์จไฟเกิน 60W
ให้แสดง brand, รุ่น, ราคา พร้อมจำนวน watt ที่ชาร์จ โดยเรียงทั้งคู่จากมากไปน้อย
```sql
SELECT
	brand,
    model,
    charging_watt,
    price_usd
FROM smartphones
WHERE `5g_support` = 'Yes'
  AND charging_watt > 60
ORDER BY
	charging_watt DESC,
    price_usd DESC;
```
### ผลลัพท์<br/>
![result table 3](image-3.png)
---

## 4 นับจำนวนมือถือแยกตามระบบปฏิบัติการ
Android มีกี่รุ่นและ ios มีกี่รุ่น
```sql
SELECT 
	os,
    COUNT(model) AS total_models
FROM smartphones
GROUP BY os;
```
### ผลลัพท์<br/>
![result table 4](image-4.png)
---

## 5 แต่ละแบรนด์เปิดตัวรุ่นกี่เครื่องในแต่ละเดือน
สรุปว่าแต่ละแบรนด์ ในแต่ละเดือน เปิดตัวมือถือมากี่รุ่น
```sql
SELECT
	brand,
    release_month,
    COUNT(model) as total_models
FROM smartphones
GROUP BY brand, release_month
ORDER BY
	brand ASC,
    FIELD(release_month, 'Januray', 'February', 'March', 
    'April', 'May', 'June', 'July', 'August', 
    'September', 'October', 'November', 'December');
```
### ผลลัพท์<br/>
![result table 5](image-5.png)
---