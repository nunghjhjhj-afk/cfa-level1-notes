# LM1-L3 · Geometric, Harmonic & Other Means

ค่าเฉลี่ยเรขาคณิต ฮาร์โมนิก และการเลือกใช้

โมดูล: LM1 Rates and Returns

## เป้าหมายการเรียนรู้

คำนวณและตีความวิธีวัดผลตอบแทนข้ามเวลา พร้อมอธิบายว่าแต่ละวิธีเหมาะกับงานแบบไหน

## สรุปเนื้อหา

- Arithmetic mean ถือว่าเงินลงทุนต้นงวดเท่าเดิมทุกปี แต่จริงๆ ฐานเงินเปลี่ยนทุกปีเพราะกำไรถูกทบต้น Geometric mean return จึงสะท้อนการเติบโตของมูลค่าพอร์ตได้ตรงกว่า
- −50%, 35%, 27% → arithmetic = 4% แต่ geometric = ³√(0.50 × 1.35 × 1.27) − 1 = −5.00% เงิน 1.0000 กลายเป็น 0.8573 จริง ส่วนถ้าใช้ 4% ต่อปีจะได้ 1.1249 สูงเกินจริง
- Geometric ≤ arithmetic เสมอ เท่ากันก็ต่อเมื่อข้อมูลทุกตัวเท่ากัน ยิ่งกระจายมาก ส่วนต่างยิ่งกว้าง · ประมาณผลตอบแทนงวดเดียวข้างหน้าใช้ arithmetic · ประมาณหลายงวดใช้ geometric
- ใช้กับอัตราส่วนหรือราคาต่อหน่วย (P/E, ราคาซื้อเฉลี่ยในวิธี cost averaging) ลงทุนเงินเท่ากันทุกครั้ง ซื้อที่ 10 และ 15 ราคาเฉลี่ยจริง = 2,000/166.67 = 12 = harmonic mean (ต่ำกว่า arithmetic 12.5)
- Harmonic mean ถ่วงน้ำหนักค่าสูงน้อยลง จึงลดอิทธิพลของ outlier: ข้อมูล 1–6 และ 1,000 harmonic = 2.8560 ขณะที่ arithmetic = 145.8571 · P/E 45, 15, 15: arithmetic 25 แต่ harmonic 19.3
- arithmetic > geometric > harmonic · harmonic ใช้ได้กับตัวเลขบวกเท่านั้น ถ้าเป็นผลตอบแทน % ให้แปลงเป็น (1+R) ก่อน แล้ว −1 ท้ายสุด
- Trimmed mean ตัดค่าสูงสุดต่ำสุดตามสัดส่วนออกแล้วเฉลี่ยที่เหลือ · Winsorized mean แทนค่าสุดโต่งด้วยค่าใกล้เคียงที่สุดทั้งสองด้าน (จำนวนข้อมูลไม่ลด)
- เลือกตามคำถาม 4 ข้อ (Exhibit 8): มี outlier ที่ต้องการรวมไหม · การแจกแจงสมมาตรไหม · มีการทบต้นไหม · มี outlier สุดโต่งไหม ทบต้น → geometric · รวมทุกค่า/สมมาตร → arithmetic · อัตราส่วน → harmonic · outlier สุดโต่ง → trimmed/winsorized

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Geometric mean return (3) | R_G = [ Π (1 + R_t) ]^(1/T) − 1 | R sub G equals the T-th root of the product of one plus R sub t, minus one. |
| Harmonic mean (4) | X̄_H = n / Σ (1/Xᵢ) | X-bar sub H equals n, divided by the sum of one over X sub i. |
| Order of means | A ≥ G ≥ H | The arithmetic mean is greater than or equal to the geometric mean, which is greater than or equal to the harmonic mean. |

## กับดักข้อสอบ

- ข้อผิดพลาดในหนังสือ: การอ้างเลขสมการคลาดเคลื่อน 1 เลข: Example 4 (หน้า 12) เขียน “Equation 4” แต่ geometric คือสมการ (3) และ Example 6 (หน้า 15) เขียน “Equation 5” แต่ harmonic คือสมการ (4) ข้อมูลส่วนนี้อ่านจาก OCR ควรเทียบกับหนังสือจริง
- Geometric เท่ากับ arithmetic ก็ต่อเมื่อค่าทุกค่าเท่ากัน ข้อสอบมักให้ข้อความว่า geometric มากกว่าเมื่อความแปรปรวนไม่เป็นศูนย์ (ผิด)
- Harmonic mean ราคาซื้อที่ลงทุนเงินเท่ากันทุกงวด ไม่ใช่ arithmetic: EUR 62, 76, 84, 90 → harmonic 76.48 ไม่ใช่ 78.00

## คำศัพท์

| English | ไทย |
|---|---|
| geometric mean | ค่าเฉลี่ยเรขาคณิต |
| harmonic mean | ค่าเฉลี่ยฮาร์โมนิก |
| cost averaging | การลงทุนจำนวนเท่ากันเป็นงวด |
| reciprocal | ส่วนกลับ |
| variability | ความผันผวน / การกระจายตัว |
| biased upward | เอนเอียงขึ้น (สูงเกินจริง) |
| trimmed mean | ค่าเฉลี่ยตัดปลาย |
| winsorized mean | ค่าเฉลี่ยแบบ winsorize |
