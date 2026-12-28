# LM9-L2 · Parametric Test of a Correlation

การทดสอบ correlation แบบ parametric (Pearson): สถิติ t, ขนาดตัวอย่าง, ตัวอย่างหนังสือ 1–2

โมดูล: LM9 Parametric and Non-Parametric Tests of Independence

## เป้าหมายการเรียนรู้

อธิบายการทดสอบ parametric ว่า ρ = 0 หรือไม่ และตัดสินว่าปฏิเสธที่ระดับนัยสำคัญที่กำหนดหรือไม่

## สรุปเนื้อหา

- H₀: ρ = 0 vs Hₐ: ρ ≠ 0 (สองด้าน) · H₀: ρ ≤ 0 vs Hₐ: ρ > 0 (ขวา) · H₀: ρ ≥ 0 vs Hₐ: ρ < 0 (ซ้าย) ใช้ sample correlation ทดสอบ ρ ของประชากร
- แต่ละข้อมูลถูกเทียบกับค่าเฉลี่ยของตัวแปรของมัน ปริมาณที่ห่างจากค่าเฉลี่ยมีผล และ covariance เป็นตัวกำหนดเครื่องหมายของ r
- เป็นการทดสอบ parametric จึงต้องสมมติว่าตัวแปรทั้งสองแจกแจงปกติ ค่า t ที่คำนวณได้เทียบกับค่าวิกฤตของ t ที่ df = n − 2
- เพราะ df เพิ่ม ค่าวิกฤต |t| ลดลง และ √(n−2) ในตัวเศษเพิ่ม ทำให้ |t| ที่คำนวณได้ใหญ่ขึ้น (power ของการทดสอบเพิ่ม)
- ค่า r เท่ากันแต่ผลสรุปต่างกันเพราะ n ต่างกัน (ตรวจด้วยโปรแกรม: 1.1815 และ 2.0465)
- กราฟ t-statistic ของ r = 0.2/0.4/0.6 เทียบกับเส้นค่าวิกฤตที่ 5% สองด้าน ยิ่ง r สูง ยิ่งผ่านเส้นเร็ว เมื่อ n ใหญ่มาก เกือบทุกครั้งจะปฏิเสธ H₀ จึงต้องใช้เครื่องมือวิเคราะห์อื่นประกอบ
- H₀: ρ ≤ 0 vs Hₐ: ρ > 0, df = 31 สรุปว่าสหสัมพันธ์ของผลตอบแทนรายปีของสองการลงทุนเป็นบวก (หน้า 247)
- Fund 1 large-cap, Fund 2 mid-cap, Fund 3 large-cap value, Fund 4 emerging market และ S&P 500 · ตัวอย่างค่า p: t = 2.664 ให้ p = 0.01172

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Sample correlation (Eq. 1) | r_XY = s_XY / (s_X · s_Y) | The sample correlation equals the sample covariance divided by the product of the two standard deviations. |
| t-test for a correlation (Eq. 2) | t = r√(n − 2) / √(1 − r²),  df = n − 2 | T equals r times the square root of n minus two, over the square root of one minus r squared. |
| Decision rule (two-sided) | reject H₀ if \|t\| > t(α/2, n−2) | Reject the null if the absolute t-statistic is greater than the critical value. |
| Number of pairs among k variables | kC2 = k! / (2!(k − 2)!) | The number of unique pairs is k choose two. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ใช้ n − 2 เสมอ และเทียบ |t| กับค่าวิกฤต ไม่ใช่เทียบ r กับค่าวิกฤต
- กับดักข้อสอบ: n ใหญ่มาก ๆ ทำให้เกือบทุกค่า r มีนัยสำคัญ นัยสำคัญทางสถิติไม่ได้แปลว่าความสัมพันธ์แรง
- กับดักข้อสอบ: ถ้ามีหลายคู่ตัวแปร (เช่น 5 ตัวแปร = 10 คู่) ต้องคำนวณ t แยกทีละคู่

## คำศัพท์

| English | ไทย |
|---|---|
| Pearson correlation | สหสัมพันธ์ของ Pearson |
| sample covariance | ความแปรปรวนร่วมตัวอย่าง |
| test statistic | ค่าสถิติทดสอบ |
| critical value | ค่าวิกฤต |
| level of significance | ระดับนัยสำคัญ |
| reject the null hypothesis | ปฏิเสธสมมติฐานหลัก |
| power of the test | อำนาจการทดสอบ |
| p-value | ค่า p |
