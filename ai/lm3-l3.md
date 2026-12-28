# LM3-L3 · Range, MAD, Variance & SD

ความกระจายของข้อมูล: range, MAD, variance, SD

โมดูล: LM3 Statistical Measures of Asset Returns

## เป้าหมายการเรียนรู้

คำนวณ ตีความ และประเมินมาตรวัดการกระจายตัวของผลตอบแทน

## สรุปเนื้อหา

- Dispersion = ความแปรผันรอบค่ากลาง ถ้า mean บอก “รางวัล” dispersion บอก “ความเสี่ยงและความไม่แน่นอน” กลุ่มนี้เป็น absolute dispersion คือไม่เทียบกับเกณฑ์ใดๆ
- Range = ค่าสูงสุด − ค่าต่ำสุด คำนวณง่าย แต่ใช้ข้อมูลเพียง 2 ค่า ไวต่อ outlier และบอกรูปทรงของการแจกแจงไม่ได้
- ส่วนเบี่ยงเบนรอบค่าเฉลี่ยรวมกันได้ 0 เสมอ จึงต้องใช้ค่าสัมบูรณ์ (MAD) หรือยกกำลังสอง (variance) MAD ใช้ทุกค่า ดีกว่า range แต่จัดการทางคณิตศาสตร์ยากกว่า variance
- Sample variance หารด้วย n − 1 (degrees of freedom): เมื่อใช้ข้อมูลหา mean แล้ว เหลือข้อมูลอิสระ n − 1 ค่า การหาร n−1 ทำให้ตัวประมาณมีคุณสมบัติทางสถิติดีขึ้น
- SD = รากที่สองของ variance อยู่ในหน่วยเดียวกับข้อมูล (variance เป็นหน่วยยกกำลังสอง) ปกติรายงาน mean คู่กับ SD และถ้าเป็นอนุกรมเวลาของร้อยละการเปลี่ยนแปลง ควรรายงาน geometric mean ด้วย
- MSCI World ปีที่ 6–10: mean 16.40%, MAD = 50.98/5 = 10.20% | กองทุน ABC / XYZ / PQR มี MAD 14.4% / 9.8% / 8.8% → ABC กระจายสูงสุด
- ความกระจายสูง → ช่องว่างระหว่าง arithmetic mean กับ geometric mean กว้างขึ้น: Portfolio A (AM 3%, GM 2.85%, SD 4%) และ B (AM 3%, SD 6%) → GM ของ B ต่ำกว่า 2.85%

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Range (2) | Range = Max − Min | Range equals the maximum value minus the minimum value. |
| MAD (3) | MAD = Σ\|Xᵢ − X̄\| / n | MAD equals the sum of the absolute value of X sub i minus X-bar, divided by n. |
| Sample variance (4) | s² = Σ(Xᵢ − X̄)² / (n − 1) | s squared equals the sum of X sub i minus X-bar, all squared, divided by n minus one. |
| Sample SD (5) | s = √[ Σ(Xᵢ − X̄)² / (n − 1) ] | s equals the square root of the sum of squared deviations, divided by n minus one. |

## กับดักข้อสอบ

- กับดักข้อสอบ: MAD หารด้วย n แต่ sample variance / SD หารด้วย n − 1 โจทย์มักวางกับดักที่ตรงนี้
- กับดักข้อสอบ: หน่วยของ variance เป็น percent² ไม่ใช่ percent ถ้าโจทย์ถามเป็นหน่วยเดียวกับผลตอบแทน ให้ตอบ SD

## คำศัพท์

| English | ไทย |
|---|---|
| dispersion | การกระจายตัว |
| absolute dispersion | การกระจายสัมบูรณ์ |
| range | พิสัย |
| mean absolute deviation (MAD) | ส่วนเบี่ยงเบนสัมบูรณ์เฉลี่ย |
| variance | ความแปรปรวน |
| standard deviation | ส่วนเบี่ยงเบนมาตรฐาน |
| deviation from the mean | ส่วนเบี่ยงเบนจากค่าเฉลี่ย |
| degrees of freedom | องศาอิสระ |
| cancel out | หักล้างกัน |
