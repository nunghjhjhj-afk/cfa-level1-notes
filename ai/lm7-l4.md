# LM7-L4 · Resampling: Bootstrap & Jackknife

การสุ่มซ้ำ: bootstrap, standard error จาก resample และ jackknife

โมดูล: LM7 Estimation and Inference

## เป้าหมายการเรียนรู้

อธิบายการใช้ resampling (bootstrap, jackknife) เพื่อประมาณการแจกแจงของสถิติ

## สรุปเนื้อหา

- เมื่อไม่มีสูตร (เช่น SE ของ median) หรือสูตรซับซ้อน เราใช้การสุ่มซ้ำจากตัวอย่างเดิมเพื่อประมาณการแจกแจงของสถิติ
- ทำซ้ำ B ครั้ง แต่ละ resample มี n ค่า (บางค่าซ้ำ บางค่าหาย) แล้วคำนวณสถิติ θ̂_b จากทุก resample
- s = √{ [1/(B − 1)] Σ (θ̂_b − θ̄)² } โดย θ̄ คือค่าเฉลี่ยของ B ค่าประมาณ (นี่คือ Equation 4)
- SE = √(1.94143/999) = √0.0019434 = 0.04408 · mean ของ resample means = −0.01367
- mean ของ 200 resample means = 0.0261 · ผลรวมกำลังสองของส่วนต่าง = 0.835 → SE = √(0.835/199) = 0.0648
- สูตร s/√n ใช้ได้กับ “ค่าเฉลี่ย” เท่านั้น สำหรับ median ให้ใช้ bootstrap ซึ่งใช้ได้กับ estimator ที่ซับซ้อนและช่วยสร้าง confidence interval
- ตัวอย่างขนาด n → สร้าง n jackknife samples แต่ละชุดมี n − 1 ค่า (ตัดออกทีละค่า) ได้ผลเดียวกันทุกครั้ง (ไม่สุ่ม) และมักใช้ลด bias ของ estimator ตลอดจนหา SE และ CI
- jackknife ทำซ้ำ n ครั้งแน่นอน · bootstrap ต้องตัดสินใจเลือกจำนวน resample B เอง (เช่น 200 หรือ 1,000) และผลต่างกันในแต่ละรอบเพราะสุ่ม
- ไม่ต้องสมมติรูปการแจกแจงของประชากร ใช้ในการเงิน เช่น historical simulation ในการจัดสรรสินทรัพย์ และการเทียบผลงานกับ benchmark

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Bootstrap standard error | s_θ̂ = √{ [1/(B − 1)] Σ (θ̂_b − θ̄)² } | The standard error equals the square root of the sum of squared deviations of the B estimates from their mean, divided by B minus one. |
| Number of jackknife samples | n samples of size n − 1 | A jackknife of a sample of size n has n samples of size n minus one. |
| Bootstrap mean of means | θ̄ = (1/B) Σ θ̂_b | The mean of the resample estimates equals the sum divided by B. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ตัวหารของ SE แบบ bootstrap คือ B − 1 (199 เมื่อ B = 200) และต้องถอดรากท้ายสุด
- กับดักข้อสอบ: bootstrap ใส่คืน, jackknife ไม่ใส่คืน (ตัดออกทีละค่า)
- กับดักข้อสอบ: s/√n ใช้กับ x̄ เท่านั้น ไม่ใช่ median

## คำศัพท์

| English | ไทย |
|---|---|
| resampling | การสุ่มซ้ำ |
| bootstrap | บูตสแตรป |
| jackknife | แจ็กไนฟ์ (ตัดออกทีละค่า) |
| non-parametric | ไม่ระบุรูปการแจกแจง |
| estimator | ตัวประมาณค่า |
| bias | ความเอนเอียง |
| confidence interval | ช่วงความเชื่อมั่น |
| analytical formula | สูตรเชิงวิเคราะห์ |
