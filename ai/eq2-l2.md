# EQ2-L2 · Index Construction Decisions and Price Weighting

การเลือก target market จำนวนหลักทรัพย์ กฎการคัดเลือก และวิธีถ่วงน้ำหนักแบบ price weighting (Exhibit 1–2: การแตกพาร์ divisor)

โมดูล: EQ2 Security Market Indexes

## เป้าหมายการเรียนรู้

อธิบายทางเลือกในการสร้างดัชนี เปรียบเทียบวิธีถ่วงน้ำหนัก และคำนวณมูลค่า/ผลตอบแทนดัชนี

## สรุปเนื้อหา

- ขั้นแรก: target market (ข้อ 5 และ 11)
- ตัวอย่างชื่อดัชนีบอกจำนวนหุ้น
- เกณฑ์เชิงปริมาณ vs คณะกรรมการ
- 4 วิธีหลัก
- สูตร (12) wᵢ = Pᵢ ÷ ΣPⱼ
- 20.30 = 101.50 ÷ 5
- 21.00 ÷ 20.30 − 1 = 3.45%
- divisor ไม่มีผลต่อ % ผลตอบแทน
- การแตกพาร์
- ตัวอย่าง 2-for-1
- ข้อดี/ข้อเสีย
- ข้อ 15

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Price weight | wᵢ = Pᵢ ÷ Σ Pⱼ | Each weight is its price divided by the sum of all prices. |
| Price-weighted index value | Value = Σ Pᵢ ÷ Divisor  (Exhibit 1: 101.50 ÷ 5 = 20.30) | The index value is the sum of prices divided by the divisor. |
| Divisor after a split | New divisor = new sum of prices ÷ index value before split  (77.50 ÷ 21.00 = 3.69) | The new divisor is the new sum of prices divided by the old index value. |
| Price return (price-weighted) | (Σ P_end ÷ Σ P_begin) − 1  (Exhibit 1: 105 ÷ 101.5 − 1 = 3.45%) | The price return is the percentage change in the sum of prices. |

## กับดักข้อสอบ

- กับดักข้อสอบ: price weighting เท่านั้นที่ต้องปรับ divisor ตามการแตกพาร์ ส่วน market-cap weighting ไม่ต้อง
- กับดักข้อสอบ: ผลตอบแทน price return ของดัชนีถ่วงราคาคำนวณจากผลรวมราคา ไม่เกี่ยวกับ divisor
- กับดักข้อสอบ: target market มาก่อน weighting และกำหนด universe

## คำศัพท์

| English | ไทย |
|---|---|
| target market | ตลาดเป้าหมายของดัชนี |
| investment universe | กลุ่มหลักทรัพย์ที่เลือกได้ |
| selection committee | คณะกรรมการคัดเลือก |
| price weighting | การถ่วงน้ำหนักด้วยราคา |
| stock split | การแตกพาร์/แตกหุ้น |
| arbitrary | โดยพลการ/ไม่มีเหตุผลรองรับ |
| simplicity | ความเรียบง่าย |
| weight | น้ำหนัก (สัดส่วน) |
