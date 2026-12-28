# LM8-L6 · Parametric Versus Nonparametric Tests and Practice Problems

การทดสอบ parametric vs nonparametric และสรุปข้อสอบท้ายบท

โมดูล: LM8 Hypothesis Testing

## เป้าหมายการเรียนรู้

เปรียบเทียบ parametric/nonparametric และอธิบายสถานการณ์ที่แต่ละแบบเหมาะสม

## สรุปเนื้อหา

- ตัวอย่างพารามิเตอร์คือ mean และ variance ของการแจกแจงปกติ การทดสอบทั้งหมดที่ผ่านมา (t, z, χ², F) เป็น parametric
- ใช้ได้เมื่อสมมติฐานของ parametric ไม่เป็นจริง หรือสิ่งที่สนใจไม่ใช่พารามิเตอร์
- ค่าเฉลี่ยเดี่ยว (t/z) → Wilcoxon signed-rank test · ผลต่างค่าเฉลี่ย (t) → Mann–Whitney U test (Wilcoxon rank sum) · ผลต่างรายคู่ (t) → Wilcoxon signed-rank test หรือ sign test
- (1) ข้อมูลไม่เป็นไปตามสมมติการแจกแจง (2) มีค่าสุดโต่ง (outliers) (3) ข้อมูลเป็นอันดับ/ordinal (4) สมมติฐานไม่เกี่ยวกับพารามิเตอร์
- ต้องดูตารางพิเศษหาจุดปฏิเสธในตัวอย่างเล็ก และตีความ H₀ เป็นเรื่องของ rank หรือ sign; ตัวอย่าง: ทดสอบมัธยฐานแทนค่าเฉลี่ยเมื่อมี outlier
- runs test ใช้ทดสอบว่าลำดับเป็นแบบสุ่มหรือไม่ (เช่นทฤษฎี random walk ของราคาหุ้น) และมีวิธีทดสอบว่าตัวอย่างมาจากการแจกแจงใดหรือไม่
- เพื่อดูว่าข้อสรุปไวต่อสมมติฐานแค่ไหน แต่ถ้าสมมติของ parametric เป็นจริง ให้ใช้ parametric เพราะมี power สูงกว่า
- pooled estimator → ผลต่างค่าเฉลี่ยสองประชากรปกติ ความแปรปรวนไม่ทราบแต่เท่ากัน · ตัวอย่างไม่อิสระ → paired comparisons · variance เดียว → χ² · สองความแปรปรวน → F · ข้อมูลอันดับ → nonparametric
- ตัวอย่างเล็กและไม่ปกติ → ใช้ nonparametric เท่านั้น เช่น Mann–Whitney U test

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Parametric alternatives (means) | t-test / z-test | The parametric tests of means are the t-test and the z-test. |
| Nonparametric alternatives | Wilcoxon signed-rank · Mann–Whitney U · Sign test | The nonparametric alternatives include the Wilcoxon signed-rank test, the Mann-Whitney U test, and the sign test. |
| Power comparison | parametric power > nonparametric power (when assumptions hold) | When the assumptions hold, the parametric test has more power. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ข้อมูลอันดับหรือตัวอย่างเล็กที่ไม่ปกติ → nonparametric เท่านั้น
- กับดักข้อสอบ: ถ้าสมมติของ parametric เป็นจริง ให้ใช้ parametric (power สูงกว่า)
- กับดักข้อสอบ: เตรียมจับคู่ Wilcoxon signed-rank (ค่าเฉลี่ยเดี่ยว/รายคู่) กับ Mann–Whitney U (สองกลุ่มอิสระ)

## คำศัพท์

| English | ไทย |
|---|---|
| parametric test | การทดสอบแบบพาราเมตริก |
| nonparametric test | การทดสอบแบบนอนพาราเมตริก |
| rank | อันดับ |
| ordinal scale | มาตรวัดแบบอันดับ |
| outlier | ค่าสุดโต่ง |
| runs test | การทดสอบ runs (ความสุ่ม) |
| random walk | การเดินแบบสุ่ม |
| sign test | การทดสอบเครื่องหมาย |
