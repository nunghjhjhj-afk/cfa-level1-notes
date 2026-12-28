# LM8-L3 · Tests of a Single Mean and a Single Variance: Sendar Equity Fund

การทดสอบค่าเฉลี่ยเดี่ยว (t) และความแปรปรวนเดี่ยว (χ²) ด้วยกองทุน Sendar

โมดูล: LM8 Hypothesis Testing

## เป้าหมายการเรียนรู้

สร้างและตีความการทดสอบค่าเฉลี่ยเดี่ยวและความแปรปรวนเดี่ยว

## สรุปเนื้อหา

- เมื่อไม่รู้ σ ของประชากร (เกือบทุกกรณี) ตัวอย่างเฉลี่ยแจกแจงแบบ t · ถ้ารู้ σ จะแจกแจงปกติ (z) หนังสือเน้น t-statistic
- H₀: μ = 1.1% versus Hₐ: μ ≠ 1.1% · t, df = 24 − 1 = 23 · α = 5% สองหาง
- ค่าวิกฤติหาได้จาก T.INV(0.025, 23) และ T.INV(0.975, 23) (หรือ t.ppf ใน Python)
- fail to reject H₀ — หลักฐานไม่พอว่าค่าเฉลี่ยรายเดือนต่างจาก 1.10%
- 1.5 ± 2.069(3.6/√24) = 1.5 ± 1.5204 = (−0.0204, 3.0204) → 1.1% อยู่ในช่วง จึง fail to reject
- ใช้ χ² = (n − 1)s²/σ₀² ของประชากรเดียวที่ปกติ · σ₀² = 16 (เพราะ 4% = 0.04 → 0.0016 หรือ 16 ในหน่วย %²) df = 23
- ค่าวิกฤติทางซ้าย 5% df = 23 คือ 13.09051 (CHISQ.INV(0.05, 23))
- 18.63 > 13.09 → ไม่ตกใน rejection region ทางซ้าย → fail to reject (p ≈ 0.278) — ข้อควรระวัง: ในหนังสือฉบับที่ถ่ายมา บรรทัดสรุปเขียนว่า reject และกฎ “reject ถ้า χ² มากกว่า 13.09” ซึ่งขัดกับตรรกะของการทดสอบหางซ้าย ในข้อสอบให้ใช้กฎหางซ้ายที่ถูกต้อง
- χ² = 9 × 15²/400 = 5.0625 · หนังสือเขียน reject แต่ตามกฎหางซ้าย 5.06 > 3.325 ต้องเป็น fail to reject (p = 0.171) — เป็นจุดผิดพลาดของหนังสืออีกแห่ง

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| t-test of a single mean | t = (x̄ − μ₀)/(s/√n),  df = n − 1 | T equals x bar minus mu zero, over s divided by the square root of n. |
| 95% confidence interval for the mean | x̄ ± t(α/2) × s/√n | The interval equals x bar plus or minus the critical t times the standard error. |
| Chi-square test of a single variance | χ² = (n − 1)s²/σ₀²,  df = n − 1 | Chi-square equals n minus one times s squared, over sigma zero squared. |

## กับดักข้อสอบ

- กับดักข้อสอบ: left-tail χ² → reject เฉพาะเมื่อสถิติ “ต่ำกว่า” ค่าวิกฤติ (หนังสือหน้า 224 และ 232 เขียนผลกลับด้าน)
- กับดักข้อสอบ: เทียบหน่วยให้ตรงกัน (σ₀² = 16 ในหน่วย %² เมื่อ s² = 12.96)
- กับดักข้อสอบ: อ่านค่าวิกฤติจาก df และจำนวนหางให้ถูก (T.INV(0.025,23) = −2.069)

## คำศัพท์

| English | ไทย |
|---|---|
| mutual fund | กองทุนรวม |
| mean monthly return | ผลตอบแทนเฉลี่ยรายเดือน |
| sample standard deviation | ส่วนเบี่ยงเบนมาตรฐานตัวอย่าง |
| population variance | ความแปรปรวนของประชากร |
| trigger level | ระดับที่กำหนด |
| left tail | หางซ้าย |
| confidence interval | ช่วงความเชื่อมั่น |
| within the bounds | อยู่ภายในขอบเขต |
