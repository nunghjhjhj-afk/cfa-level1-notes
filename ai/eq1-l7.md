# EQ1-L7 · Positions, Short Selling and Leveraged Positions

ตำแหน่ง long/short, การขายชอร์ต (rebate rate, on special), leverage ratio, ผลตอบแทนจากการซื้อด้วย margin และราคาที่โดน margin call

โมดูล: EQ1 Market Organization and Structure

## เป้าหมายการเรียนรู้

เปรียบเทียบตำแหน่งที่ลงทุนได้ และคำนวณ leverage ratio, ผลตอบแทนจากการซื้อด้วย margin และราคาที่เกิด margin call

## สรุปเนื้อหา

- long = ถือครอง · short = ขายสิ่งที่ไม่ได้เป็นเจ้าของ
- ถ้าความเสี่ยงสัมพันธ์ในทางตรงข้าม จะ hedge ด้วย long
- long = holder · short = writer
- จำตาราง Exhibit 1 ให้ได้
- สมมาตรของคู่สกุลเงิน
- buy to close = cover
- ตัวอย่าง: short Yahoo! 100 หุ้นที่ $20 ขาดทุน $148,000 จากเงินตั้งต้น $2,000
- payments-in-lieu อาจถูกเก็บภาษีต่างจากเงินปันผลจริง
- rebate rate ต่ำ = ยืมยาก ค่าธรรมเนียมแฝงสูง
- ตัวอย่าง 18
- brokers มักเรียกสูงกว่าขั้นต่ำของทางการ
- 1 ÷ 0.40 = 2.5
- return on equity = leverage × price return (โดยประมาณ)
- ขาดทุนมากกว่า −62.5% เพราะดอกเบี้ย (600) และค่าคอมมิชชัน
- สำหรับ short ก็มี margin requirement เช่นกัน
- สมการ: (8 + P − 20) / P = 0.25 → P = 16

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Maximum leverage ratio | Leverage ratio = position value ÷ equity · Max = 1 ÷ minimum margin requirement | The maximum leverage ratio is one divided by the margin requirement. |
| Return on a margin purchase | (Remaining equity − initial investment) ÷ initial investment | Return is remaining equity minus initial investment, over initial investment. |
| Example 19 result | Initial investment $8,010 → remaining equity $2,490 → return = (2,490 − 8,010) ÷ 8,010 = −68.9% | The return on the leveraged purchase is minus sixty eight point nine percent. |
| Margin call price (long) | Equity per share = P₀(1 − m) + (P − P₀) · Call when equity ÷ P < maintenance margin | Solve equity over price equal to the maintenance margin. |

## กับดักข้อสอบ

- กับดักข้อสอบ: leverage ratio สูงสุด = 1 ÷ margin ไม่ใช่ margin เอง และผลตอบแทนจริงต่ำกว่า leverage × ราคาเพราะดอกเบี้ยและค่าคอมมิชชัน
- กับดักข้อสอบ: ในการคำนวณเงินตั้งต้นต้องรวมค่าคอมมิชชันซื้อ ($8,000 + $10 = $8,010)
- กับดักข้อสอบ: long put มี short exposure ต่อสินทรัพย์อ้างอิง อย่าเข้าใจผิดว่าเป็น long

## คำศัพท์

| English | ไทย |
|---|---|
| long position | สถานะซื้อ (ถือครอง) |
| short position | สถานะขาย (ชอร์ต) |
| cover | ซื้อคืนเพื่อปิดสถานะชอร์ต |
| rebate rate | อัตราคืนดอกเบี้ย (ชอร์ต) |
| on special | (หลักทรัพย์) ยืมยาก |
| margin call | การเรียกวางหลักประกันเพิ่ม |
| leverage ratio | อัตราทด |
| call money rate | อัตราดอกเบี้ยเงินกู้ margin |
