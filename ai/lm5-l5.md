# LM5-L5 · Portfolio Mathematics: Practice & Review

โจทย์รวมและสรุปบททั้งหมดของ LM5

โมดูล: LM5 Portfolio Mathematics

## เป้าหมายการเรียนรู้

ทบทวนทั้งบท: ผลตอบแทน ความเสี่ยง correlation และ safety-first

## สรุปเนื้อหา

- เลือกใช้ % ทั้งหมดหรือทศนิยมทั้งหมด ผลลัพธ์เท่ากัน (variance 400%² = 0.0400) แต่อย่าสลับกลางทาง
- ขั้นตอน: (1) E(Rp) = Σ wE (2) Cov = ρσ₁σ₂ (3) σ² = w₁²σ₁² + w₂²σ₂² + 2w₁w₂Cov (4) σ = √σ²
- ตัวอย่าง w = 0.60/0.40, σ = 20%/10%: ρ = 1 → σp = 16% (ค่าเฉลี่ยถ่วง) · ρ = 0.5 → 14.42% · ρ = 0 → 12.65% · ρ = −1 → |12 − 4| = 8%
- ρ = +1 → σp = w₁σ₁ + w₂σ₂ ไม่มีประโยชน์จากการกระจาย · ยิ่ง ρ ลดลง ประโยชน์ยิ่งมาก
- Cov = 0.20(12)(25) = 60 · นำไปใส่สูตร variance พอร์ต (ต้องรู้ weights)
- ลบ 5 เส้นทแยง = 20 · สมมาตร → 10 ค่าที่ไม่ซ้ำ
- (1) หา R_L = ถอน ÷ มูลค่าพอร์ต (2) SFR = (E − R_L)/σ ทุกพอร์ต (3) เลือกสูงสุด (4) ถ้าถามความน่าจะเป็น ใช้ N(−SFR)
- σ² = 213.69 → σ = 14.62% (ตรวจด้วยเทอม variance 128.09 และเทอม covariance 85.6)

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Perfectly correlated assets (ρ = +1) | σp = w₁σ₁ + w₂σ₂ | Sigma p equals w one sigma one plus w two sigma two. |
| Perfectly negatively correlated (ρ = −1) | σp = \|w₁σ₁ − w₂σ₂\| | Sigma p equals the absolute value of w one sigma one minus w two sigma two. |
| Safety-first probability | P(Rp < R_L) = N(−SFRatio) | The shortfall probability equals the standard normal CDF of minus the ratio. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ตรวจหน่วยให้ตรงกัน (% กับทศนิยม) และถอดรากเมื่อโจทย์ถาม SD
- กับดักข้อสอบ: ρ = −1 ไม่ได้ทำให้ความเสี่ยงเป็นศูนย์เสมอไป (ต้องมีน้ำหนักและ σ ที่หักล้างกันพอดี)
- กับดักข้อสอบ: อย่าสับสนระหว่าง SFRatio (ใช้ R_L) กับ Sharpe (ใช้ risk-free) — เหมือนกันเฉพาะเมื่อ R_L = Rf

## คำศัพท์

| English | ไทย |
|---|---|
| perfect correlation | สหสัมพันธ์สมบูรณ์ |
| upper bound | ขอบเขตบน |
| recipe | ขั้นตอน/สูตรทำ |
| units | หน่วย |
| diagonal | เส้นทแยงมุม |
| consistent | สอดคล้อง/ไม่สลับ |
| estimate | ประมาณการ |
| interpret | ตีความ |
