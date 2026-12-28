# LM4-L3 · Conditional Expected Value & Variance

ค่าคาดหวังและความแปรปรวนแบบมีเงื่อนไข

โมดูล: LM4 Probability Trees and Conditional Expectations

## เป้าหมายการเรียนรู้

ใช้ conditional expected value ประเมินผลของข้อมูลใหม่ และใช้ total probability rule for expected value

## สรุปเนื้อหา

- E(X | S) = P(X₁|S)X₁ + P(X₂|S)X₂ + … + P(Xₙ|S)Xₙ ใช้ความน่าจะเป็นแบบมีเงื่อนไขเป็นน้ำหนัก
- E(X) = E(X|S₁)P(S₁) + E(X|S₂)P(S₂) + … + E(X|Sₙ)P(Sₙ) เมื่อ S₁…Sₙ ไม่ซ้อนกันและครบทุกกรณี ค่าคาดหวังแบบ unconditional คือค่าเฉลี่ยถ่วงน้ำหนักของค่าคาดหวังแบบ conditional
- ถ้าดอกเบี้ยลดลง: E(EPS | ลดลง) = 0.25(2.60) + 0.75(2.45) = USD2.4875 · ถ้าคงที่: E(EPS | คงที่) = 0.60(2.20) + 0.40(2.00) = USD2.12 · รวมแบบ unconditional: 2.4875(0.60) + 2.12(0.40) = USD2.34 ตรงกับ Example 1
- σ²(EPS | ลดลง) = 0.25(2.60 − 2.4875)² + 0.75(2.45 − 2.4875)² = 0.004219 · σ²(EPS | คงที่) = 0.60(2.20 − 2.12)² + 0.40(2.00 − 2.12)² = 0.0096 ใช้ประเมินความเสี่ยงในแต่ละสถานการณ์
- Y = 12.5 + 0.65X (ล้านดอลลาร์ ; X = จำนวนสาขา) ตัวคงที่ 12.5 = ต้นทุนคงที่ ส่วน 0.65 = ต้นทุนแปรผันต่อสาขา · 66 สาขา → 12.5 + 0.65(66) = USD55.4 ล้าน
- เติบโตสูง (0.80): 125 สาขา (0.50) → 93.75 ; 100 สาขา (0.50) → 77.50 → E = 85.625 · เติบโตต่ำ (0.20): 80 สาขา (0.85) → 64.50 ; 70 สาขา (0.15) → 58.00 → E = 63.525 · รวม 0.80(85.625) + 0.20(63.525) = USD81.205 ล้าน
- Scenario 1 (0.75): 0.90 ด้วย 0.45 และ 0.80 ด้วย 0.55 → E = USD0.845 · Scenario 2 (0.25): 0.50 ด้วย 0.85 และ 0.40 ด้วย 0.15 → E = USD0.485 · รวม 0.75(0.845) + 0.25(0.485) = USD0.755 ต่อ USD1 เงินต้น

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Conditional expected value | E(X \| S) = Σ P(Xᵢ \| S) Xᵢ | E of X given S equals the sum of P of X sub i given S, times X sub i. |
| Total probability rule for expected value | E(X) = Σ E(X \| Sᵢ) P(Sᵢ) | E of X equals the sum of E of X given S sub i, times P of S sub i. |
| Conditional variance | σ²(X \| S) = Σ P(Xᵢ \| S) [Xᵢ − E(X \| S)]² | Sigma squared of X given S equals the sum of P of X sub i given S, times X sub i minus E of X given S, all squared. |

## กับดักข้อสอบ

- กับดักข้อสอบ: ค่าคาดหวังแบบ unconditional ต้องตรงกันไม่ว่าคำนวณจากการแจกแจงตรงๆ หรือจากต้นไม้ (BankCorp: 2.34 ทั้งสองทาง) ใช้เป็นตัวตรวจคำตอบ
- กับดักข้อสอบ: ในต้นไม้หลายชั้น อย่าคูณ conditional expected value กับความน่าจะเป็นร่วมซ้ำ (ให้ใช้ P(S) ของ scenario เท่านั้น)
- ตัวเลขจาก OCR: Part 3 หน้า 138 อ่านเป็น 93.79 ตัวเลขที่ถูกต้องคือ 12.5 + 0.65(125) = 93.75

## คำศัพท์

| English | ไทย |
|---|---|
| conditional expected value | ค่าคาดหวังแบบมีเงื่อนไข |
| conditional variance | ความแปรปรวนแบบมีเงื่อนไข |
| scenario | สถานการณ์ |
| revise | ปรับ / แก้ไข |
| fixed cost / variable cost | ต้นทุนคงที่ / ต้นทุนแปรผัน |
| operating costs | ต้นทุนการดำเนินงาน |
| recovery | การได้เงินคืน (จากหนี้ที่ผิดนัด) |
| terminal box | กล่องปลายสุดของต้นไม้ |
