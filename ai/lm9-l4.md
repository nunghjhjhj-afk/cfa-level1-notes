# LM9-L4 · Tests of Independence Using Contingency Table Data

ตาราง contingency และ chi-square test of independence: ค่าคาดหวัง สถิติ χ² และ standardized residual

โมดูล: LM9 Parametric and Non-Parametric Tests of Independence

## เป้าหมายการเรียนรู้

อธิบายการทดสอบความเป็นอิสระโดยใช้ข้อมูลตาราง contingency

## สรุปเนื้อหา

- ตัวอย่างหนังสือ: ETF 1,594 กองทุนจัดตามขนาด (small/medium/large) และประเภท (value/growth/blend) ซึ่งเป็นข้อมูลไม่ต่อเนื่อง จึงใช้ correlation ไม่ได้
- Exhibit 7: Value 50, 110, 343 (รวม 503) · Growth 42, 122, 202 (รวม 366) · Blend 56, 149, 520 (รวม 725) · คอลัมน์รวม 148, 381, 1,065 · ทั้งหมด 1,594
- m = จำนวนกลุ่มของตัวแปรแรก × จำนวนกลุ่มของตัวแปรที่สอง (3 × 3 = 9) O_ij คือความถี่ที่สังเกตได้ E_ij คือความถี่ที่คาดหวังเมื่อเป็นอิสระต่อกัน
- ตัวอย่าง small-cap value: 503 × 148 / 1,594 = 46.703 (Exhibit 8 Panel A เป็นตาราง E_ij ทั้ง 9 ช่อง)
- ที่ 5% ด้านเดียว ค่าวิกฤตคือ 9.4877 (Excel: CHISQ.INV(0.95,4) · R: qchisq(.95,4) · Python: chi2.ppf(.95,4))
- เพราะผลต่างถูกยกกำลังสอง χ² ไม่เป็นลบ ถ้า O = E ทุกช่อง χ² = 0 ยิ่งต่างมาก χ² ยิ่งสูง
- Panel B (Exhibit 8) แสดง (O−E)²/E ของแต่ละช่อง เช่น medium growth = 13.620 และ large growth = 7.399
- ความกว้างของกล่องสะท้อนสัดส่วนขนาด ความสูงสะท้อนสัดส่วนประเภท สีเข้มหมายถึงมีมากกว่าคาด สีอ่อนหมายถึงน้อยกว่าคาด ผลคือ medium growth = +3.69 (มากกว่าคาด) large growth = −2.72 (น้อยกว่าคาด)

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Chi-square test of independence (Eq. 4) | χ² = Σᵢ₌₁ᵐ (O_ij − E_ij)² / E_ij | Chi-square equals the sum of observed minus expected, squared, over expected. |
| Expected frequency (Eq. 5) | E_ij = (Total row i × Total column j) / Overall total | E i j equals the row total times the column total, divided by the overall total. |
| Degrees of freedom | df = (r − 1)(c − 1) | Degrees of freedom equal r minus one times c minus one. |
| Standardized (Pearson) residual (Eq. 6) | (O_ij − E_ij) / √E_ij | The standardized residual equals observed minus expected, over the square root of expected. |

## กับดักข้อสอบ

- กับดักข้อสอบ: E_ij = แถว × คอลัมน์ ÷ ทั้งหมด (ไม่ใช่ค่าที่สังเกตได้) และ df = (r − 1)(c − 1)
- กับดักข้อสอบ: χ² test of independence ปฏิเสธด้านขวาเท่านั้น ไม่มีเขตปฏิเสธด้านซ้าย
- กับดักข้อสอบ: standardized residual บอกทิศทาง (มากกว่า/น้อยกว่าที่คาด) ส่วน χ² รวมบอกว่าไม่เป็นอิสระโดยรวม

## คำศัพท์

| English | ไทย |
|---|---|
| contingency table | ตาราง contingency |
| two-way table | ตารางสองทาง |
| frequency table | ตารางความถี่ |
| observed frequency | ความถี่ที่สังเกตได้ |
| expected frequency | ความถี่ที่คาดหวัง |
| chi-square distribution | การแจกแจงไคสแควร์ |
| rejection region | เขตปฏิเสธ |
| standardized residual | ส่วนเหลือมาตรฐาน |
