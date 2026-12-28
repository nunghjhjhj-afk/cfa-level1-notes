# LM3-L6 · Kurtosis & Fat Tails

Kurtosis, excess kurtosis และการแจกแจงหางอ้วน

โมดูล: LM3 Statistical Measures of Asset Returns

## เป้าหมายการเรียนรู้

ตีความ kurtosis เพื่อประเมินโอกาสเกิดผลตอบแทนสุดโต่ง

## สรุปเนื้อหา

- Kurtosis วัดน้ำหนักรวมของ “หาง” ทั้งสองข้างเทียบกับส่วนที่เหลือ: fatter than normal = leptokurtic (fat-tailed), thinner = platykurtic (thin-tailed), เทียบเท่า normal = mesokurtic
- Normal มี kurtosis = 3 ดังนั้น excess kurtosis = kurtosis − 3: normal = 0, fat-tailed > 0, thin-tailed < 0 โปรแกรมสถิติหลายตัวรายงาน excess kurtosis โดยเรียกสั้นๆ ว่า “kurtosis”
- Fat-tailed ที่ mean, SD และ skewness เท่ากับ normal จะมีค่าใกล้ mean มากกว่า มีค่าที่หางมากกว่า และมีค่าในช่วงระหว่างกลางกับหางน้อยกว่า
- ความเสี่ยงของแบบจำลอง: ผลตอบแทนหุ้นส่วนใหญ่เป็น fat-tailed ถ้าใช้แบบจำลองที่ไม่คิดเรื่องนี้ จะประเมินโอกาสเกิดผลดีมากหรือแย่มากต่ำเกินไป
- EAA index: excess kurtosis 3.7962 → fat-tailed | ปริมาณซื้อขายรายวันของหุ้น: skewness 2.1090 และ excess kurtosis 5.2151 | ตัวอย่างสุ่ม 252 หุ้น: skewness 0.704, excess kurtosis 0.503 → เบ้ขวาและหางอ้วน

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Sample excess kurtosis (9) | K_E ≈ [ (1/n) · Σ(Xᵢ − X̄)⁴ / s⁴ ] − 3 | K sub E is approximately, one over n, times the sum of X sub i minus X-bar to the fourth power, divided by s to the fourth, all minus three. |
| Excess kurtosis | K_E = kurtosis − 3 | Excess kurtosis equals kurtosis minus three. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ระวังคำว่า “kurtosis” ในหนังสือ: บางที่คือ kurtosis จริง (normal = 3) บางที่คือ excess kurtosis (normal = 0) ดูตัวเลขแล้วเทียบกับ 3 หรือ 0 ให้ถูกกรณี
- กับดักข้อสอบ: Fat-tailed ≠ SD สูง: Exhibit 18 ใช้ mean, SD, skewness เท่ากับ normal แต่หางหนากว่า

## คำศัพท์

| English | ไทย |
|---|---|
| kurtosis | เคอร์โทซิส (ความหนาของหาง) |
| leptokurtic / fat-tailed | หางอ้วน |
| platykurtic / thin-tailed | หางบาง |
| mesokurtic | หางเท่าแบบปกติ |
| excess kurtosis | kurtosis ส่วนเกิน (kurtosis − 3) |
| deviation from the mean | ส่วนเบี่ยงเบนจากค่าเฉลี่ย |
| to underestimate | ประเมินต่ำเกินไป |
| tail region | บริเวณหาง |
