# LM7-L1 · Sampling, Parameters & Sampling Error

ประชากร ตัวอย่าง พารามิเตอร์ สถิติ และ sampling error

โมดูล: LM7 Estimation and Inference

## เป้าหมายการเรียนรู้

เปรียบเทียบ probability กับ non-probability sampling และผลต่อ sampling error ในโจทย์การลงทุน

## สรุปเนื้อหา

- Population = สมาชิกทั้งหมดของกลุ่มที่สนใจ · Sample = ส่วนหนึ่งของประชากรที่เราสังเกต ตัวอย่างช่วยประหยัดเวลาและต้นทุน
- parameter = ค่าที่อธิบายประชากร (เช่น μ, σ) ซึ่งมักไม่ทราบ · statistic = ค่าที่คำนวณจากตัวอย่าง (เช่น x̄, s) ใช้ประมาณ parameter
- sampling error = สถิติตัวอย่าง − parameter ที่แท้จริง เกิดเพราะเรามีเพียงส่วนหนึ่งของประชากร (สุ่มได้ต่างกันก็ได้ค่าต่างกัน)
- แต่ละตัวอย่างให้ x̄ ไม่เท่ากัน จึงมีการแจกแจงของ x̄ เรียกว่า sampling distribution of the statistic ใช้ประเมินว่า x̄ จะใกล้ μ แค่ไหน
- ตัวอย่างจึงเป็นตัวแทนของประชากรได้ดี (simple random, stratified random, cluster, systematic) และประเมิน sampling error ได้
- ไม่ได้ใช้ความน่าจะเป็นเป็นเกณฑ์ (convenience, judgmental) ข้อดีคือเร็วและถูก ข้อเสียคือเสี่ยงได้ตัวอย่างที่ไม่เป็นตัวแทน
- ถ้าเทียบกันภายใต้เงื่อนไขอื่นเท่ากัน probability sampling ให้ความแม่นยำและความน่าเชื่อถือมากกว่า non-probability sampling
- สำรวจลูกค้าทุกรายแพงและช้า จึงเลือกตัวอย่าง · ถ้าตัวอย่างเป็นตัวแทนของประชากร ก็ประเมิน sampling error ของค่าเฉลี่ยได้ด้วยการใช้ sampling distribution

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Sampling error | Sampling error = x̄ − μ | Sampling error equals the sample mean minus the population mean. |
| Sample mean | x̄ = (1/n) Σ xᵢ | X bar equals one over n, times the sum of the observations. |
| Sample variance | s² = Σ (xᵢ − x̄)² / (n − 1) | S squared equals the sum of squared deviations from the sample mean, divided by n minus one. |

## กับดักข้อสอบ

- กับดักข้อสอบ: จำสลับ — parameter = ประชากร, statistic = ตัวอย่าง
- กับดักข้อสอบ: sampling error ไม่ใช่ “ความผิดพลาดของผู้วิเคราะห์” แต่เกิดจากการใช้ข้อมูลเพียงบางส่วน
- กับดักข้อสอบ: การใช้วิจารณญาณไม่ได้ทำให้ตัวอย่างเป็นตัวแทนโดยอัตโนมัติ

## คำศัพท์

| English | ไทย |
|---|---|
| population | ประชากร |
| sample | ตัวอย่าง |
| parameter | พารามิเตอร์ (ค่าของประชากร) |
| statistic | สถิติ (ค่าจากตัวอย่าง) |
| sampling error | ความคลาดเคลื่อนจากการสุ่มตัวอย่าง |
| probability sampling | การสุ่มตัวอย่างแบบอิงความน่าจะเป็น |
| non-probability sampling | การสุ่มตัวอย่างแบบไม่อิงความน่าจะเป็น |
| representative | เป็นตัวแทนที่ดี |
