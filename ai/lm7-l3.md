# LM7-L3 · Central Limit Theorem & Standard Error

ทฤษฎีบทขีดจำกัดกลางและ standard error ของค่าเฉลี่ยตัวอย่าง

โมดูล: LM7 Estimation and Inference

## เป้าหมายการเรียนรู้

อธิบาย CLT และความสำคัญต่อการแจกแจงและ standard error ของ sample mean

## สรุปเนื้อหา

- ประชากรใดก็ได้ที่มี mean μ และ variance σ² จำกัด เมื่อสุ่มตัวอย่างขนาด n ใหญ่ x̄ จะมีการแจกแจงประมาณปกติ โดยมี mean = μ และ variance = σ²/n
- CLT ใช้กับการแจกแจงใดก็ได้ (ไม่ต้องปกติ) แต่ต้องมี n ใหญ่ และการสุ่มต้องเป็น random sample
- σ²/n เล็กลงเมื่อ n โตขึ้น จึงโอกาสน้อยลงที่ x̄ จะห่างจาก μ มาก ตัวอย่างใหญ่ขึ้นลด sampling error
- standard error ของ x̄ = σ/√n เมื่อรู้ σ ของประชากร หรือ s/√n เมื่อไม่รู้ σ (ซึ่งเป็นกรณีปกติ) s = รากของ sample variance
- SD วัดการกระจายของ “ข้อมูล” รอบค่าเฉลี่ย · standard error วัดความไม่แน่นอนของ “ค่าประมาณ” (เช่น x̄) ที่มาจากการสุ่มตัวอย่าง
- SE = σ/√n → 1% = 6%/√n → √n = 6 → n = 36 · ถ้าต้องการ SE = 0.25% → √n = 24 → n = 576 (ใหญ่ขึ้น 16 เท่า เพราะ SE แปรผกผันกับ √n)
- SE = √(2.45/40) = √0.06125 = 0.2475 ≈ 0.25
- SE ∝ 1/√n: ต้องการ SE ลดครึ่ง → เพิ่ม n ขึ้น 4 เท่า (n = 100 → 400: SE จาก 1.0 เป็น 0.5 เมื่อ σ = 10)
- ความเสี่ยงของพอร์ตไม่ได้ลดเหลือศูนย์เมื่อกระจายลงทุนมากขึ้น เพราะผลตอบแทนหลักทรัพย์ไม่อิสระต่อกัน (มี covariance) และ CLT เป็นเรื่องของ x̄ ไม่ใช่ความเสี่ยงของพอร์ต

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| CLT: distribution of the sample mean | x̄ ~ approximately Normal(μ, σ²/n) | X bar is approximately normal with mean mu and variance sigma squared over n. |
| Standard error (σ known) | σ_x̄ = σ / √n | The standard error equals sigma divided by the square root of n. |
| Standard error (σ unknown) | s_x̄ = s / √n | The estimated standard error equals s divided by the square root of n. |

## กับดักข้อสอบ

- กับดักข้อสอบ: variance ของ x̄ = σ²/n แต่ standard error = σ/√n (ต้องถอดราก)
- กับดักข้อสอบ: CLT ไม่ต้องการประชากรปกติ แต่ต้องการตัวอย่าง “สุ่ม” และ n ใหญ่พอ
- กับดักข้อสอบ: อย่าใช้ CLT สรุปว่าการกระจายลงทุนทำให้ SD ของพอร์ตเป็นศูนย์

## คำศัพท์

| English | ไทย |
|---|---|
| central limit theorem | ทฤษฎีบทขีดจำกัดกลาง |
| standard error | ค่าคลาดเคลื่อนมาตรฐาน |
| approximately normal | ใกล้เคียงปกติ |
| finite variance | ความแปรปรวนจำกัด |
| dispersion | การกระจาย |
| inaccuracy | ความไม่แม่นยำ |
| cross-sectional | ข้ามหน่วยในเวลาเดียวกัน |
| distinct | แตกต่างกัน |
