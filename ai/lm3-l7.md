# LM3-L7 · Choosing the Right Statistic

สรุปทั้ง module: เลือกสถิติให้ตรงโจทย์ และตัวอย่าง Exhibit

โมดูล: LM3 Statistical Measures of Asset Returns

## เป้าหมายการเรียนรู้

เลือกและตีความสถิติให้ตรงกับคำถามการลงทุน และอ่าน Exhibit ที่ใช้ชุดสถิติหลายตัวพร้อมกัน

## สรุปเนื้อหา

- Mean, median, mode บอกว่าข้อมูลกระจุกที่ไหน Quantile บอกตำแหน่ง Range/MAD/variance/SD/target semideviation/CV บอกความกระจายหรือความเสี่ยง Skewness บอกความไม่สมมาตร Kurtosis บอกน้ำหนักหาง
- Mean และ variance อาจอธิบายผลตอบแทนไม่พอ เพราะเมื่อยกกำลังสองแล้วไม่รู้ว่าค่าเบี่ยงเบนใหญ่เป็นบวกหรือลบ จึงต้องดู skewness และ kurtosis เพิ่ม
- การอ่าน Exhibit หลายสถิติพร้อมกัน: คำนวณ CV จาก SD/mean, ดูเครื่องหมาย skewness, เทียบ excess kurtosis กับ 0 (หน้า 116 ใช้รูปแบบนี้)
- สรุปย่อของหัวข้อ 5 (รายละเอียดอยู่ในช่วงที่ 8): correlation coefficient = covariance หารด้วยผลคูณ SD สองตัว; บวก = เคลื่อนไหวไปทางเดียวกัน, ลบ = สวนทาง; correlation ไม่ได้แปลว่า causation; ปัญหาที่พบคือ outlier และ spurious correlation

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| CV from an exhibit | CV = √variance / mean | CV equals the square root of the variance, divided by the mean. |
| Excess kurtosis rule | K_E > 0 fat-tailed · K_E = 0 normal · K_E < 0 thin-tailed | Positive excess kurtosis means fat-tailed. |

## กับดักข้อสอบ

- ดูรายละเอียดเรื่อง covariance, scatter plot, spurious correlation และ Anscombe ในช่วงที่ 8 (Correlation)
- กับดักข้อสอบ: โจทย์ Exhibit ถามคำศัพท์ + ตัวเลขพร้อมกัน เช่น “positively skewed” ต้องรู้ทั้งเครื่องหมาย และ “fat-tailed” ต้องเทียบ excess kurtosis กับ 0

## คำศัพท์

| English | ไทย |
|---|---|
| asymmetric | ไม่สมมาตร |
| probabilistic statement | ข้อความเชิงความน่าจะเป็น |
| mean–variance model | แบบจำลอง mean–variance |
| to describe / to characterize | อธิบายลักษณะ |
| association vs causation | ความสัมพันธ์ vs เหตุและผล |
| spurious correlation | สหสัมพันธ์ลวง |
| to evaluate / to interpret | ประเมิน / ตีความ |
| investment problem | โจทย์การลงทุน |
