# LM5-L3 · Correlation & Joint Probability Functions

สหสัมพันธ์ การพยากรณ์ด้วยฟังก์ชันความน่าจะเป็นร่วม และความเป็นอิสระ

โมดูล: LM5 Portfolio Mathematics

## เป้าหมายการเรียนรู้

คำนวณและตีความ covariance และ correlation จากฟังก์ชันความน่าจะเป็นร่วมของผลตอบแทน

## สรุปเนื้อหา

- ρ(Rᵢ,Rⱼ) = Cov(Rᵢ,Rⱼ) / [σ(Rᵢ)σ(Rⱼ)] ไม่มีหน่วย อยู่ระหว่าง −1 ถึง +1 วัดความสัมพันธ์เชิงเส้น เขียนได้อีกแบบ Corr(Rᵢ,Rⱼ) หรือ ρᵢⱼ
- ใกล้ +1 = เชิงเส้นบวกแรง · ใกล้ −1 = เชิงเส้นลบแรง · ใกล้ 0 = เชิงเส้นอ่อนหรือไม่มี ยิ่งใกล้ 0 ยิ่งอ่อน (−0.1 อ่อนกว่า 0.6)
- ρ = 110 / (16 × 9) = 110/144 = 0.7639 ≈ 0.764 · ถ้า σ² = 256 ต้องถอดรากก่อน (√256 = 16) และ √81 = 9
- P(X = 3, Y = 2) คือความน่าจะเป็นที่ X = 3 และ Y = 2 พร้อมกัน ใช้พยากรณ์ covariance ในอนาคตเมื่อไม่มีข้อมูลในอดีต
- Cov(Rₐ,R_b) = ΣᵢΣⱼ P(Rₐᵢ,R_bⱼ)(Rₐᵢ − ERₐ)(R_bⱼ − ER_b)
- BankCorp: 25%, 12%, 10% → E = 14% · NewBank: 20%, 16%, 10% → E = 15% · cross-products: 11(5) = 55, (−2)(1) = −2, (−4)(−5) = 20
- Cov = 0.20(55) + 0.50(−2) + 0.30(20) = 11 − 1 + 6 = 16 · σ²(BankCorp) = 31 → σ = 5.57 · σ²(NewBank) = 13 → σ = 3.61 · ρ = 16/(5.57 × 3.61) = 0.797
- X และ Y เป็นอิสระต่อกันก็ต่อเมื่อ P(X,Y) = P(X)P(Y) สำหรับทุกคู่ · อิสระ → uncorrelated แต่ uncorrelated ไม่จำเป็นต้องอิสระ เพราะ correlation วัดเฉพาะความสัมพันธ์เชิงเส้น
- E(XY) = E(X)E(Y) ใช้ได้เมื่อ X, Y uncorrelated (หรืออิสระ) เช่น รายได้ = ราคา × ปริมาณ ทำให้การพยากรณ์ง่ายขึ้น
- Cov = 0.24(0.64)(0.56) = 0.0860

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Correlation | ρ(Rᵢ,Rⱼ) = Cov(Rᵢ,Rⱼ) / [σ(Rᵢ) σ(Rⱼ)] | Rho of R i and R j equals the covariance, divided by sigma of R i times sigma of R j. |
| Covariance from a joint probability function | Cov(Rₐ,R_b) = Σᵢ Σⱼ P(Rₐᵢ,R_bⱼ)(Rₐᵢ − ERₐ)(R_bⱼ − ER_b) | Covariance equals the sum over all pairs of the joint probability times the deviation of R A times the deviation of R B. |
| Independence | P(X,Y) = P(X) P(Y) | P of X and Y equals P of X times P of Y. |
| Product of uncorrelated variables | E(XY) = E(X) E(Y) | E of X times Y equals E of X times E of Y. |

## กับดักข้อสอบ

- กับดักข้อสอบ: โจทย์ให้ variance (σ²) ไม่ใช่ SD ต้องถอดรากก่อนหาร (256 → 16, 81 → 9)
- กับดักข้อสอบ: correlation ที่ติดลบมากไม่ได้แปลว่าอ่อน — ดูขนาด |ρ| ไม่ใช่เครื่องหมาย
- กับดักข้อสอบ: uncorrelated ≠ independent (เช่น ความสัมพันธ์แบบโค้งอาจมี ρ = 0 แต่ไม่อิสระ)

## คำศัพท์

| English | ไทย |
|---|---|
| correlation | สหสัมพันธ์ |
| linear association | ความสัมพันธ์เชิงเส้น |
| joint probability function | ฟังก์ชันความน่าจะเป็นร่วม |
| forward-looking | มองไปข้างหน้า |
| uncorrelated | ไม่มีสหสัมพันธ์ |
| independent | เป็นอิสระต่อกัน |
| pure number | ตัวเลขไม่มีหน่วย |
| industry conditions | ภาวะอุตสาหกรรม |
