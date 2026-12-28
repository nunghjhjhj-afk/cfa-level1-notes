# LM1-L6 · Gross, Net, After-Tax, Real & Leveraged

ผลตอบแทนรวม สุทธิ หลังภาษี ที่แท้จริง และใช้เลเวอเรจ

โมดูล: LM1 Rates and Returns

## เป้าหมายการเรียนรู้

คำนวณและตีความมาตรวัดผลตอบแทนหลัก พร้อมอธิบายว่าแต่ละวิธีเหมาะกับงานแบบไหน

## สรุปเนื้อหา

- Gross return = ผลตอบแทนของสินทรัพย์ที่ผู้จัดการดูแล หลังหัก trading expenses และค่าคอมมิชชัน ไม่รวมค่าธรรมเนียมการจัดการ ค่าเก็บรักษา และภาษี เพราะต่างกันตามนักลงทุน จึงเป็นฐานเทียบ “ฝีมือ” ผู้จัดการ
- Net return = ผลตอบแทนที่กองทุนหาได้ให้นักลงทุนหลังหักค่าใช้จ่ายด้านการจัดการและบริหารทั้งหมด เป็นสิ่งที่นักลงทุนได้จริง กองทุนเล็กเสียเปรียบเพราะค่าบริหารคงที่ถูกหารด้วยสินทรัพย์น้อย
- ผลตอบแทนก่อนหน้าเป็น pre-tax nominal return ส่วน after-tax nominal return = ผลตอบแทนรวมหักภาษีเงินปันผล ดอกเบี้ย และกำไรที่รับรู้แล้ว นักลงทุนที่เสียภาษีจึงประเมินผู้จัดการจาก after-tax nominal return
- Real return ตัดผลเงินเฟ้อ: (1 + nominal) = (1 + real risk-free)(1 + inflation) และ (1 + real return) = (1 + real risk-free)(1 + risk premium) ใช้เทียบข้ามช่วงเวลาและข้ามประเทศ After-tax real return คือสิ่งที่นักลงทุนได้จริงหลังภาษีและเงินเฟ้อ
- Example 14 (Lohrmann): ค่าใช้จ่ายคงที่ EUR 500,000 จากสินทรัพย์ EUR 30 ล้าน = 1.67% ดังนั้น gross = 15% + 1.67% = 16.67% · after-tax ปีแรก = 15% − 0.20 × 15% = 12% · ปีที่ 5: after-tax 3% − 0.20 × 3% = 2.4% แล้วตัดเงินเฟ้อ 2% → real = 1.024/1.02 − 1 = 0.39%
- ถ้า Rp สูงกว่าต้นทุนเงินกู้ r_D เลเวอเรจเพิ่มผลตอบแทน แต่ถ้า Rp < r_D จะลดลง R_L = Rp + (V_B/V_E)(Rp − r_D) · ตัวอย่าง: พอร์ต EUR 10 ล้าน ผลตอบแทน 8% กู้ 30% (EUR 3 ล้าน) ดอกเบี้ย 5% → R_L = 8% + (3/7)(3%) = 9.29%
- Futures ใช้เงินแค่ 10% ของ notional ก็ถือสถานะได้ ผลตอบแทนที่ได้เป็น 10 เท่าของสินทรัพย์อ้างอิง ทั้งกำไรและขาดทุนขยาย 10 เท่า · กู้เงินครึ่งหนึ่ง = ผลตอบแทนรวม (gross) เป็น 2 เท่า แต่ต้องหักดอกเบี้ยก่อนเป็น net
- Practice Q13: gross 8.46% หักค่าบริหาร 1.60% (trading expenses 1.10% อยู่ใน gross แล้ว) → net 6.86% · กู้ EUR 2,500 จาก EUR 10,000 ดอกเบี้ย 6% → R_L = 6.86% + (2,500/7,500)(0.86%) = 7.15% · หลังภาษี 30%: 7.15% × 0.70 = 5.00%

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Real return (14) | (1 + real return) = (1 + real rf)(1 + risk premium) | One plus the real return equals one plus the real risk-free rate, times one plus the risk premium. |
| Real return from nominal | real = (1 + nominal)/(1 + inflation) − 1 | The real return equals one plus the nominal return, over one plus inflation, minus one. |
| Leveraged return (15) | R_L = Rp + (V_B/V_E)(Rp − r_D) | R sub L equals R sub p, plus V sub B over V sub E, times R sub p minus r sub D. |
| After-tax return | after-tax = return × (1 − tax rate) | The after-tax return equals the return times one minus the tax rate. |

## กับดักข้อสอบ

- ข้อผิดพลาดในหนังสือ: Example 14 (หน้า 35) พิมพ์ “15 percent% investor return” มี % ซ้ำ ความหมายคือ 15%
- Real return คิดเป็นอัตราส่วน ไม่ใช่ลบกัน: ตราสารทุน 8.0%, เงินเฟ้อ 2.1% → real = 1.080/1.021 − 1 = 5.8% (ไม่ใช่ 5.9%) เช่นเดียวกับ risk premium 1.080/1.025 − 1 = 5.4%
- เลเวอเรจกู้ครึ่งหนึ่ง “เพิ่ม gross return เป็น 2 เท่า” ไม่ใช่ net return เพราะต้องหักดอกเบี้ยก่อน และเลเวอเรจขยายทั้งกำไรและขาดทุน
- ลำดับการคิด: gross → net (หักค่าบริหาร) → เลเวอเรจ → หลังภาษี → ปรับเงินเฟ้อ เมื่อโจทย์ให้ trading expenses มา อย่าหักซ้ำ เพราะ gross หักไปแล้ว

## คำศัพท์

| English | ไทย |
|---|---|
| gross return | ผลตอบแทนก่อนหักค่าบริหาร |
| net return | ผลตอบแทนสุทธิ |
| after-tax nominal return | ผลตอบแทนระบุหลังภาษี |
| real return | ผลตอบแทนที่แท้จริง (หักเงินเฟ้อ) |
| inflation | เงินเฟ้อ |
| leverage (leveraged return) | การใช้เงินกู้ / ผลตอบแทนที่ใช้เลเวอเรจ |
| borrowing cost | ต้นทุนเงินกู้ |
| realized gain | กำไรที่รับรู้แล้ว |
