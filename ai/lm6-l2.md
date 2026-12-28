# LM6-L2 · The Lognormal Distribution

การแจกแจงแบบ lognormal และเหตุที่ใช้กับราคาสินทรัพย์

โมดูล: LM6 Simulation Methods

## เป้าหมายการเรียนรู้

อธิบายความสัมพันธ์ระหว่าง normal และ lognormal และเหตุผลที่ใช้ lognormal กับราคาสินทรัพย์

## สรุปเนื้อหา

- Y lognormal ⇔ ln Y เป็น normal (“the log is normal”) หรือ Y = exp(X) เมื่อ X เป็น normal ใช้ได้ทั้งสองทิศทาง
- ค่าต่ำสุดคือ 0 (ติดลบไม่ได้) และเบ้ขวา (หางยาวด้านบน) ตรงกับราคาสินทรัพย์ที่ต่ำกว่า 0 ไม่ได้
- พารามิเตอร์ของ lognormal คือ μ และ σ² ของ ln Y (ไม่ใช่ mean และ variance ของ Y เอง) ต้องแยกให้ออกระหว่างสองชุด
- E(Y) = exp(μ + 0.5σ²) > exp(μ) เพราะการแจกแจงยืดขึ้นด้านบนได้แต่ลงต่ำกว่า 0 ไม่ได้ ศูนย์กลางจึงถูกดันไปทางขวา
- Var(Y) = exp(2μ + σ²) × [exp(σ²) − 1] ใช้เปิดสูตรดู ไม่ต้องท่องจำ
- ราคาในอีก 1 ปี = USD1 × exp(r) · exp(0.07) = 1.0725 (ค่ามัธยฐาน) · E(Y) = exp(0.07 + 0.5(0.0144)) = 1.0803 · Var(Y) = 0.01693 · SD = 0.1301
- ผลตอบแทน cc เป็น normal ได้ (บวกกันได้) ส่วนราคา = P₀ exp(r) จึง lognormal ทั้งสองแจกแจงจึงใช้คู่กัน และ lognormal ปรากฏใน Black–Scholes–Merton
- เมื่อ r ~ N(0.07, 0.12²): exp(0.07 + 0.12) = 1.209 แต่ exp(0.07 − 0.12) = 0.951 → ขึ้นได้ +0.14 และลงได้เพียง −0.05 สะท้อนความเบ้ขวา

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Mean of a lognormal variable | E(Y) = exp(μ + 0.5σ²) | The mean of Y equals e to the power mu plus one half sigma squared. |
| Variance of a lognormal variable | Var(Y) = exp(2μ + σ²) [exp(σ²) − 1] | The variance equals e to the power two mu plus sigma squared, times e to the sigma squared minus one. |
| Lognormal and normal link | Y = exp(X), X ~ Normal(μ, σ²) ⇔ ln Y = X | Y equals e to the X, where X is normal, if and only if the log of Y is normal. |

## กับดักข้อสอบ

- กับดักข้อสอบ: พารามิเตอร์ μ, σ² เป็นของ ln Y ไม่ใช่ของ Y — E(Y) ต้องบวก 0.5σ² ก่อน exp
- กับดักข้อสอบ: lognormal ใช้กับ “ราคา” ส่วน normal ใช้ประมาณ “ผลตอบแทน”
- กับดักข้อสอบ: อย่าสลับ “ln Y เป็น normal” กับ “Y เป็น ln ของ normal” (ลอการิทึมของค่าติดลบไม่นิยาม)

## คำศัพท์

| English | ไทย |
|---|---|
| lognormal distribution | การแจกแจงลอกนอร์มัล |
| bounded below | มีขอบล่าง |
| right skew | เบ้ขวา |
| long right tail | หางขวายาว |
| probability density function | ฟังก์ชันความหนาแน่นความน่าจะเป็น (pdf) |
| associated normal | ปกติที่เชื่อมโยงกัน |
| option pricing model | แบบจำลองกำหนดราคาออปชัน |
| fitted | ที่ปรับให้เข้ากับข้อมูล |
