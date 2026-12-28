# LM9-L6 · Practice Problems and Choosing the Right Test

โจทย์ท้ายบท (Practice Problems 1–2) และสรุปการเลือกสถิติทดสอบ

โมดูล: LM9 Parametric and Non-Parametric Tests of Independence

## เป้าหมายการเรียนรู้

ตัดสินว่าสหสัมพันธ์ต่างจากศูนย์อย่างมีนัยสำคัญหรือไม่ และเลือกข้อความที่ถูกต้องเกี่ยวกับ chi-square test of independence

## สรุปเนื้อหา

- เป็นการทดสอบ H₀: ρ = 0 สองด้านที่ 5%
- df = 248 − 2 = 246 (ตรวจด้วยโปรแกรม ค่าวิกฤตที่แน่นอนประมาณ 1.9697) ผลสรุปเหมือนกัน
- B พูดว่า |t| ต่ำกว่าค่าวิกฤต ซึ่งหมายถึงไม่มีนัยสำคัญ C พูดว่า insignificant ทั้งที่ t อยู่นอกช่วง
- ตัวเลือกที่ถูกคือ A
- B ผิดเพราะ H₀ คือ “เป็นอิสระ” ไม่ใช่ “พึ่งพากัน” C ผิดเพราะ 3 ระดับ × 3 ระดับ มี df = 4 (ไม่ใช่ 6)
- ทั้งสามแบบมีหลักเดียวกัน: เทียบสถิติที่คำนวณได้กับค่าวิกฤต หรือเทียบ p-value กับระดับนัยสำคัญ

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Correlation t-statistic (Solution 1) | t = −0.1452√248−2 / √(1 − 0.1452²) = −2.30177 | T equals r times the square root of n minus two over the square root of one minus r squared. |
| Critical value pair (two-sided, 5%) | ±1.96 (approx., df = 246) | The critical values are approximately plus and minus 1.96. |
| Independence test df | df = (r − 1)(c − 1) = (3 − 1)(3 − 1) = 4 | Degrees of freedom equal r minus one times c minus one. |
| Independence rejection rule | reject H₀ if χ² > critical value (one side, right) | Reject the null hypothesis if the chi-square statistic is greater than the critical value. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ตัดสินจาก |t| เทียบค่าวิกฤต ถ้า |t| ใหญ่กว่า → ปฏิเสธ → significant
- กับดักข้อสอบ: H₀ ของ chi-square test of independence คือเป็นอิสระ ไม่ใช่พึ่งพากัน
- กับดักข้อสอบ: สองหมวด หมวดละ 3 ระดับ → df = 4 ไม่ใช่ 6

## คำศัพท์

| English | ไทย |
|---|---|
| Consumer Price Index | ดัชนีราคาผู้บริโภค |
| statistical relationship | ความสัมพันธ์ทางสถิติ |
| significant | มีนัยสำคัญทางสถิติ |
| insignificant | ไม่มีนัยสำคัญ |
| outside the bounds | อยู่นอกช่วง |
| one-sided rejection region | เขตปฏิเสธด้านเดียว |
| levels or groups | ระดับหรือกลุ่ม |
| incorrect | ไม่ถูกต้อง |
