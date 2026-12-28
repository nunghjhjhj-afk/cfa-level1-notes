# LM6-L4 · Bootstrap Resampling

การสุ่มซ้ำแบบ bootstrap ด้วยข้อมูลที่สังเกตได้

โมดูล: LM6 Simulation Methods

## เป้าหมายการเรียนรู้

อธิบายการใช้ bootstrap resampling ในการจำลองจากข้อมูลที่สังเกตได้

## สรุปเนื้อหา

- Bootstrap ใช้คอมพิวเตอร์สุ่มซ้ำจากตัวอย่างเดิมเพื่อประมาณการแจกแจงของสถิติ โดยไม่ต้องมีสูตรเชิงวิเคราะห์เช่น z-statistic หรือ t-statistic
- เราไม่รู้หน้าตาของประชากร มีแค่ตัวอย่างขนาด n ที่สุ่มมา จึง “จำลองการสุ่มจากประชากร” ด้วยการสุ่มจากตัวอย่างนั้น
- ดึงทีละค่าแล้วใส่คืน (replacement) บางค่าจึงถูกเลือกซ้ำหลายครั้ง บางค่าไม่ถูกเลือกเลย ขนาดของ resample = n เท่าตัวอย่างเดิม
- คำนวณสถิติ (เช่น mean, median) จากทุก resample ทำซ้ำหลายพันครั้ง → ได้การแจกแจงของสถิตินั้น ใช้หา standard error (SD ของค่าประมาณ) และ confidence interval
- ค่าเฉลี่ยตัวอย่าง = 6 · resample ตัวอย่าง {4, 4, 8, 10, 10} มี mean 7.2 และ median 8 · จำนวน resample ที่เรียงลำดับได้ = 5⁵ = 3,125
- ต่างจาก Monte Carlo ที่ผู้วิเคราะห์ระบุการแจกแจงของ risk factor · ในการจำลองมูลค่า claim ด้วย bootstrap ขั้นตอนเหมือน Monte Carlo เกือบทั้งหมด ต่างแค่ที่มาของตัวแปรสุ่ม (สุ่มจากราคาที่เปลี่ยนในอดีต)
- ทำง่าย ไม่ต้องสมมติรูปการแจกแจงประชากร และประเมินสถิติที่ไม่มีสูตรได้ (เช่น median) จึงให้การประมาณที่ดีในหลายกรณี
- ได้ค่าประมาณทางสถิติ ไม่ใช่คำตอบแน่นอน · ถ้าตัวอย่างเดิมไม่สะท้อนประชากร (เช่น ไม่มีช่วงวิกฤต) ผลก็พลาดตามไปด้วย · ไม่สร้างเหตุการณ์ที่ไม่เคยอยู่ในข้อมูล
- โอกาสที่ค่าหนึ่งไม่ถูกเลือกเลยใน n ครั้ง = (1 − 1/n)ⁿ → 0.328 เมื่อ n = 5 และเข้าใกล้ 1/e ≈ 0.368 เมื่อ n ใหญ่ ดังนั้น ~63% ของค่าดั้งเดิมปรากฏอย่างน้อยหนึ่งครั้ง

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Bootstrap standard error | SE(θ̂) ≈ standard deviation of the B bootstrap estimates | The standard error is approximately the standard deviation of the B bootstrap estimates. |
| Chance an item is left out of one resample | (1 − 1/n)ⁿ → 1/e ≈ 0.368 | The chance that an item is never drawn is one minus one over n, to the power n. |
| Number of ordered resamples | nⁿ | There are n to the power n ordered resamples of size n. |

## กับดักข้อสอบ

- กับดักข้อสอบ: bootstrap สุ่มจาก “ตัวอย่าง” ไม่ใช่จาก “ประชากร” และต้องใส่คืนเสมอ
- กับดักข้อสอบ: ขนาดของ resample = ขนาดตัวอย่างเดิม (ไม่เล็กกว่า)
- กับดักข้อสอบ: bootstrap ไม่สร้างเหตุการณ์ที่ไม่เคยเกิดในข้อมูล (ต่างจาก Monte Carlo ที่กำหนดการแจกแจงได้)

## คำศัพท์

| English | ไทย |
|---|---|
| bootstrap | บูตสแตรป (สุ่มซ้ำจากตัวอย่าง) |
| resample | ตัวอย่างที่สุ่มซ้ำ |
| with replacement | แบบใส่คืน |
| empirical distribution | การแจกแจงเชิงประจักษ์ |
| sampling distribution | การแจกแจงของสถิติตัวอย่าง |
| representative | เป็นตัวแทนที่ดี |
| standard error | ค่าคลาดเคลื่อนมาตรฐาน |
| to mimic | เลียนแบบ |
