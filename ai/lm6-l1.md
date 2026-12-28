# LM6-L1 · Continuously Compounded Returns & i.i.d. Returns

ผลตอบแทนแบบทบต้นต่อเนื่อง และสมมติฐาน i.i.d.

โมดูล: LM6 Simulation Methods

## เป้าหมายการเรียนรู้

อธิบายผลตอบแทนแบบทบต้นต่อเนื่อง และสมมติฐานผลตอบแทนอิสระและแจกแจงเหมือนกัน (i.i.d.)

## สรุปเนื้อหา

- r₀,T = ln(P_T / P₀) และ P_T = P₀ × exp(r₀,T) เป็นผลตอบแทนที่ถือว่าทบต้นตลอดเวลา ใช้ log ธรรมชาติ (ln) ไม่ใช่ log ฐาน 10
- ผลตอบแทน cc ของ T ช่วงเวลา = ผลรวมของผลตอบแทน cc รายช่วง: r₀,T = r₀,₁ + r₁,₂ + … + r_T−1,T
- สัปดาห์ 1: ln(160/112) = 35.67% · สัปดาห์ 2: ln(120/160) = −28.77% · รวม = 6.90% ซึ่งเท่ากับ ln(120/112) = 6.90% โดยตรง
- r_cc = ln(1 + HPR) และ HPR = exp(r_cc) − 1 · ตัวอย่าง: HPR 5% → r_cc = 4.88% · r_cc 8% → HPR = 8.33%
- Independent = นักลงทุนใช้ผลตอบแทนในอดีตพยากรณ์ผลตอบแทนอนาคตไม่ได้ · Identically distributed = stationarity คือ mean และ variance ไม่เปลี่ยนตามเวลา
- E(r₀,T) = μT · Var(r₀,T) = σ²T · SD = σ√T ตัวอย่าง: μ = 0.5%/สัปดาห์, σ = 2%/สัปดาห์, T = 52 → mean 26%, SD = 2√52 = 14.42%
- ผลรวมเชิงเส้นของตัวแปรปกติเป็นปกติ และแม้ผลตอบแทนรายช่วงไม่ปกติ ผลรวมก็ใกล้ปกติตาม central limit theorem
- P_T สัมพันธ์กับ exp ของตัวแปรปกติ จึงมีการแจกแจงแบบ lognormal (ดูบทที่ 2)

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Continuously compounded return | r₀,T = ln(P_T / P₀) | R zero T equals the natural log of P T over P zero. |
| Future price | P_T = P₀ exp(r₀,T) | P T equals P zero times e to the power r zero T. |
| Mean and SD over T periods (i.i.d.) | E(r₀,T) = μT,  σ(r₀,T) = σ√T | The mean is mu times T and the standard deviation is sigma times the square root of T. |

## กับดักข้อสอบ

- กับดักข้อสอบ: SD ขยายตาม √T ไม่ใช่ T (variance ขยายตาม T)
- กับดักข้อสอบ: ใช้ ln ธรรมชาติ ไม่ใช่ log₁₀ และอย่าสับสน r_cc กับ HPR (HPR 20% ≠ r_cc 20%)
- กับดักข้อสอบ: i.i.d. ไม่ได้แปลว่าปกติ — ความปกติเป็นอีกสมมติฐาน (แต่ CLT ช่วยประมาณ)

## คำศัพท์

| English | ไทย |
|---|---|
| continuously compounded return | ผลตอบแทนทบต้นต่อเนื่อง |
| natural logarithm | ลอการิทึมธรรมชาติ |
| exponential | เอกซ์โปเนนเชียล (e^x) |
| i.i.d. | อิสระและแจกแจงเหมือนกัน |
| stationarity | ความนิ่งของข้อมูล (mean/variance คงที่) |
| scale with time | ขยายตามเวลา |
| linear combination | ผลรวมเชิงเส้น |
| horizon | ขอบเขตเวลา/ระยะเวลาลงทุน |
