# LM6-L3 · Monte Carlo Simulation

การจำลองแบบมอนติคาร์โลและการนำไปใช้ในการลงทุน

โมดูล: LM6 Simulation Methods

## เป้าหมายการเรียนรู้

อธิบาย Monte Carlo simulation และการประยุกต์ใช้ในการลงทุน

## สรุปเนื้อหา

- สร้างตัวอย่างสุ่มจำนวนมากจากการแจกแจงที่เรากำหนด เพื่อดูโอกาสของผลลัพธ์ต่างๆ และสะท้อนบทบาทของความเสี่ยง (key risk factors) ในระบบ
- ใช้จำลองกำไรขาดทุนของพอร์ตตามขอบเขตเวลา, กำหนดราคา securities ซับซ้อนที่ไม่มีสูตรวิเคราะห์ (เช่น contingent claims, MBS ที่มี embedded options) และทดสอบความไวต่อสมมติฐาน
- เช่น ปริมาณที่สนใจ = มูลค่า contingent claim; ตัวแปรพื้นฐาน = ราคาหุ้น; C_iT คือค่าของ claim ณ วันครบกำหนด T ใน trial ที่ i
- แบ่งเวลาเป็น K ช่วงย่อย ขนาด Δt = เวลารวม ÷ K ตัวอย่าง 1 ปี, K = 12 → Δt = 1 เดือน
- เลือกการแจกแจงและพารามิเตอร์ (mean, SD) ของ risk factor เช่น ผลตอบแทนหุ้นเป็น normal แบบ i.i.d.
- สร้าง K ค่าสุ่ม → แปลงเป็นการเปลี่ยนราคาและเส้นทางราคา → คำนวณราคาเฉลี่ย (ถ้า claim ขึ้นกับค่าเฉลี่ย) และค่า claim ที่ครบกำหนด C_iT → คิดลดเป็นมูลค่าปัจจุบัน C_i0 (นี่คือ 1 trial)
- ทำซ้ำจนครบ I trials (เช่น 1,000) แล้วหาค่าเฉลี่ยของ C_i0 = ค่าประมาณของ Monte Carlo ถ้า claim จ่ายตามผลต่างระหว่างราคาสุดท้ายกับราคาเฉลี่ย ก็ใช้ค่า payoff นั้นในแต่ละ trial
- ในแต่ละ trial หาราคาต่ำสุดตลอดเส้นทาง → payoff = ราคาที่ครบกำหนด − ราคาต่ำสุด → คิดลดแล้วเฉลี่ยทุก trial
- จุดแข็ง: ใช้กับ securities ซับซ้อนที่ไม่มีสูตรได้ และทำ “what if” ได้ · จุดอ่อน: ได้เพียงค่าประมาณทางสถิติ ไม่ใช่คำตอบแน่นอน และให้ความเข้าใจเรื่องเหตุและผลน้อยกว่าวิธีวิเคราะห์ (analytical) ที่มีสูตร

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Time increment | Δt = T / K | Delta t equals the horizon T divided by the number of subperiods K. |
| Monte Carlo estimate | Ĉ₀ = (1/I) Σ C_i0 | The estimate equals the average of the present values across the I trials. |
| Standard error of the estimate | SE ≈ s / √I | The standard error is about the sample standard deviation divided by the square root of the number of trials. |

## กับดักข้อสอบ

- กับดักข้อสอบ: Monte Carlo ใช้ “การแจกแจงที่ผู้วิเคราะห์กำหนด” ส่วน bootstrap ใช้ “ข้อมูลที่สังเกตได้”
- กับดักข้อสอบ: ต้องคิดลดค่า payoff ที่ครบกำหนดเป็นมูลค่าปัจจุบันก่อนเฉลี่ย
- กับดักข้อสอบ: ค่าประมาณ Monte Carlo ไม่ใช่คำตอบแน่นอน (ตอบ “precise valuation” ผิด)

## คำศัพท์

| English | ไทย |
|---|---|
| Monte Carlo simulation | การจำลองมอนติคาร์โล |
| simulation trial | การทดลองจำลองหนึ่งรอบ |
| contingent claim | สิทธิเรียกร้องที่ขึ้นกับเหตุการณ์ (เช่น ออปชัน) |
| key risk factor | ปัจจัยเสี่ยงหลัก |
| time grid | ตารางแบ่งเวลา |
| lookback | ออปชันที่ดูราคาย้อนหลัง |
| analytical method | วิธีเชิงวิเคราะห์ (มีสูตร) |
| sensitivity | ความไว |
