# LM5-L4 · Shortfall Risk & Roy's Safety-First Criterion

ความเสี่ยงต่ำกว่าเป้าและเกณฑ์ safety-first ของรอย

โมดูล: LM5 Portfolio Mathematics

## เป้าหมายการเรียนรู้

นิยาม shortfall risk คำนวณ safety-first ratio และเลือกพอร์ตที่ดีที่สุดด้วยเกณฑ์ safety-first ของรอย

## สรุปเนื้อหา

- SD นับความผันผวนทั้งด้านบวกและลบ แต่นักลงทุนหลายคนกังวลเฉพาะ “ตกต่ำกว่าเป้า” Shortfall risk = ความเสี่ยงที่มูลค่า (หรือผลตอบแทน) ของพอร์ตจะต่ำกว่าระดับขั้นต่ำที่ยอมรับได้ในช่วงเวลาหนึ่ง เช่น สินทรัพย์ของกองทุนบำนาญต่ำกว่าหนี้สิน
- เลือกพอร์ตที่ทำให้ P(Rp < R_L) ต่ำที่สุด โดย R_L (shortfall level / threshold) คือผลตอบแทนขั้นต่ำที่ยอมรับได้
- SFRatio = [E(Rp) − R_L] / σp บอกว่าค่าเฉลี่ยอยู่สูงกว่าเป้ากี่ SD ยิ่งสูงยิ่งดี (ข้อสมมติ: ผลตอบแทนแจกแจงปกติ)
- P(Rp < R_L) = N(−SFRatio) = 1 − N(SFRatio) · วิธีเลือก: (1) คำนวณ SFRatio ทุกพอร์ต (2) เลือกพอร์ตที่ ratio สูงสุด
- SFR₁ = (12 − 2)/15 = 0.667 · SFR₂ = (14 − 2)/16 = 0.75 → Portfolio 2 ดีกว่า · P(R < 2%) = N(−0.75) = 1 − 0.7734 = 0.2266 ≈ 23%
- ใส่ R_L = risk-free rate → SFRatio = Sharpe ratio ดังนั้นพอร์ตที่มี Sharpe สูงสุดคือพอร์ตที่ทำให้โอกาสได้ผลตอบแทนต่ำกว่า risk-free น้อยที่สุด (ภายใต้ normality)
- R_L = 30,000/800,000 = 3.75% · A: E 25%, σ 27% → (25 − 3.75)/27 = 0.787 · B: E 11%, σ 8% → 0.906 · C: E 14%, σ 20% → 0.5125 · B มี ratio สูงสุด
- P(R < 3.75%) = N(−0.90625) = 0.1824 ≈ 18.2% (ถ้าปัดเป็น 0.91 ใช้ตารางได้ 1 − 0.8186 = 18.1%)
- พอร์ต GBP1,350,000 ถอน GBP50,000 → R_L = 3.7% · ถ้า E = 12%, σ = 17% → SFR = (12 − 3.7)/17 = 0.488 → P(shortfall) = N(−0.488) ≈ 31.3%
- VaR = ขาดทุนขั้นต่ำที่คาดว่าจะเกิดอย่างน้อยตามความน่าจะเป็นที่กำหนด ในช่วงเวลาหนึ่ง (เช่น 95% VaR รายวัน) ใช้ร่วมกับ stress test และ scenario analysis

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Safety-first ratio | SFRatio = [E(Rp) − R_L] / σp | The safety-first ratio equals the expected portfolio return minus the shortfall level, divided by the portfolio standard deviation. |
| Probability of a shortfall (normal returns) | P(Rp < R_L) = N(−SFRatio) | The probability of a shortfall equals the standard normal CDF of minus the safety-first ratio. |
| Shortfall level from a withdrawal | R_L = Withdrawal / Portfolio value | The shortfall level equals the amount withdrawn divided by the portfolio value. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ต้องลบ R_L (ไม่ใช่ risk-free เสมอไป) และหารด้วย σ ของพอร์ต ไม่ใช่ variance
- กับดักข้อสอบ: ผลตอบแทนคาดหวังสูงสุดไม่ได้แปลว่าดีที่สุด (พอร์ต A: E = 25% แต่ SFR ต่ำกว่า B เพราะ σ สูง)
- กับดักข้อสอบ: โอกาสพลาดคือ N(−SFRatio) ไม่ใช่ N(+SFRatio)

## คำศัพท์

| English | ไทย |
|---|---|
| shortfall risk | ความเสี่ยงต่ำกว่าเป้า |
| threshold | ระดับเป้าหมายขั้นต่ำ |
| safety-first ratio | อัตราส่วน safety-first |
| Roy's criterion | เกณฑ์ของรอย |
| invade principal | แตะเงินต้น |
| liability | หนี้สิน/ภาระผูกพัน |
| downside | ด้านลบ |
| quasi-liability | ภาระกึ่งผูกพัน |
