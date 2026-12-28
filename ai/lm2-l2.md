# LM2-L2 · Coupon Bonds and Yield to Maturity

พันธบัตรจ่ายดอกเบี้ย และ YTM

โมดูล: LM2 Time Value of Money in Finance

## เป้าหมายการเรียนรู้

คำนวณและตีความ PV ของตราสารหนี้และตราสารทุน (ช่วงนี้เน้นพันธบัตรที่จ่ายดอกเบี้ย)

## สรุปเนื้อหา

- กระแสเงินสด: คูปอง PMT ทุกงวด และ FV ในงวดสุดท้าย จึงมีเงินเข้ามาหลายก้อน
- PV = PMT/(1 + r) + PMT/(1 + r)² + … + (PMT + FV)/(1 + r)^N คิดลดทุกก้อนด้วยอัตราเดียวกัน คือ YTM และใน Excel ใช้ PV(rate, nper, PMT, FV)
- Example 2: พันธบัตรกรีซ 7 ปี คูปอง 2% ต่อปี ออกเมื่อ YTM 2% จึงขายที่ EUR100 ต่อเงินต้น 100 ก้อนสุดท้ายคือ 102 มี PV = 102/(1.02)^7 = EUR88.80
- ผ่านไป 2 ปี เงินเฟ้อยูโรโซนพุ่ง ราคาตกเป็น EUR93.091 ใช้ RATE(5, 2, −93.091, 100) ได้ YTM = 3.532% ผู้ถือคูปองตายตัวขาดทุนจากราคา เมื่อตลาดต้องการผลตอบแทนสูงขึ้น
- พันธบัตรอินเดีย 20 ปี คูปอง 6.70% จ่ายครึ่งปี: PMT = 3.35 ต่องวด r = 3.35% ต่องวด N = 40 ได้ราคา 100 ตอนออก เพราะคูปองเท่ากับ YTM
- r ต่องวด = 3.85% N = 40 PMT = 3.35 → PV(0.0385, 40, 3.35, 100) = INR89.88 พันธบัตรจ่ายคูปองก็ตอบสนองต่อดอกเบี้ยแบบสวนทางเช่นกัน
- ถ้าคิดเงินต้นก้อนเดียวของตัวอย่าง 1 แบบครึ่งปี: 100/(1.0335)^40 = INR26.77 ต่ำกว่า 27.33 ที่คิดรายปี เพราะ 1/(1 + r)^t > 1/(1 + r/2)^2t เมื่อ r > 0
- พันธบัตรที่ราคาสูงกว่า par จะค่อยๆ ลดลงจนเท่ากับ FV ตอนครบกำหนด (amortize) ส่วนพันธบัตรส่วนลดจะเพิ่มขึ้น (accrete)

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Coupon bond price (6) | PV = Σ PMT/(1+r)^t + FV/(1+r)^N | P V equals the sum of each payment divided by one plus r to the power t, plus F V divided by one plus r to the power N. |
| Periodic coupon | PMT = (coupon rate × FV) / m | P M T equals the coupon rate times F V, divided by m, the number of payments per year. |
| Periodic rate and periods | r = YTM / m ; N = m × years | r equals the YTM divided by m, and N equals m times the number of years. |

## กับดักข้อสอบ

- พันธบัตรจ่ายครึ่งปี: หาร YTM และคูปองด้วย 2 และคูณจำนวนปีด้วย 2 ข้อผิดที่พบบ่อยคือใช้ r รายปีกับ N ครึ่งปี (หรือกลับกัน)
- ข้อผิดพลาดที่ข้อสอบชอบ: ใช้อัตราคูปองเป็นอัตราคิดลด ต้องใช้ YTM เสมอ คูปองใช้คำนวณ PMT เท่านั้น
- Premium bond ราคาลดลง (amortize) ส่วน discount bond ราคาเพิ่มขึ้น (accrete) เมื่อ YTM คงที่

## คำศัพท์

| English | ไทย |
|---|---|
| coupon | ดอกเบี้ยพันธบัตรที่จ่ายเป็นงวด |
| coupon rate | อัตราคูปอง |
| par value | มูลค่าหน้าตั๋ว |
| yield to maturity (YTM) | อัตราผลตอบแทนจนครบกำหนด |
| premium bond | พันธบัตรที่ราคาสูงกว่า par |
| capital loss | ขาดทุนจากราคา |
| issuance | การออกตราสาร |
| semiannual | ราย 6 เดือน (ปีละ 2 ครั้ง) |
