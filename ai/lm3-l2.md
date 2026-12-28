# LM3-L2 · Quantiles, IQR & Box Plots

ควอนไทล์ ช่วงระหว่างควอร์ไทล์ และ box plot

โมดูล: LM3 Statistical Measures of Asset Returns

## เป้าหมายการเรียนรู้

ใช้ quantile เพื่ออธิบายตำแหน่งของข้อมูลและจัดอันดับผลการดำเนินงาน

## สรุปเนื้อหา

- Quantile = ค่าที่ “เท่ากับหรือต่ำกว่า” สัดส่วนที่กำหนดของข้อมูลอยู่ใต้ค่านั้น quartile แบ่ง 4 ส่วน, quintile 5 ส่วน, decile 10 ส่วน, percentile 100 ส่วน และ median แบ่งครึ่ง
- Interquartile range (IQR) = Q3 − Q1 เป็นตัวบอกความกว้างของข้อมูลกลาง 50%
- ตัวอย่าง EAA แบ่ง 20 ถัง ถังละ 5% (ประมาณ 63 วัน): percentile ที่ 10 = −0.876%, ที่ 90 = 0.991%; quintile ที่ 1/2/3 = −0.432 / −0.070 / 0.173; Q1 = −0.293, Q3 = 0.460, median = 0.044, IQR = 0.753
- Box-and-whisker: กล่องคือ Q1 ถึง Q3 (สูง = IQR) เส้นในกล่องคือ median หนวด (whiskers) ลากไปถึงค่าต่ำสุด/สูงสุด หรือถึง “fences” ที่ 1.5 × IQR ค่านอก fence ถือเป็น outlier
- EAA: upper fence = 1.5 × 0.753 + 0.460 = 1.589; lower fence = −1.5 × 0.753 + (−0.293) = −1.422; max 5.001 และ min −4.108 อยู่นอก fence ทั้งสองข้าง
- ใช้ในงานจริง: จัดอันดับกองทุนตาม percentile เทียบกลุ่มเพื่อน (เช่นดาวของ Morningstar) และแบ่งบริษัทเป็น decile ตาม market cap — decile 1 = small cap, decile 10 = large cap

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| IQR | IQR = Q₃ − Q₁ | The IQR equals Q-three minus Q-one. |
| Upper fence | Q₃ + 1.5 × IQR | Upper fence equals Q-three plus one point five times the IQR. |
| Lower fence | Q₁ − 1.5 × IQR | Lower fence equals Q-one minus one point five times the IQR. |

## กับดักข้อสอบ

- กับดักข้อสอบ: หนังสือเขียนว่า “box = lower bound ของ Q2 ถึง upper bound ของ Q3” ซึ่งหมายถึงค่า Q1 และ Q3 ตามปกติ ให้จำเป็น Q1–Q3 (Exhibit 10 หน้า 100: กล่อง 79.74–114.25 → IQR 34.51)
- กับดักข้อสอบ: Fence แบบ 1.5×IQR กับหนวดที่ถึง min/max เป็นคนละแบบ Exhibit 5 ใช้ min/max, Exhibit 6 ใช้ fence

## คำศัพท์

| English | ไทย |
|---|---|
| quantile | ควอนไทล์ (ค่าตำแหน่งทั่วไป) |
| quartile · quintile · decile · percentile | แบ่ง 4 · 5 · 10 · 100 ส่วน |
| interquartile range (IQR) | ช่วงระหว่างควอร์ไทล์ |
| box-and-whisker plot | แผนภาพกล่องและหนวด |
| fence | รั้ว (เส้นขอบตรวจ outlier) |
| rank | จัดอันดับ |
| peer group | กลุ่มเปรียบเทียบ |
| market capitalization (small / large cap) | มูลค่าตามราคาตลาด |
