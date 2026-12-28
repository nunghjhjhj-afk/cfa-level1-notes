# LM3-L5 · Skewness

ความเบ้ของการแจกแจงผลตอบแทน

โมดูล: LM3 Statistical Measures of Asset Returns

## เป้าหมายการเรียนรู้

ตีความความเบ้ของผลตอบแทนและความสัมพันธ์ของ mean–median–mode

## สรุปเนื้อหา

- Normal distribution สมมาตรรูประฆัง mean = median = mode และอธิบายได้ครบด้วย 2 พารามิเตอร์คือ mean กับ variance
- Positive skew: ขาดทุนเล็กๆ บ่อย แต่กำไรมหาศาลน้อยครั้ง หางยาวทางขวา; Negative skew: กำไรเล็กๆ บ่อย แต่ขาดทุนรุนแรงน้อยครั้ง หางยาวทางซ้าย
- ลำดับค่ากลาง (unimodal ต่อเนื่อง): positive skew → mode < median < mean; negative skew → mean < median < mode นักลงทุนมักชอบ positive skew เพราะขาลงจำกัด แต่ขาขึ้นแทบไม่จำกัด
- Sample skewness ≈ ค่าเฉลี่ยของส่วนเบี่ยงเบนยกกำลังสาม หารด้วย s³ (เมื่อ n ≥ 100) การยกกำลังสามรักษาเครื่องหมายไว้ และหารด้วย s³ ทำให้ไร้สเกล ค่า > 0 เบ้ขวา, < 0 เบ้ซ้าย, = 0 สมมาตร
- EAA Equity Index (Example 6): mean 0.0347%, SD 0.8341%, skewness −0.4260 → เบ้ซ้าย และ mode > mean เพราะผลตอบแทนบวกถูกชดเชยด้วยค่าติดลบสุดโต่ง
- ปริมาณซื้อขายรายวันของหุ้น: skewness = 2.1090 (เบ้ขวา) เพราะปริมาณติดลบไม่ได้ (ถูกตัดที่ศูนย์) และบางวันมีข่าวเฉพาะบริษัททำให้ซื้อขายสูงผิดปกติ

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Sample skewness (8) | Skewness ≈ (1/n) · Σ(Xᵢ − X̄)³ / s³ | Skewness is approximately one over n, times the sum of X sub i minus X-bar, cubed, divided by s cubed. |
| Order of averages, positive skew | mode < median < mean | In positive skew, the mode is less than the median, which is less than the mean. |
| Order of averages, negative skew | mean < median < mode | In negative skew, the mean is less than the median, which is less than the mode. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ทิศของ skew ตามทิศของ “หางยาว” ไม่ใช่ตำแหน่งที่ข้อมูลกระจุก: หางขวา = positive skew
- กับดักข้อสอบ: ลำดับ mean/median/mode เป็นกฎของ unimodal ต่อเนื่อง ไม่ใช่กฎตายตัวทุกกรณี

## คำศัพท์

| English | ไทย |
|---|---|
| skewed (adj.) / skewness (n.) | เบ้ / ความเบ้ |
| symmetrical | สมมาตร |
| tail | หาง |
| extreme gains / losses | กำไร/ขาดทุนสุดโต่ง |
| truncated at zero | ถูกตัดที่ศูนย์ |
| to preserve the sign | รักษาเครื่องหมายไว้ |
| free of scale | ไม่ขึ้นกับสเกล |
| offset | ชดเชย/หักล้าง |
