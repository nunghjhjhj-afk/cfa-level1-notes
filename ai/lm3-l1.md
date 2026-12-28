# LM3-L1 · Mean, Median, Mode & Outliers

ค่ากลางและการจัดการค่าสุดโต่ง

โมดูล: LM3 Statistical Measures of Asset Returns

## เป้าหมายการเรียนรู้

คำนวณ ตีความ และประเมินค่ากลางและค่าตำแหน่ง เพื่อแก้โจทย์การลงทุน

## สรุปเนื้อหา

- ค่ากลาง (central tendency) บอกว่าข้อมูลกระจุกตัวอยู่ตรงไหน สำหรับผลตอบแทนคือการประเมิน “ผลตอบแทนที่คาดหวัง” จากตัวอย่างที่สังเกตได้ ส่วน measures of location กว้างกว่านั้น เช่น quartile และ percentile
- Arithmetic mean = ผลรวมหารจำนวนข้อมูล ใช้บ่อยที่สุด แต่ไวต่อค่าสุดโต่ง เพราะทุกค่ามีน้ำหนักเท่ากัน
- Median = ค่ากลางหลังเรียงข้อมูล n คี่ใช้ตำแหน่ง (n+1)/2 ส่วน n คู่เฉลี่ยตำแหน่ง n/2 กับ (n+2)/2 ไม่ถูกดึงด้วยค่าสุดโต่ง แต่ไม่ได้ใช้ขนาดของข้อมูลทุกตัว
- Mode = ค่าที่พบบ่อยที่สุด มีได้หลายค่า (unimodal / bimodal / trimodal) หรือไม่มีเลย ข้อมูลต่อเนื่องใช้ modal interval คือแท่งที่สูงสุดใน histogram (EAA: ช่วง 0.0–1.0% มี 555 จาก 1,258 วัน) และเป็นค่ากลางเดียวที่ใช้กับข้อมูลเชิงกลุ่ม (nominal) ได้
- เจอค่าสุดโต่ง: ตรวจก่อนว่าไม่ใช่ข้อมูลผิดพลาด แล้วเลือก 3 ทาง (1) ไม่ทำอะไร ถ้าข้อมูลถูกจริง (2) ตัดทิ้ง ได้ trimmed mean (3) แทนที่ด้วยค่าอื่น ได้ winsorized mean
- Trimmed mean 5% = ตัด 2.5% ล่างและ 2.5% บนทิ้ง แล้วเฉลี่ย 95% ที่เหลือ (จำนวนข้อมูลลดลง) ส่วน Winsorized mean 95% = แทนค่าต่ำสุด 2.5% ด้วยค่า percentile ที่ 2.5 และค่าสูงสุด 2.5% ด้วย percentile ที่ 97.5 (จำนวนข้อมูลเท่าเดิม)
- ตัวอย่าง EAA Equity Index 1,258 วัน: mean 0.035%, trimmed 0.048% (เหลือ 1,194 ค่า), winsorized 0.038% (ยัง 1,258 ค่า) ทั้งสองสูงกว่า mean ปกติ แสดงว่าในข้อมูลมีผลตอบแทนติดลบรุนแรงอยู่

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Sample mean (1) | X̄ = ΣXᵢ / n | X-bar equals the sum of X sub i, from i equals one to n, divided by n. |
| Median position, n odd | (n + 1) / 2 | The median sits in position n plus one, over two. |
| Median positions, n even | n/2 and (n + 2)/2 | Average the values in positions n over two, and n plus two, over two. |

## กับดักข้อสอบ

- ข้อผิดพลาดในหนังสือ: Exhibit 7 (หน้า 97) พิมพ์ชื่อว่า “S&P 50 Index” แต่โจทย์เขียน S&P 500 ใช้ 500
- ข้อผิดพลาดในหนังสือ: หน้า 99 harmonic mean หนังสือได้ 2.9442% (ปัดตัวส่วนเป็น 9.714) ค่าละเอียด ≈ 2.9431% ตัวเลือก A ยังถูกเหมือนเดิม
- เนื้อหาที่ไฟล์ไม่มี: นิยาม weighted / geometric / harmonic mean ไม่มีในไฟล์ (เห็นเฉพาะในเฉลยหน้า 99 และ 110) ดูสรุปที่ LM1 ช่วง 3

## คำศัพท์

| English | ไทย |
|---|---|
| central tendency | แนวโน้มสู่ค่ากลาง |
| arithmetic mean | ค่าเฉลี่ยเลขคณิต |
| outlier | ค่าสุดโต่ง |
| median | มัธยฐาน |
| mode | ฐานนิยม |
| trimmed mean | ค่าเฉลี่ยตัดปลาย |
| winsorized mean | ค่าเฉลี่ยแบบ winsorize |
| ascending / descending order | เรียงน้อย→มาก / มาก→น้อย |
| nominal (categorical) data | ข้อมูลเชิงกลุ่ม |
| mathematically tractable | จัดการทางคณิตศาสตร์ได้ง่าย |
