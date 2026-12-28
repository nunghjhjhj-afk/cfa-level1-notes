# LM5-L2 · Portfolio Variance & Diversification

ความแปรปรวนของพอร์ตและประโยชน์ของการกระจายความเสี่ยง

โมดูล: LM5 Portfolio Mathematics

## เป้าหมายการเรียนรู้

คำนวณและตีความ variance และ SD ของผลตอบแทนพอร์ต

## สรุปเนื้อหา

- σ²(Rp) = Σᵢ Σⱼ wᵢ wⱼ Cov(Rᵢ,Rⱼ) ทุกคู่ (i, j) รวมคู่ i = j ซึ่งก็คือ wᵢ²σᵢ²
- σ²(Rp) = w₁²σ₁² + w₂²σ₂² + 2w₁w₂Cov(R₁,R₂) และใช้ Cov = ρσ₁σ₂ ได้ถ้าโจทย์ให้ correlation
- E₁ = 4%, E₂ = 8%, σ₁ = 6%, σ₂ = 15%, ρ = 0.30 → Cov = 0.30(6)(15) = 27 · E(Rp) = 0.40(4) + 0.60(8) = 6.4% · σ² = 0.16(36) + 0.36(225) + 2(0.40)(0.60)(27) = 5.76 + 81 + 12.96 = 99.72 → σ = 9.99%
- σ²(Rp) = w₁²σ₁² + w₂²σ₂² + w₃²σ₃² + 2w₁w₂Cov₁₂ + 2w₁w₃Cov₁₃ + 2w₂w₃Cov₂₃ ตัวคูณ 2 มาจากคู่ที่นับสองทิศ
- ความแปรปรวน 400, 81, 441 · Cov(S&P,Bonds) = 45, Cov(S&P,EAFE) = 189, Cov(Bonds,EAFE) = 38 → 100 + 5.0625 + 27.5625 + 11.25 + 47.25 + 4.75 = 195.875 → σ = 13.99%
- เทอม variance เพียงสามเทอมรวม 100 + 5.0625 + 27.5625 = 132.625 (σ = 11.52%) ถ้า covariance เป็น 0 ความเสี่ยงจะลดลงเหลือ 11.52% และถ้า covariance เป็นลบ ความเสี่ยงจะลดลงอีก
- ผลตอบแทนคาดหวังคงเดิม แต่ความเสี่ยงของพอร์ตลดลงเมื่อ covariance (หรือ correlation) ต่ำลง นี่คือแก่นของ modern portfolio theory
- σ² = 0.04(196) + 0.09(225) + 0.25(400) + 2(0.20)(0.30)(105) + 2(0.20)(0.50)(140) + 2(0.30)(0.50)(150) = 7.84 + 20.25 + 100 + 12.6 + 28 + 45 = 213.69

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Two-asset portfolio variance | σ²(Rp) = w₁²σ₁² + w₂²σ₂² + 2w₁w₂Cov(R₁,R₂) | Sigma squared of R p equals w one squared sigma one squared, plus w two squared sigma two squared, plus two w one w two times the covariance. |
| General portfolio variance | σ²(Rp) = Σᵢ Σⱼ wᵢ wⱼ Cov(Rᵢ,Rⱼ) | Sigma squared of R p equals the double sum of w i, w j and the covariance of R i and R j. |
| Covariance from correlation | Cov(R₁,R₂) = ρ σ₁ σ₂ | Covariance equals rho times sigma one times sigma two. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ลืมยกกำลังสองของ weight (w², ไม่ใช่ w) และลืมตัวคูณ 2 หน้าเทอม covariance
- กับดักข้อสอบ: ผลลัพธ์ของสูตรคือ variance ถ้าโจทย์ถาม SD ต้องถอดราก (195.875 → 13.99%)
- กับดักข้อสอบ: ถ้าโจทย์ให้ correlation ต้องแปลงเป็น covariance ด้วย Cov = ρσ₁σ₂ ก่อนใส่สูตร

## คำศัพท์

| English | ไทย |
|---|---|
| diversification | การกระจายความเสี่ยง |
| decompose | แยกส่วนประกอบ |
| compact | กระชับ |
| cross-product | ผลคูณไขว้ |
| all else equal | เมื่อปัจจัยอื่นคงที่ |
| contribution | ส่วนที่มีผล |
| square root | รากที่สอง |
| perfectly | อย่างสมบูรณ์ |
