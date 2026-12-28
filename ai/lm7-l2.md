# LM7-L2 · Simple Random, Stratified, Cluster, Convenience & Judgmental Sampling

วิธีการสุ่มตัวอย่าง 5 แบบ และการเลือกใช้

โมดูล: LM7 Estimation and Inference

## เป้าหมายการเรียนรู้

เปรียบเทียบ simple random, stratified random, cluster, convenience และ judgmental sampling

## สรุปเนื้อหา

- ทุกสมาชิกมีโอกาสถูกเลือกเท่ากัน เช่น ใช้ตัวสร้างเลขสุ่ม ได้ตัวอย่างเป็นตัวแทน แต่ต้องมีรายชื่อประชากรครบ
- เช่น เลือกทุกบริษัทลำดับที่ 5 จากรายชื่อของ data vendor (k = 5) ง่าย แต่ถ้ารายการเรียงเป็นรูปแบบเฉพาะอาจเกิดอคติ
- แบ่งประชากรตามเกณฑ์ (เช่น ภูมิภาค ขนาด) แล้วสุ่มจากแต่ละ stratum ตามสัดส่วนของ stratum นั้นในประชากร แล้วรวมเป็นตัวอย่างเดียว ลด sampling error เมื่อเทียบกับ simple random
- จำนวน strata = 3 × 10 × 2 = 60 → ต้องมีอย่างน้อย 1 หลักทรัพย์ต่อ stratum จึงต้องมีอย่างน้อย 60 ตัวในพอร์ต · ถ้ากรองต่อด้วยสภาพคล่อง ตัวอย่างไม่เป็น random อย่างสมบูรณ์
- แต่ละ cluster ควรเป็นภาพย่อของประชากร (เช่น แยกตามรัฐหรือภูมิศาสตร์) · one-stage: ใช้ทุกสมาชิกของ cluster ที่ถูกเลือก · two-stage: สุ่มบางสมาชิกใน cluster ที่เลือก
- stratified: ทุก stratum ถูกรวม แล้วสุ่มสมาชิกในแต่ละ stratum · cluster: สุ่มเลือก “บาง cluster” แล้วใช้ทั้ง cluster (หรือสุ่มภายใน) cluster จึงถูกกว่าแต่แม่นยำน้อยกว่า
- เร็วและถูก เหมาะการศึกษานำร่อง แต่ความแม่นยำจำกัดและเสี่ยงไม่เป็นตัวแทน
- ผู้วิจัยเลือกเองตามความเชี่ยวชาญ (เช่น ผู้ตรวจสอบบัญชีเลือกรายการที่เสี่ยง) ใช้เมื่อความเชี่ยวชาญสำคัญ แต่อาจมีอคติของผู้เลือก
- mean absolute error ลดลงเร็วเมื่อเพิ่มขนาดตัวอย่าง และ stratified มี error น้อยกว่า simple random ในตัวอย่างเล็ก · หลังจุดหนึ่ง (เช่น 200 → 400) ประโยชน์ที่ได้เพิ่มน้อยมาก

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Number of strata | Strata = Π (categories per criterion) | The number of strata equals the product of the number of categories in each classification. |
| Proportional allocation | nₕ = n × (Nₕ / N) | The sample size in stratum h equals n times the stratum's share of the population. |
| Systematic interval | k = N / n | The interval k equals the population size divided by the sample size. |

## กับดักข้อสอบ

- กับดักข้อสอบ: stratified รวม “ทุก stratum” ส่วน cluster เลือก “บาง cluster”
- กับดักข้อสอบ: strata = ผลคูณของจำนวนหมวดในแต่ละเกณฑ์ (3 × 10 × 2 = 60 ไม่ใช่ 15)
- กับดักข้อสอบ: เลือกด้วยเกณฑ์สภาพคล่องทำให้ตัวอย่าง “ไม่ใช่ random” อย่างสมบูรณ์

## คำศัพท์

| English | ไทย |
|---|---|
| simple random sampling | การสุ่มตัวอย่างอย่างง่าย |
| systematic sampling | การสุ่มตัวอย่างอย่างเป็นระบบ (ทุก k ตัว) |
| stratified random sampling | การสุ่มแบบแบ่งชั้นภูมิ |
| stratum / strata | ชั้นภูมิ |
| cluster sampling | การสุ่มแบบกลุ่ม |
| convenience sampling | การสุ่มแบบสะดวก |
| judgmental sampling | การสุ่มแบบใช้วิจารณญาณ |
| proportional | ตามสัดส่วน |
