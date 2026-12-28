# LM4-L5 · Applying Bayes: Tests, Ratings & Events

ประยุกต์ Bayes กับโจทย์ข้อสอบ: การทดสอบ เรตติ้ง และเหตุการณ์หายาก

โมดูล: LM4 Probability Trees and Conditional Expectations

## เป้าหมายการเรียนรู้

ฝึกโจทย์ Bayes แบบสอบ พร้อมทบทวนค่าคาดหวังและต้นไม้

## สรุปเนื้อหา

- โจทย์ distressed-credit: P(non-survivor) = 0.40 ดังนั้น P(survivor) = 0.60 · P(ผ่านการทดสอบ) = 0.55 · P(ผ่าน | survivor) = 0.85
- P(survivor | pass) = [0.85 / 0.55] × 0.60 = 1.5455 × 0.60 = 0.9273 — prior 0.60 เพิ่มเป็น 0.927
- P(pass) = P(pass | survivor)P(survivor) + P(pass | non-survivor)P(non-survivor) → 0.55 = 0.85(0.60) + P(pass | non)(0.40) → P(pass | non) = (0.55 − 0.51)/0.40 = 0.10
- P(fail) = 1 − 0.55 = 0.45 · P(fail | survivor) = 1 − 0.85 = 0.15 · P(fail | non) = [0.45 − 0.15(0.60)]/0.40 = 0.90 · P(non | fail) = (0.90/0.45)(0.40) = 0.80 — เพิ่มจาก 0.40 เป็น 0.80 ดังนั้นการทดสอบมีประโยชน์
- P(A) = 0.20 (ล้มเหลว) · P(B) = 0.70 (เรตติ้งดี) · P(B | A) = 0.50 → P(A | B) = (0.50/0.70)(0.20) = 0.1429 หรือ 14.3% ต่ำกว่า prior 20%
- CEO ถูกปลด: P(A) = 0.05, P(B) = 0.50, P(B | A) = 0.30 → P(A | B) = (0.30/0.50)(0.05) = 0.03 หรือ 3% — สัญญาณไม่ได้ทำให้โอกาสเพิ่ม (ยังต่ำกว่า prior 5%)
- Scenario 1 (0.75): E = 0.90(0.45) + 0.80(0.55) = 0.845 · Scenario 2 (0.25): E = 0.50(0.85) + 0.40(0.15) = 0.485 → E(total) = 0.75(0.845) + 0.25(0.485) = 0.755 ของเงินต้น (ต่อ USD100,000 = USD75,500)
- 70 / 40 / 25 ล้านดอลลาร์ ด้วย 0.05 / 0.70 / 0.25 → E = 37.75 · variance = 96.19 · SD = 9.81 (ตัวเลือก A)

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Bayes' formula (named events) | P(A \| B) = [P(B \| A) / P(B)] × P(A) | P of A given B equals P of B given A, over P of B, times P of A. |
| Likelihood from the total probability rule | P(B \| A′) = [P(B) − P(B \| A)P(A)] / P(A′) | P of B given not A equals P of B minus P of B given A times P of A, all over P of not A. |
| Complement rule | P(Aᶜ) = 1 − P(A) | P of not A equals one minus P of A. |

## กับดักข้อสอบ

- กับดักข้อสอบ: โจทย์มักให้ P(B) มาแล้วแต่ไม่ให้ P(B | A′) — ให้หาจาก total probability rule ก่อนจึงจะใช้ Bayes ต่อได้
- กับดักข้อสอบ: posterior อาจ “ต่ำกว่า” prior ได้ (CEO ถูกปลด: 0.05 → 0.03) ถ้าข้อมูลใหม่เจอบ่อยในกลุ่มที่ไม่เกิดเหตุการณ์ อย่าเดาทิศทาง ให้คำนวณ
- กับดักข้อสอบ: คำตอบที่ตรงกับ likelihood ในโจทย์ (เช่น 0.30, 0.85) มักเป็นตัวเลือกลวง ดูว่าโจทย์ถาม P(A | B) หรือ P(B | A)

## คำศัพท์

| English | ไทย |
|---|---|
| survivor / non-survivor | บริษัทที่อยู่รอด / ไม่รอด |
| screening test | การคัดกรอง |
| bankruptcy | การล้มละลาย |
| base rate | อัตราฐาน (prior ทั่วไป) |
| rare event | เหตุการณ์ที่เกิดยาก |
| complement | เหตุการณ์ส่วนเติมเต็ม |
| to deduce | อนุมาน/หาจากข้อมูลอื่น |
| useful / informative | มีประโยชน์ / ให้ข้อมูล |
