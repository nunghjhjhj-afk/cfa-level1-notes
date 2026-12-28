# LM7-L5 · Sampling Issues in Practice & Review

ปัญหาการสุ่มในทางปฏิบัติ และโจทย์ทบทวน LM7

โมดูล: LM7 Estimation and Inference

## เป้าหมายการเรียนรู้

ประยุกต์แนวคิด sampling และ estimation กับข้อมูลการลงทุน รวมถึงข้อควรระวังของข้อมูลการเงิน

## สรุปเนื้อหา

- ข้อมูลการเงินมีปัญหาเฉพาะและแผนการสุ่มมักมีอคติ (bias) อย่างน้อยหนึ่งแบบ จึงต้องตรวจก่อนสรุปผล
- ถ้ารวมข้อมูลที่มาจากสภาพแวดล้อมต่างกัน (เช่น กลยุทธ์เสี่ยงสูงปีแรก ต่ำปีสอง) แล้วคำนวณสถิติเดียว ผลที่ได้อาจบิดเบือน — ตัวอย่าง Sharpe ratio รายปี 0.22 และ 0.22 เทียบ benchmark 0.21 แต่เมื่อรวมสองปีอาจให้ภาพต่างออกไป
- data mining = ทดลองหลายแบบแล้วรายงานเฉพาะที่ได้ผล · survivorship = ใช้เฉพาะบริษัท/กองทุนที่รอด ทำให้ผลตอบแทนดูดีเกินจริง · look-ahead = ใช้ข้อมูลที่ยังไม่รู้ ณ เวลานั้น · time-period = ผลขึ้นกับช่วงเวลาที่เลือก
- σ รายวัน 0.021261 × √250 = 0.3362 ≈ 33.6% ต่อปี · mean รายวัน 0.022572 ปรับเป็นรายปีด้วยการคูณ 250 (E(r) ขยายตาม T)
- sample variance หารด้วย n − 1 · sample SD = √s² · ใช้ในการคำนวณ SE ด้วย s
- simple random = โอกาสเท่ากัน · systematic = ทุกตัวที่ k · stratified = สุ่มจากทุก stratum · cluster = สุ่มบาง cluster · convenience/judgmental = non-probability
- SE ของ x̄ = s/√n (สูตร) · SE ของ median หรือ estimator ซับซ้อน = bootstrap · ทั้งสองลดลงเมื่อ n มากขึ้น
- (1) ตัวอย่างเป็นตัวแทนไหม (2) ใช้วิธี probability หรือไม่ (3) n ใหญ่พอสำหรับ CLT ไหม (4) ใช้ SE ที่เหมาะกับสถิติ (5) ระวัง bias

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Annualize volatility | σ_annual = σ_daily √T | Annual volatility equals daily volatility times the square root of the number of days. |
| Sample variance | s² = Σ (xᵢ − x̄)² / (n − 1) | S squared equals the sum of squared deviations, divided by n minus one. |
| Standard error of the mean | SE = s / √n | The standard error equals s over the square root of n. |

## กับดักข้อสอบ

- กับดักข้อสอบ: n − 1 สำหรับ sample variance และถอดรากเมื่อถาม SD หรือ SE
- กับดักข้อสอบ: annualize σ ด้วย √T ไม่ใช่ T
- กับดักข้อสอบ: อคติ survivorship ทำให้ผลตอบแทนสูงเกินจริง ไม่ใช่ต่ำเกินจริง

## คำศัพท์

| English | ไทย |
|---|---|
| bias | ความเอนเอียง |
| survivorship bias | อคติจากการเลือกเฉพาะผู้รอด |
| data mining | การขุดข้อมูลหาแบบที่ได้ผล |
| look-ahead bias | อคติจากการใช้ข้อมูลล่วงหน้า |
| volatility | ความผันผวน |
| annualize | ปรับเป็นรายปี |
| pooled | รวมกัน |
| pitfall | ข้อควรระวัง |
