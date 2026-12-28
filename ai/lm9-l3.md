# LM9-L3 · Non-Parametric Test of Correlation: The Spearman Rank Correlation

การทดสอบ nonparametric: Spearman rank correlation ขั้นตอนการจัดอันดับ ตัวอย่างอัตราแลกเปลี่ยนและ alpha กับค่าธรรมเนียม

โมดูล: LM9 Parametric and Non-Parametric Tests of Independence

## เป้าหมายการเรียนรู้

อธิบายการทดสอบ Spearman rank correlation แบบ nonparametric และตัดสินว่าปฏิเสธ H₀ หรือไม่

## สรุปเนื้อหา

- คำนวณเหมือน Pearson แต่ใช้ “อันดับ” ของสองตัวแปรภายในตัวอย่างของตัวเอง ไม่ต้องสมมติว่าแจกแจงปกติ
- ตัวอย่างในหนังสือ ถ้าอันดับ 3 และ 4 เท่ากัน ให้ทั้งคู่ได้อันดับ 3.5
- d_i คือ rank ของ X ลบ rank ของ Y แล้วยกกำลังสอง
- สูตรนี้ใช้กับตัวอย่าง n คู่ ผลลัพธ์อยู่ระหว่าง −1 ถึง +1
- 1 − 6(2,202)/[35(1,225 − 1)] = 0.6916
- ตัวอย่างนี้ df = 33 ค่าวิกฤตสองด้านที่ 5% = ±2.0345 คำนวณ t = 0.6916√33/√(1−0.6916²) = 5.5005 จึงปฏิเสธ H₀: r_S = 0
- เช่น EUR/USD กับ AUD/USD r_S = 0.6079 → t = 8.11040/0.79401 = 10.2144 ผลคือปฏิเสธ H₀ ทั้ง 10 คู่ (Exhibit 6, หน้า 251)
- Σd² = 144.5 (expense ratio 1.50 มีสองกองทุน จึงได้อันดับ 2.5 ทั้งคู่) สรุปว่าไม่มีหลักฐานว่า r_S ต่างจากศูนย์

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Spearman rank correlation (Eq. 3) | r_S = 1 − 6Σdᵢ² / [n(n² − 1)] | R S equals one minus six times the sum of squared rank differences, over n times n squared minus one. |
| t-test for r_S (same as Eq. 2) | t = r_S√(n − 2) / √(1 − r_S²),  df = n − 2 | T equals r S times the square root of n minus two, over the square root of one minus r S squared. |
| Tied ranks | rank of ties = average of the ranks they occupy (ranks 3 and 4 → 3.5) | Tied observations receive the average of the ranks that they jointly occupy. |
| Number of unique pairs | kC2 = k! / [2!(k − 2)!]  (5 currencies → 10) | Five choose two equals ten pairs. |

## กับดักข้อสอบ

- กับดักข้อสอบ: อันดับ 1 = ค่ามากที่สุด และค่าซ้ำต้องใช้ค่าเฉลี่ยของอันดับ
- กับดักข้อสอบ: ตัวอย่างขนาดเล็กต้องใช้ตารางค่าวิกฤตพิเศษ ส่วน n > 30 ใช้ t-test df = n − 2
- กับดักข้อสอบ: เมื่อมีค่าซ้ำ สูตรจาก d² เป็นค่าโดยประมาณ (โปรแกรมคำนวณเต็มรูปแบบได้ประมาณ −0.2092) แต่ในข้อสอบให้ตอบตามหนังสือ −0.20417

## คำศัพท์

| English | ไทย |
|---|---|
| Spearman rank correlation | สหสัมพันธ์อันดับของ Spearman |
| rank | อันดับ |
| tied observations | ข้อมูลที่ค่าซ้ำกัน |
| squared difference | ผลต่างยกกำลังสอง |
| departure from normality | ความไม่เป็นปกติ |
| negative skewness | ความเบ้ลบ |
| unique pair | คู่ที่ไม่ซ้ำกัน |
| bounded | มีขอบเขต |
