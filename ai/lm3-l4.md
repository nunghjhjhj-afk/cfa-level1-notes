# LM3-L4 · Downside Deviation & CV

ความเสี่ยงด้านลบ (target semideviation) และ coefficient of variation

โมดูล: LM3 Statistical Measures of Asset Returns

## เป้าหมายการเรียนรู้

เลือกใช้ semideviation เมื่อสนใจความเสี่ยงด้านลบ และใช้ CV เมื่อต้องเทียบความเสี่ยงต่อหน่วยผลตอบแทน

## สรุปเนื้อหา

- นักลงทุนมักกังวลเฉพาะ downside risk คือผลตอบแทนต่ำกว่าค่าเฉลี่ยหรือต่ำกว่าผลตอบแทนขั้นต่ำที่ยอมรับได้ ส่วน SD นับทั้งด้านบนและด้านล่าง
- Target downside deviation (target semideviation) = รากที่สองของ [ผลรวมกำลังสองของส่วนที่ต่ำกว่าเป้า / (n − 1)] โดย n คือจำนวนข้อมูลทั้งหมด ไม่ใช่เฉพาะที่ต่ำกว่าเป้า
- Example 3 (ผลตอบแทนรายเดือน 12 ค่า: 5, 3, −1, −4, 4, 2, 0, 4, 3, 0, 6, 5): เป้า 3% มี 5 ค่าต่ำกว่าเป้า ผลรวมกำลังสอง 84 → √(84/11) = 2.7634% | เป้า 2% มี 4 ค่า ผลรวม 53 → √(53/11) = 2.195% | SD ปกติ = √(96.25/11) = 2.958%
- Coefficient of variation (CV) = SD / mean เป็นความเสี่ยงต่อหน่วยของผลตอบแทน ไร้หน่วย (scale-free) จึงเทียบข้อมูลที่ mean ต่างกันมากหรือหน่วยต่างกันได้ ถ้า mean ติดลบ CV ไม่มีความหมาย
- Example 5 (ROA ของ 10 บริษัทต่ออุตสาหกรรม): ทั้งสองมี mean 4% แต่ SD = 5.60 (A) และ 12.12 (B) → CV = 1.40 และ 3.03 ความเสี่ยงต่อหน่วยผลตอบแทนของ B มากกว่า A เกิน 2 เท่า (3.03/1.40 = 2.16)

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Target semideviation (6) | s_target = √[ Σ_{Xᵢ ≤ B} (Xᵢ − B)² / (n − 1) ] | s sub target equals the square root of the sum, over all X sub i less than or equal to B, of X sub i minus B squared, divided by n minus one. |
| Coefficient of variation (7) | CV = s / X̄ | CV equals s over X-bar. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ตัวหารของ target semideviation คือ n − 1 โดย n = จำนวนข้อมูลทั้งหมด (12) ไม่ใช่จำนวนค่าที่ต่ำกว่าเป้า
- กับดักข้อสอบ: CV ใช้ได้เมื่อ mean เป็นบวก ถ้า mean ติดลบ ผลไร้ความหมาย

## คำศัพท์

| English | ไทย |
|---|---|
| downside risk | ความเสี่ยงด้านลบ |
| target downside deviation (target semideviation) | ส่วนเบี่ยงเบนด้านลบเทียบเป้า |
| minimum acceptable return | ผลตอบแทนขั้นต่ำที่ยอมรับได้ |
| coefficient of variation (CV) | สัมประสิทธิ์ความแปรผัน |
| relative dispersion | การกระจายสัมพัทธ์ |
| scale-free | ไร้หน่วย / ไม่ขึ้นกับสเกล |
| per unit of reward | ต่อหน่วยของผลตอบแทน |
| meaningless | ไร้ความหมาย |
