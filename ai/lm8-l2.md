# LM8-L2 · Level of Significance, Errors, Power and the Decision Rule

ระดับนัยสำคัญ Type I/II กำลังการทดสอบ ค่าวิกฤติ และ p-value

โมดูล: LM8 Hypothesis Testing

## เป้าหมายการเรียนรู้

อธิบายนัยสำคัญ Type I/II กำลังการทดสอบ และตั้งกฎตัดสินใจด้วยค่าวิกฤติและ p-value

## สรุปเนื้อหา

- ระดับ (มาตรฐานการพิสูจน์) ขึ้นกับลักษณะของสมมติฐานและความร้ายแรงของความผิดพลาด
- ไม่ปฏิเสธ H₀ ที่จริง = ถูก · ไม่ปฏิเสธ H₀ ที่เท็จ = Type II (false negative) · ปฏิเสธ H₀ ที่จริง = Type I (false positive) · ปฏิเสธ H₀ ที่เท็จ = ถูก
- เช่น α = 5% หมายถึงมีโอกาส 5% ที่จะปฏิเสธ H₀ ที่จริง และตรงกับระดับความเชื่อมั่น 95% (1 − α)
- ถ้าลด α (เช่น จาก 5% เป็น 1%) จะปฏิเสธ H₀ ได้ยากขึ้น จึงเพิ่ม β (Type II) — เลือกยอมรับความเสี่ยงชนิดใดขึ้นกับต้นทุนของความผิดพลาด และวิธีเดียวที่ลดทั้งสองอย่างพร้อมกันคือเพิ่มขนาดตัวอย่าง n
- β = ความน่าจะเป็นของ Type II error · Exhibit 4: Fail to reject: H₀ จริง 1 − α, H₀ เท็จ β · Reject: H₀ จริง α, H₀ เท็จ 1 − β
- ค่าวิกฤติขึ้นกับระดับนัยสำคัญและการแจกแจงของสถิติ ถ้าสถิติ “สุดโต่งกว่า” ค่าวิกฤติ → ปฏิเสธ H₀ และเรียกว่า statistically significant ไม่งั้น fail to reject
- คือพื้นที่ในการแจกแจงนอกค่าสถิติที่คำนวณ · ถ้า p-value < α → reject · เทียบเท่ากับการเทียบสถิติกับค่าวิกฤติ
- two-tailed: 2.5% ในแต่ละหาง = ±2.042 · one-tailed: 5% ในหางเดียว = 1.697 (ค่าสัมบูรณ์ของ one-tailed เล็กกว่าเสมอ) และ one-tailed สะท้อนความเชื่อของนักวิจัยชัดกว่า
- (A) t = 2.05 เทียบ ±1.984 → reject · (B) t = 2.35 เทียบ +1.679 → reject · (C) p = 4.6352% < 5% → reject · (D) p = 3% > 2% → fail to reject
- t = (30 − 24)/(10/√6) = 1.4697 · df = 5 · ค่าวิกฤติ 2.015 → 1.4697 < 2.015 → fail to reject (หลักฐานไม่พอว่ากำไรเฉลี่ยเกิน USD24 ล้าน) ส่วนข้อ 2: ตั้ง α ต่ำลง → Type I ลด, Type II เพิ่ม

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Level of significance and confidence level | α = P(Type I error),  confidence level = 1 − α | Alpha is the probability of a Type I error, and the confidence level is one minus alpha. |
| Power of a test | Power = 1 − β | Power equals one minus beta, where beta is the probability of a Type II error. |
| p-value rule | Reject H₀ if p-value < α | Reject the null if the p-value is less than alpha. |

## กับดักข้อสอบ

- กับดักข้อสอบ: α = P(Type I) ส่วน power = 1 − β (P(Type II) = β)
- กับดักข้อสอบ: ค่าวิกฤติ one-tailed (1.697) เล็กกว่า two-tailed (2.042) ที่ α เดียวกัน
- กับดักข้อสอบ: ลด α → Type I ลด แต่ Type II เพิ่ม (ไม่ใช่ทั้งคู่ลด)

## คำศัพท์

| English | ไทย |
|---|---|
| Type I error | ความผิดพลาดแบบที่ 1 (false positive) |
| Type II error | ความผิดพลาดแบบที่ 2 (false negative) |
| level of significance | ระดับนัยสำคัญ |
| confidence level | ระดับความเชื่อมั่น |
| power of a test | กำลังของการทดสอบ |
| critical value | ค่าวิกฤติ |
| statistically significant | มีนัยสำคัญทางสถิติ |
| trade-off | การได้อย่างเสียอย่าง |
