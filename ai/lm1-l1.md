# LM1-L1 · Interest Rates & Their Components

อัตราดอกเบี้ย = real risk-free + พรีเมียมความเสี่ยง

โมดูล: LM1 Rates and Returns

## เป้าหมายการเรียนรู้

ตีความดอกเบี้ยเป็นผลตอบแทนที่ต้องการ อัตราคิดลด หรือต้นทุนค่าเสียโอกาส และอธิบายดอกเบี้ยว่าเท่ากับ real risk-free rate บวกพรีเมียมของความเสี่ยงแต่ละชนิด

## สรุปเนื้อหา

- Time value of money คือความเท่าเทียมกันของกระแสเงินสดคนละวันที่ เงินวันนี้ดีกว่าเงินที่สัญญาว่าจะได้ในอนาคต จึงต้องมีฐานเดียวกันไว้เทียบ ดอกเบี้ย r (หรือ yield) คืออัตราผลตอบแทนที่สะท้อนความสัมพันธ์ระหว่างเงินสดคนละเวลา
- ตัวอย่างในหนังสือ: USD 9,500 วันนี้ เท่ากับ USD 10,000 ในอีก 1 ปี ค่าชดเชย = 500 ดังนั้นดอกเบี้ย = 500/9,500 = 5.26%
- ดอกเบี้ยมองได้ 3 แบบ (1) required rate of return คือผลตอบแทนขั้นต่ำที่นักลงทุนต้องได้จึงจะยอมลงทุน (2) discount rate ใช้คิดลดเงิน 10,000 ในอีกปีให้เป็น 9,500 วันนี้ (3) opportunity cost คือมูลค่าที่เสียไปจากการเลือกทางหนึ่ง เช่น ใช้เงินวันนี้แทนการออม ก็เสีย 5.26%
- ดอกเบี้ยแยกเป็นส่วนประกอบได้ r = real risk-free rate + inflation premium + default risk premium + liquidity premium + maturity premium
- Real risk-free rate = ดอกเบี้ยช่วงเดียวของสินทรัพย์ไร้ความเสี่ยงสมบูรณ์ หากไม่คาดว่าจะมีเงินเฟ้อ ส่วน inflation premium ชดเชยเงินเฟ้อที่คาดไว้ตลอดอายุหนี้
- Default risk premium ชดเชยความเสี่ยงที่ลูกหนี้ไม่จ่าย · Liquidity premium ชดเชยความเสี่ยงที่ขายแล้วได้ต่ำกว่า fair value เมื่อต้องรีบแปลงเป็นเงินสด · Maturity premium ชดเชยที่มูลค่าตลาดของหนี้ไวต่อดอกเบี้ยมากขึ้นเมื่ออายุยาวขึ้น
- Nominal risk-free rate = real risk-free + inflation premium ใช้แบบประมาณ (บวกกัน) หรือแบบแม่นยำ (1+nominal) = (1+real)(1+inflation premium) ดอกเบี้ย T-bill 90 วันเป็นตัวแทน nominal risk-free และอัตราที่ประกาศเป็นแบบ annualized
- Example 1: Investment 2 เหมือน Investment 1 แต่สภาพคล่องต่ำ ส่วนต่าง 2.5 − 2.0 = 0.5% คือ liquidity premium · Investment 4 กับ 5 อายุ 8 ปีเท่ากัน ส่วนต่าง 6.5 − 4.0 = 2.5% หัก liquidity 0.5% เหลือ default risk premium 2.0% · Investment 3 ต้องสูงกว่า 2.5% แต่ไม่เกิน 4.5%

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Interest rate components (1) | r = real risk-free + inflation + default + liquidity + maturity | r equals the real risk-free interest rate, plus the inflation premium, plus the default risk premium, plus the liquidity premium, plus the maturity premium. |
| Nominal risk-free rate (exact) | (1 + nominal) = (1 + real)(1 + inflation premium) | One plus the nominal risk-free rate equals one plus the real risk-free rate, times one plus the inflation premium. |
| Nominal risk-free rate (approximation) | nominal ≈ real + inflation premium | The nominal risk-free rate is approximately the real risk-free rate plus the inflation premium. |

## กับดักข้อสอบ

- ข้อสอบมักถามว่าพรีเมียมตัวไหนอธิบายส่วนต่างของสองตราสาร ให้ดูว่าสองตัวต่างกันที่อะไรเพียงอย่างเดียว: อายุต่างกัน = maturity · สภาพคล่องต่างกัน = liquidity · ความเสี่ยงผิดนัดต่างกัน = default
- การหา default premium จากคู่ที่ทั้งสภาพคล่องและความเสี่ยงผิดนัดต่างกัน ต้องหัก liquidity premium ออกก่อน (2.5% − 0.5% = 2.0% ไม่ใช่ 2.5%)
- เนื้อหาที่ไฟล์ไม่มี: การคำนวณ TVM เชิงกลไก (FV, PV, annuity) อยู่ในบท pre-read และ Module 2

## คำศัพท์

| English | ไทย |
|---|---|
| interest rate (yield) | อัตราดอกเบี้ย (อัตราผลตอบแทน) |
| required rate of return | ผลตอบแทนขั้นต่ำที่ต้องการ |
| discount rate | อัตราคิดลด |
| opportunity cost | ต้นทุนค่าเสียโอกาส |
| risk premium | พรีเมียมความเสี่ยง |
| liquidity | สภาพคล่อง |
| maturity | วันครบกำหนด / อายุตราสาร |
| default | การผิดนัดชำระ |
