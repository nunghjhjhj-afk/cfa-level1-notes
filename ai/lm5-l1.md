# LM5-L1 · Portfolio Expected Return & Covariance

ผลตอบแทนคาดหวังของพอร์ตและโคแวเรียนซ์

โมดูล: LM5 Portfolio Mathematics

## เป้าหมายการเรียนรู้

คำนวณและตีความค่าคาดหวัง ความแปรปรวน ส่วนเบี่ยงเบนมาตรฐาน โคแวเรียนซ์ และสหสัมพันธ์ของผลตอบแทนพอร์ต

## สรุปเนื้อหา

- ทฤษฎีพอร์ตสมัยใหม่ (MPT) ใช้ expected return เป็นตัวแทนผลตอบแทน และ variance ของผลตอบแทนเป็นตัวแทนความเสี่ยง ค่าของทั้งพอร์ตคำนวณจากสินทรัพย์รายตัว
- E(Rp) = w₁E(R₁) + w₂E(R₂) + … + wₙE(Rₙ) โดย w คือสัดส่วนเงินลงทุน (weights รวมกันเท่ากับ 1) พอร์ตมีค่าคาดหวังเป็นค่าเฉลี่ยถ่วงน้ำหนัก ไม่มีผลของ “การกระจายความเสี่ยง” ในส่วนนี้
- E(Rp) = 0.50(13%) + 0.25(6%) + 0.25(15%) = 6.5 + 1.5 + 3.75 = 11.75%
- Cov(Rᵢ,Rⱼ) = E{[Rᵢ − E(Rᵢ)][Rⱼ − E(Rⱼ)]} ถ้าคำนวณจากข้อมูลในอดีตขนาด n ใช้ Σ(Rᵢ − R̄ᵢ)(Rⱼ − R̄ⱼ)/(n − 1)
- ค่าลบ = ผลตอบแทนมักเคลื่อนไปคนละด้านของค่าคาดหวัง · ค่า 0 = ไม่สัมพันธ์กันเชิงเส้น · ค่าบวก = มักอยู่ด้านเดียวกัน (ทั้งสูงหรือทั้งต่ำกว่าค่าคาดหวัง) ส่วนขนาดของตัวเลขตีความยากเพราะขึ้นกับหน่วย
- Cov(R,R) = E{[R − E(R)]²} = σ²(R) ดังนั้นเส้นทแยงมุมของ covariance matrix คือความแปรปรวนของแต่ละสินทรัพย์
- สำหรับ n สินทรัพย์มี n variance และ n(n − 1)/2 covariance ที่ไม่ซ้ำ เช่น 3 สินทรัพย์ → 3 covariance · 5 สินทรัพย์ → 10 · 20 สินทรัพย์ → 190 (เพราะ Cov(Ra,Rb) = Cov(Rb,Ra))
- พอร์ต 20 สินทรัพย์มี 20 variance แต่มี 380 เทอม covariance นอกเส้นทแยง (190 คู่ นับสองครั้ง) ดังนั้นความเสี่ยงของพอร์ตขึ้นกับ co-movement มากกว่าความผันผวนรายตัว

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Portfolio expected return | E(Rp) = Σ wᵢ E(Rᵢ) | E of R p equals the sum of w i times E of R i. |
| Covariance (expectation form) | Cov(Rᵢ,Rⱼ) = E{[Rᵢ − E(Rᵢ)][Rⱼ − E(Rⱼ)]} | Covariance of R i and R j equals the expected value of R i minus its mean, times R j minus its mean. |
| Sample covariance | Cov(Rᵢ,Rⱼ) = Σ (Rᵢₜ − R̄ᵢ)(Rⱼₜ − R̄ⱼ) / (n − 1) | Sample covariance equals the sum of the cross-products of deviations, divided by n minus one. |
| Number of distinct covariances | n(n − 1) / 2 | n times n minus one, over two. |

## กับดักข้อสอบ

- กับดักข้อสอบ: weights ต้องรวมเป็น 1 (ถ้าให้เป็นเงินจริง ให้หารด้วยมูลค่าพอร์ตก่อน)
- กับดักข้อสอบ: ขนาดของ covariance ตีความตรงๆ ไม่ได้ (ขึ้นกับหน่วย) บอกได้แค่ “ทิศทาง” ถ้าจะดูความแรงให้ใช้ correlation
- กับดักข้อสอบ: นับ covariance ที่ไม่ซ้ำคือ n(n − 1)/2 ไม่ใช่ n² − n

## คำศัพท์

| English | ไทย |
|---|---|
| portfolio | พอร์ตการลงทุน |
| weight | สัดส่วนเงินลงทุน |
| component | ส่วนประกอบ |
| co-movement | การเคลื่อนไหวไปด้วยกัน |
| off-diagonal | นอกเส้นทแยงมุม |
| symmetric | สมมาตร |
| distinct | ไม่ซ้ำกัน |
| measure of risk | ตัววัดความเสี่ยง |
