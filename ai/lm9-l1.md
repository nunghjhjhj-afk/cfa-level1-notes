# LM9-L1 · Introduction: Correlation, Independence, and Types of Tests

บทนำ: ทดสอบสหสัมพันธ์และความเป็นอิสระ รูปแบบสมมติฐาน และ parametric vs nonparametric

โมดูล: LM9 Parametric and Non-Parametric Tests of Independence

## เป้าหมายการเรียนรู้

อธิบายการทดสอบ parametric และ nonparametric ว่าสหสัมพันธ์ของประชากรเท่ากับศูนย์หรือไม่ และอธิบายการทดสอบความเป็นอิสระด้วยตาราง contingency

## สรุปเนื้อหา

- correlation บอกความแรงของความสัมพันธ์เชิงเส้นระหว่างสองตัวแปร การทดสอบนัยสำคัญช่วยตัดสินว่าความสัมพันธ์ที่เห็นเกิดจากโอกาส (chance) หรือเปล่า
- ถ้าสรุปได้ว่าไม่ใช่เรื่องบังเอิญ ค่อยเอาข้อมูลนี้ไปทำ regression หรือ machine learning ใน Learning Module ถัด ๆ ไป
- ส่วนแรกใช้ตัวแปรต่อเนื่อง ส่วนที่สองใช้ข้อมูลประเภทหมวดหมู่หรือข้อมูลนับ (categorical/discrete) ที่หา correlation ไม่ได้ จึงใช้ chi-square กับตาราง contingency
- (1) สองด้าน H₀: θ = θ₀ vs Hₐ: θ ≠ θ₀ · (2) ด้านขวา H₀: θ ≤ θ₀ vs Hₐ: θ > θ₀ · (3) ด้านซ้าย H₀: θ ≥ θ₀ vs Hₐ: θ < θ₀
- ตัวอย่างคือ t-test ของค่าเฉลี่ยหรือของสหสัมพันธ์ Pearson ที่ต้องสมมติว่าตัวแปรแจกแจงปกติ
- ใช้เมื่อข้อมูลไม่ตรงตามสมมติของการแจกแจง มี outlier ข้อมูลอยู่ในรูปอันดับ (ranks) หรือสมมติฐานไม่ได้เกี่ยวกับ parameter
- ถ้ามี n คู่ข้อมูล df = n − 2 ส่วน Spearman rank correlation คำนวณจากอันดับของแต่ละตัวแปรในตัวอย่างของมันเอง
- r = จำนวนหมวดของตัวแปรแรก c = จำนวนหมวดของตัวแปรที่สอง ในหน้านี้หนังสือพิมพ์ (c − 2) ซึ่งเป็นการพิมพ์ผิด สูตรถูกต้องคือ (c − 1) ตามหน้า 254

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Hypotheses (two-sided) | H₀: θ = θ₀  versus  Hₐ: θ ≠ θ₀ | H zero: theta equals theta zero, versus H a: theta does not equal theta zero. |
| Hypotheses (right-sided) | H₀: θ ≤ θ₀  versus  Hₐ: θ > θ₀ | H zero: theta is less than or equal to theta zero, versus H a: theta is greater than theta zero. |
| Hypotheses (left-sided) | H₀: θ ≥ θ₀  versus  Hₐ: θ < θ₀ | H zero: theta is greater than or equal to theta zero, versus H a: theta is less than theta zero. |
| Degrees of freedom of the correlation t-test | df = n − 2 | Degrees of freedom equal n minus two. |
| Degrees of freedom of the independence test | df = (r − 1)(c − 1) | Degrees of freedom equal r minus one times c minus one. |

## กับดักข้อสอบ

- กับดักข้อสอบ: df ของ correlation test คือ n − 2 (ไม่ใช่ n − 1) ส่วน df ของ independence test คือ (r − 1)(c − 1)
- กับดักข้อสอบ: หน้า 244 ของหนังสือพิมพ์ (r − 1)(c − 2) ซึ่งผิด ใช้ (c − 1) ตามหน้า 254 และเฉลยหน้า 262
- กับดักข้อสอบ: ข้อมูลหมวดหมู่ใช้ chi-square ไม่ใช่ correlation

## คำศัพท์

| English | ไทย |
|---|---|
| correlation | สหสัมพันธ์ |
| linear relationship | ความสัมพันธ์เชิงเส้น |
| parametric test | การทดสอบแบบมีพารามิเตอร์ |
| nonparametric test | การทดสอบแบบไม่มีพารามิเตอร์ |
| categorical data | ข้อมูลหมวดหมู่ |
| independent | เป็นอิสระต่อกัน |
| result from chance | เกิดจากโอกาส/บังเอิญ |
| degrees of freedom | องศาอิสระ |
