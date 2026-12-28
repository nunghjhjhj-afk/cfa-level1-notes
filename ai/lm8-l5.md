# LM8-L5 · Testing the Equality of Two Variances: the F-Test

การทดสอบความแปรปรวนสองกลุ่มด้วย F: Volatility and Regulation

โมดูล: LM8 Hypothesis Testing

## เป้าหมายการเรียนรู้

สร้างและตีความการทดสอบความเท่ากันของความแปรปรวนสองกลุ่ม

## สรุปเนื้อหา

- เช่นเปรียบเทียบกลุ่มหลักทรัพย์กับดัชนี/เกณฑ์ชี้วัด หรือเทียบความผันผวนต่างช่วงเวลา ใช้ F = อัตราส่วนของความแปรปรวนตัวอย่าง
- ความแปรปรวนของผลตอบแทน: ก่อน = 4.644, หลัง = 3.919 · ค่าเฉลี่ยรายสัปดาห์ 0.250% และ 0.110%
- F = 4.644/3.919 = 1.18500 · df = 417 และ 417 · ค่าวิกฤติสองหาง (2.5% แต่ละหาง) = 0.82512 และ 1.21194 · F อยู่ระหว่างสองค่า → fail to reject
- ค่าวิกฤติหางขวา 5% = F.INV(0.95, 417, 417) = 1.17502 · 1.18500 > 1.17502 → reject (มีหลักฐานว่าความแปรปรวนก่อนการเปลี่ยนกฎสูงกว่าหลังเปลี่ยน) p ≈ 0.042
- สองหางใช้ 2.5% ต่อหาง ค่าวิกฤติขวา 1.21194 สูงกว่า 1.17502 ของหางเดียว จึงปฏิเสธได้ยากกว่า ต้องตั้งทิศของ Hₐ ก่อนดูข้อมูล
- H₀: σ²_before = σ²_after vs ≠ · F = 22.367/15.795 = 1.416 · df = (119, 119)
- 1.416 อยู่ระหว่าง 0.6969 และ 1.4349 → fail to reject · กลับสูตรเป็น 15.796/22.367 = 0.706 ได้ข้อสรุปเดียวกัน
- p = 5.896% (> 5%) → ไม่ปฏิเสธ — Excel: (1 − F.DIST(22.367/15.796, 119, 119, TRUE)) × 2 และเขียนคำนวณเดียวกันใน R/Python ได้
- F = อัตราส่วนของความแปรปรวนจึงต้องไม่เป็นลบ และเบ้ขวา (ไม่สมมาตร) ทำให้มีค่าวิกฤติซ้ายและขวาแตกต่างกัน

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| F-test of two variances | F = s₁² / s₂²,  df = (n₁ − 1, n₂ − 1) | F equals the first sample variance divided by the second sample variance. |
| Two-tailed decision rule | Reject if F < F_lower or F > F_upper (α/2 in each tail) | Reject the null if F is below the lower critical value or above the upper critical value. |
| Two-tailed p-value | p = 2 × (tail area beyond F) | The two-tailed p-value is twice the area in the tail beyond the calculated F. |

## กับดักข้อสอบ

- กับดักข้อสอบ: สองหางใช้ α/2 ต่อหาง; หางเดียวใช้ α ทั้งหมดในหางเดียว
- กับดักข้อสอบ: df ของ F เรียงตัวเศษก่อน (n₁ − 1, n₂ − 1)
- กับดักข้อสอบ: F ไม่เป็นลบและเบ้ขวา จึงมีค่าวิกฤติซ้ายและขวาไม่สมมาตร

## คำศัพท์

| English | ไทย |
|---|---|
| volatility | ความผันผวน |
| regulation change | การเปลี่ยนแปลงกฎระเบียบ |
| ratio of variances | อัตราส่วนความแปรปรวน |
| numerator degrees of freedom | องศาอิสระของตัวเศษ |
| denominator degrees of freedom | องศาอิสระของตัวส่วน |
| rejection point | จุดปฏิเสธ |
| right-side | ด้านขวา |
| disruption | การหยุดชะงัก (ของตลาด) |
