# LM8-L4 · Differences Between Means: Independent and Paired Samples

ผลต่างของค่าเฉลี่ย: ตัวอย่างอิสระ (pooled) และตัวอย่างจับคู่ (paired)

โมดูล: LM8 Hypothesis Testing

## เป้าหมายการเรียนรู้

สร้างและตีความการทดสอบผลต่างค่าเฉลี่ยทั้งแบบอิสระและแบบจับคู่

## สรุปเนื้อหา

- ใช้เมื่อประชากรประมาณปกติและตัวอย่างอิสระต่อกัน หนังสือเน้นกรณีสมมติความแปรปรวนเท่ากัน จึงรวม (pool) ข้อมูลสองตัวอย่างประมาณความแปรปรวนร่วม · H₀: μ₁ − μ₂ = 0 vs Hₐ: μ₁ − μ₂ ≠ 0
- s_p² = [(n₁−1)s₁² + (n₂−1)s₂²]/(n₁+n₂−2) · t = [(x̄₁−x̄₂) − (μ₁−μ₂)] / √(s_p²/n₁ + s_p²/n₂) · df = n₁ + n₂ − 2
- df = 445 + 859 − 2 = 1,302 · ค่าวิกฤติ ±1.962 (T.INV(0.025/0.975, 1302)) · s_p² = 0.1330 · t = 0.0064/0.0213 = 0.3009
- หลักฐานไม่พอว่าผลตอบแทนเฉลี่ยรายวันของสองช่วงเวลาต่างกัน (ช่วงเวลายาวไม่เท่ากันและไม่มีการจับคู่รายวัน)
- จับคู่ข้อมูลหน่วยเดียวกัน แล้วทดสอบค่าเฉลี่ยของผลต่าง d̄ · t = (d̄ − μ_d0)/s_d̄, df = n − 1 · วิธี paired มี power สูงกว่า เพราะใช้ส่วนร่วม (เช่นช่วงเวลาเดียวกัน) ตัดความผันแปรระหว่างตัวอย่างที่ไม่เกี่ยวกับสิ่งที่ทดสอบ
- s_d̄ = 0.3622/√1,304 = 0.01003 · df = 1,303 · ค่าวิกฤติ ±1.962 · t = −0.0021/0.01003 = −0.20937 → fail to reject (ค่าเฉลี่ยของผลต่างไม่ต่างจากศูนย์)
- t(A) = 0.05/(0.10/√10) = 1.58114, df 9, ±2.262 → fail to reject · t(B) = 0.02/(0.09/√15) = 0.86066, df 14, ±2.145 → fail to reject
- ผู้วิเคราะห์ครอบคลุมต่างอุตสาหกรรม จึงสมมติตัวอย่างอิสระและความแปรปรวนเท่ากัน · df = 10 + 15 − 2 = 23 · วิกฤติหางเดียว 1.714 · s_p² = 0.0088435 · t = 0.03/0.0383916 = 0.78142 < 1.714 → fail to reject
- t = 0.4893 ภายใน ±1.984 → fail to reject (H₀ ไม่ถูกปฏิเสธ) การสรุปว่า “ยืนยัน Hₐ” ผิด เพราะการไม่ปฏิเสธไม่ได้พิสูจน์ H₀ แต่ก็ไม่ได้ยืนยัน Hₐ

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Pooled variance | s_p² = [(n₁−1)s₁² + (n₂−1)s₂²] / (n₁+n₂−2) | The pooled variance equals n one minus one times s one squared, plus n two minus one times s two squared, over n one plus n two minus two. |
| t-test for the difference in means | t = (x̄₁ − x̄₂ − (μ₁ − μ₂)) / √(s_p²/n₁ + s_p²/n₂),  df = n₁ + n₂ − 2 | T equals the difference in sample means minus the hypothesized difference, over the square root of the pooled variance over n one plus the pooled variance over n two. |
| t-test for the mean of differences | t = (d̄ − μ_d0)/s_d̄,  s_d̄ = s_d/√n,  df = n − 1 | T equals the mean difference minus the hypothesized difference, over the standard deviation of differences divided by the square root of n. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ข้อมูลหน่วยเดียวกันสองครั้ง = paired (df = n − 1) ไม่ใช่ pooled (df = n₁ + n₂ − 2)
- กับดักข้อสอบ: ผล fail to reject ≠ ยืนยัน Hₐ หรือพิสูจน์ H₀
- กับดักข้อสอบ: pooled variance ถ่วงด้วย (n − 1) ไม่ใช่เฉลี่ยธรรมดา

## คำศัพท์

| English | ไทย |
|---|---|
| independent samples | ตัวอย่างอิสระ |
| dependent samples | ตัวอย่างไม่อิสระ |
| pooled estimate | ค่าประมาณรวม |
| paired comparisons test | การทดสอบแบบจับคู่ |
| mean of the differences | ค่าเฉลี่ยของผลต่าง |
| forecast error | ความคลาดเคลื่อนของการพยากรณ์ |
| zero-mean test | การทดสอบค่าเฉลี่ยเป็นศูนย์ |
| more powerful | มี power สูงกว่า |
