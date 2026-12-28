# LM9-L5 · Worked Examples: ESG Ratings and the Dividend–Leverage Question Set

ตัวอย่างทำตามขั้น: Example 4 (ESG 500 บริษัท) และชุดโจทย์ dividend–financial leverage (250 บริษัท)

โมดูล: LM9 Parametric and Non-Parametric Tests of Independence

## เป้าหมายการเรียนรู้

อธิบายการทดสอบความเป็นอิสระและตัดสินว่าปฏิเสธสมมติฐานเรื่องความเป็นอิสระหรือไม่

## สรุปเนื้อหา

- Exhibit 11: Progressive 35, 40, 5 (รวม 80) · Average 80, 130, 50 (รวม 260) · Poor 40, 60, 60 (รวม 160) · คอลัมน์รวม 155, 230, 115 · ทั้งหมด 500
- ทำซ้ำทุกช่อง (Exhibit 12 Panel A): 24.8, 36.8, 18.4 · 80.6, 119.6, 59.8 · 49.6, 73.6, 36.8
- Panel B ของ Exhibit 12 เก็บค่า (O−E)²/E ทุกช่อง เช่น 0.278, 9.759, 0.004, 0.904, 1.606, 1.858, 2.513, 14.626
- ปฏิเสธ H₀ ถ้า χ² ที่คำนวณ > 9.487729
- รวมค่าใน Panel B ได้ 35.74415 (ตรวจด้วยโปรแกรมแล้วตรงกัน)
- ตาราง: leverage 1 → 40, 40, 40 · leverage 2 → 30, 10, 20 · leverage 3 → 10, 50, 10 (รวม 120, 60, 70 = 250; คอลัมน์ 80, 100, 70)
- expected: 38.4, 48, 33.6 · 19.2, 24, 16.8 · 22.4, 28, 19.6
- ค่า scaled squared deviation: 0.06667, 1.33333, 1.21905 · 6.07500, 8.16667, 0.60952 · 6.86429, 17.28571, 4.70204

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Expected frequency | E_ij = (Total row i × Total column j) / Overall total  → 155 × 80 / 500 = 24.80 | E i j equals the row total times the column total over the overall total. |
| Scaled squared deviation | (35 − 24.8)² / 24.8 = 4.195 | The scaled squared deviation is the squared difference divided by the expected frequency. |
| Chi-square statistic | χ² = Σ (O − E)² / E  = 35.74415 (ESG) | Chi-square equals the sum of the scaled squared deviations. |
| Decision rule (df = 4, 5%) | reject H₀ if χ² > 9.4877 (9.487729) | Reject the null hypothesis if chi-square exceeds the critical value. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ค่าที่แสดงใน Panel B (scaled squared deviation) คือ (O−E)²/E ซึ่งรวมกันแล้วเท่ากับ χ² ไม่ใช่ E
- กับดักข้อสอบ: ตรวจรวมแถวและคอลัมน์ให้ครบก่อนคำนวณ E (เช่น 250 บริษัท รวม 120 + 60 + 70)
- กับดักข้อสอบ: ปฏิเสธ H₀ แปลว่า “ไม่เป็นอิสระ/สัมพันธ์กัน” ไม่ใช่ “เป็นอิสระ”

## คำศัพท์

| English | ไทย |
|---|---|
| environmental rating | คะแนนด้านสิ่งแวดล้อม |
| governance rating | คะแนนด้านธรรมาภิบาล |
| randomly selected | สุ่มเลือก |
| scaled squared deviation | ผลต่างยกกำลังสองที่ปรับสเกลแล้ว |
| dividend payment history | ประวัติการจ่ายเงินปันผล |
| financial leverage | ระดับหนี้/ภาระทางการเงิน |
| corporate governance | ธรรมาภิบาลของบริษัท |
| groupings | กลุ่มที่จัดไว้ |
