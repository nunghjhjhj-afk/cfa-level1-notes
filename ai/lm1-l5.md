# LM1-L5 · Annualized & Continuously Compounded

ผลตอบแทนต่อปี และทบต้นแบบต่อเนื่อง

โมดูล: LM1 Rates and Returns

## เป้าหมายการเรียนรู้

คำนวณและตีความผลตอบแทนต่อปีและผลตอบแทนทบต้นแบบต่อเนื่อง พร้อมอธิบายว่าเหมาะกับงานแบบไหน

## กับดักที่ต้องระวังก่อน

ระวังสับสน EAR กับ Stated Rate — ถ้าทบต้นบ่อยขึ้น EAR จะสูงขึ้นเสมอ

## สรุปเนื้อหา

- ช่วงเวลาที่คิดผลตอบแทนต่างกัน (3 เดือน ไตรมาสหน้า) จึงมักแปลงเป็นรายปีเพื่อเทียบกัน และสูตรหลายสูตร เช่น Black–Scholes ต้องใช้ผลตอบแทนและเวลาเป็นรายปี
- ดอกเบี้ยจ่ายมากกว่าปีละครั้ง: PV = FV_N × (1 + R_s/m)^(−mN) โดย m = จำนวนงวดทบต้นต่อปี Example 11: ต้องการ CAD 5,000,000 ในอีก 10 ปี อัตรา 6% ทบต้นรายเดือน → PV = 5,000,000 × (1.005)^(−120) = CAD 2,748,163.67
- R_annual = (1 + R_period)^c − 1 โดย c = จำนวนงวดต่อปี รายสัปดาห์ c = 52, เดือน 12, ไตรมาส 4, 15 วัน c = 365/15 ตัวอย่าง: 0.2% ต่อสัปดาห์ → 10.95% · 0.4% ใน 15 วัน → 10.20% · 20% ใน 18 เดือน (c = 2/3) → 12.92%
- แปลงข้ามฐานเวลาใช้สูตรเดียวกัน เช่น รายวัน → รายสัปดาห์ c = 5 (วันซื้อขาย); รายปี → รายสัปดาห์ c = 1/52 ส่วนวันที่ใช้ขึ้นกับ convention: 365 วันปฏิทิน หรือราว 250 วันซื้อขาย
- การทำให้เป็นรายปีสมมติว่าผลตอบแทนซ้ำได้เท่าเดิมและนำเงินไปลงทุนซ้ำได้ ซึ่งมักไม่จริง ได้ 5% ในหนึ่งสัปดาห์ไม่ได้แปลว่าจะได้ 5% ทุกสัปดาห์ (จะกลายเป็น 1,164.3% ต่อปี)
- Example 12: Security A 6.2% ใน 100 วัน → 24.55% · B 2% ใน 4 สัปดาห์ → 29.36% · C 5% ใน 3 เดือน → 21.55% · Example 13 (ETF): 4.61% ใน 146 วัน → 11.93% · 1.10% ใน 5 สัปดาห์ → 12.05% · 14.35% ใน 15 เดือน → 11.32% ETF 2 สูงสุด ทั้งที่ผลตอบแทนงวดต่ำสุด
- r = ln(1 + R) = ln(P_t+1 / P_t) ตัวอย่าง HPR รายสัปดาห์ 0.04 → ln(1.04) = 0.039221 · ซื้อ USD 30 ราคาต่อมา 34.50 → ln(1.15) = 0.139762 หรือ 13.98% ซึ่ง “น้อยกว่า” HPR 15%
- ช่วงยาว: r₀,T = ln(P_T / P₀) และ P_T = P₀ × exp(r₀,T) continuously compounded return ของหลายงวด “บวกกันได้” ต่างจาก HPR ที่ต้องคูณ

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Present value, non-annual compounding (7) | PV = FV_N (1 + R_s/m)^(−mN) | PV equals FV sub N, times one plus R sub s over m, all to the power of minus m times N. |
| Annualizing a return (8) | R_annual = (1 + R_period)^c − 1 | R annual equals one plus R period, to the power c, minus one. |
| Continuously compounded return (10) | r = ln(P_t+1 / P_t) = ln(1 + R) | Little r equals the natural log of P at t plus one over P at t, which equals the natural log of one plus R. |
| Ending price (11) | P_T = P₀ · exp(r₀,T) | P sub T equals P sub zero, times e to the power of r sub zero comma T. |
| Effective Annual Rate (EAR) | EAR = (1 + r_s / m)^m - 1 |  |

## กับดักข้อสอบ

- อย่าคูณอัตรารายงวดด้วยจำนวนงวดตรงๆ (0.2% × 52 = 10.4%) คำตอบที่ถูกต้องต้องทบต้น: (1.002)^52 − 1 = 10.95%
- การจัดอันดับหลัง annualize อาจสลับกับอันดับก่อน annualize: ETF 2 ได้ผลตอบแทนงวดต่ำสุด (1.10%) แต่ annualized สูงสุด (12.05%)
- โจทย์ continuously compounded ให้ใช้ ln ของราคาปลาย/ราคาต้น ไม่ใช่ HPR (208.25 → 186.75: HPR = −10.32% แต่ r = −10.90%)
- การจำลองและ lognormal distribution ที่ใช้ continuous compounding อยู่ใน Module 6 ไฟล์นี้มีแค่นิยามและสูตร

## คำศัพท์

| English | ไทย |
|---|---|
| annualize | ทำให้เป็นรายปี |
| compounding period | งวดการทบต้น |
| periodic rate | อัตราต่องวด |
| quoted annual rate | อัตราที่ประกาศเป็นรายปี |
| reinvestment assumption | สมมติฐานการนำไปลงทุนซ้ำ |
| natural logarithm (ln) | ลอการิทึมธรรมชาติ |
| price relative | อัตราส่วนราคา (P₁/P₀) |
| continuously compounded | ทบต้นแบบต่อเนื่อง |
| effective annual rate (EAR) | อัตราดอกเบี้ยแท้จริงต่อปี |

## คำที่มักสับสน

| คำ | ไม่เหมือนกับ | ต่างกันอย่างไร |
|---|---|---|
| Effective Annual Rate | Nominal / Stated Rate | Stated Rate ยังไม่รวมผลของการทบต้น |

## บทที่เกี่ยวข้อง

- [LM2-L1 PV, FV and Discount Bonds](https://nunghjhjhj-afk.github.io/cfa-level1-notes/ai/lm2-l1.md)
- [LM2-L2 Coupon Bonds and Yield to Maturity](https://nunghjhjhj-afk.github.io/cfa-level1-notes/ai/lm2-l2.md)
- [EQ2-L1 What a Security Market Index Is: Price Return, Total Return and the Divisor](https://nunghjhjhj-afk.github.io/cfa-level1-notes/ai/eq2-l1.md)
