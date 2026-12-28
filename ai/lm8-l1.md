# LM8-L1 · Introduction and the Six Steps of Hypothesis Testing

บทนำ: การทดสอบสมมติฐานคืออะไร 6 ขั้นตอน การตั้ง H₀/Hₐ และเลือกสถิติทดสอบ

โมดูล: LM8 Hypothesis Testing

## เป้าหมายการเรียนรู้

อธิบายการทดสอบสมมติฐานและองค์ประกอบ ได้แก่ นัยสำคัญทางสถิติ Type I/Type II และ power

## สรุปเนื้อหา

- เรื่องนี้เป็นส่วนหนึ่งของ statistical inference (ใช้ตัวอย่างตัดสินประชากร) ที่ยังมีส่วนของ estimation (point/interval estimate) ด้วย แต่ hypothesis testing เน้นว่า sample statistic บอกอะไรเกี่ยวกับ parameter ของประชากร ผลสรุปไม่เคยแน่นอน 100%
- กระบวนการเริ่มจากตั้งทฤษฎี แล้วดูว่าทฤษฎีทำนายข้อมูลใหม่ได้ดีหรือไม่ เมื่อมีความไม่แน่นอน (เช่นในตลาดการเงิน) การทดสอบทางสถิติช่วยให้ตัดสินใจอย่างเป็นกลางโดยใช้ความน่าจะเป็น
- 1 State the hypotheses · 2 Identify the appropriate test statistic and its distribution · 3 Specify the level of significance · 4 State the decision rule · 5 Collect data and calculate the test statistic · 6 Make a decision (หนังสือเล่มนี้มี 6 ขั้นตอน)
- H₀ = ข้อความเกี่ยวกับ parameter ที่ถือว่าจริง จนกว่าตัวอย่างจะให้หลักฐานที่น่าเชื่อว่าเท็จ — H₀ คือสิ่งที่เราต้องการ “ปฏิเสธ” ถ้าหลักฐานพอ จึงปฏิเสธ H₀ เพื่อไปสนับสนุน Hₐ
- สมมติฐานเขียนด้วย parameter ของประชากร (μ, σ²) ไม่ใช่ค่าสถิติตัวอย่าง (x̄, s²) ซึ่งใช้เป็นเครื่องมือทดสอบ
- ทุกค่าที่เป็นไปได้ต้องอยู่ใน H₀ หรือ Hₐ อย่างใดอย่างหนึ่งเท่านั้น (ไม่ซ้อน ไม่ตกหล่น) และ H₀ ต้องมีเครื่องหมายเท่ากับเสมอ (=, ≤ หรือ ≥)
- test statistic คือค่าที่คำนวณจากตัวอย่าง ใช้ร่วมกับ decision rule เพื่อตัดสินใจ — ต้องระบุทั้งสูตรและการแจกแจง (t, χ², F …) และ degrees of freedom
- ค่าเฉลี่ยเดี่ยว: t, df = n−1 · ผลต่างค่าเฉลี่ย (อิสระ): t, df = n₁+n₂−2 · ผลต่างรายคู่: t, df = n−1 · ความแปรปรวนเดี่ยว: χ², df = n−1 · ความแปรปรวนสองกลุ่ม: F, df = (n₁−1, n₂−1) · สหสัมพันธ์: t, df = n−2 และ independence (ข้อมูลหมวดหมู่): χ², df = (r−1)(c−1) (สองข้อหลังเป็นของ LM9)

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| t-test of a single mean | t = (x̄ − μ₀) / (s/√n),  df = n − 1 | T equals x bar minus mu zero, over s divided by the square root of n. |
| t-test of the mean of differences (paired) | t = (d̄ − μ_d0) / s_d̄,  df = n − 1 | T equals the mean difference minus the hypothesized difference, over the standard error of the mean difference. |
| Chi-square test of a single variance | χ² = (n − 1)s² / σ₀²,  df = n − 1 | Chi-square equals n minus one times s squared, over sigma zero squared. |
| F-test of the difference in variances | F = s²_before / s²_after,  df = (n₁ − 1, n₂ − 1) | F equals the first sample variance over the second sample variance. |
| t-test of a correlation (preview of LM9) | t = r√(n−2) / √(1−r²),  df = n − 2 | T equals r times the square root of n minus two, over the square root of one minus r squared. |

## กับดักข้อสอบ

- กับดักข้อสอบ: หนังสือเล่มนี้นับ 6 ขั้นตอน (รวม collect data + calculate เป็นข้อ 5) ไม่ใช่ 7
- กับดักข้อสอบ: เขียนสมมติฐานด้วย parameter (μ, σ²) ไม่ใช่ x̄ หรือ s²
- กับดักข้อสอบ: “สิ่งที่นักวิเคราะห์สงสัย/หวังไว้” ให้ตั้งเป็น Hₐ

## คำศัพท์

| English | ไทย |
|---|---|
| hypothesis testing | การทดสอบสมมติฐาน |
| statistical inference | การอนุมานเชิงสถิติ |
| null hypothesis | สมมติฐานหลัก (H₀) |
| alternative hypothesis | สมมติฐานทางเลือก (Hₐ) |
| mutually exclusive | ไม่ซ้อนกัน |
| collectively exhaustive | ครอบคลุมทุกกรณี |
| test statistic | ค่าสถิติทดสอบ |
| sampling distribution | การแจกแจงของตัวสถิติ |
