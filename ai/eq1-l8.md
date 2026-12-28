# EQ1-L8 · Orders: Execution, Validity and Clearing Instructions

คำสั่งซื้อขาย: market/limit/marketable limit, order book, making/taking a market, hidden/iceberg, day/GTC/IOC/on-close, stop order และ clearing instruction

โมดูล: EQ1 Market Organization and Structure

## เป้าหมายการเรียนรู้

เปรียบเทียบ execution, validity และ clearing instructions และเปรียบเทียบคำสั่ง market กับ limit

## สรุปเนื้อหา

- 3 กลุ่ม: execution · validity · clearing
- “What’s the market?” = best bid และ best offer
- คนมักเข้าใจผิดว่า limit ระบุราคาที่จะ trade
- trade-off: ความแน่นอนของการ trade vs ราคา
- adverse selection ของ limit order
- ศัพท์ในหนังสือ: makes a new market, makes market, behind the market
- Example 21
- ความเร็ว = ราคาที่แย่ลง
- traders เรียนรู้ hidden size ได้เมื่อ trade ไปแล้วเท่านั้น
- display size
- ดีกว่าที่จะไม่ trade ดีกว่า trade ที่ราคาขาดทุน
- algorithmic trading ส่ง IOC จำนวนมากเพื่อหา liquidity
- ซื้อ put option ถ้าต้องการรับประกันราคา
- จริยธรรมเชื่อมกับ Standard V(A)
- จำต่างกัน: limit = ราคาที่ยอมรับ · stop = เมื่อไรจึงมีผล
- give up the trade ให้ prime broker

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Market versus limit order | Market: best price available now · Limit: best price, never worse than the limit | A limit order never accepts a price worse than the limit. |
| Bid-ask spread | Spread = best offer − best bid | The spread is the best offer minus the best bid. |
| Limit buy relative to the market | Above best offer: marketable · Between bid and offer: makes new market · At bid: makes market · Below bid: behind the market | A buy limit above the best offer is marketable. |
| Stop trigger | Stop-sell: valid after trade ≤ stop · Stop-buy: valid after trade ≥ stop | A stop sell becomes valid after a trade at or below the stop price. |

## กับดักข้อสอบ

- กับดักข้อสอบ: limit order ไม่ได้ระบุราคาที่จะ trade แต่ระบุราคาที่แย่ที่สุดที่ยอมรับ ราคาที่ดีกว่าต้องรับ
- กับดักข้อสอบ: stop-loss ไม่รับประกันว่าจะขายที่ราคา stop เพราะกลายเป็น market order เมื่อเงื่อนไขเป็นจริง
- กับดักข้อสอบ: marketable limit order เป็นการ take market ไม่ใช่ make market

## คำศัพท์

| English | ไทย |
|---|---|
| bid-ask spread | ส่วนต่างราคาเสนอซื้อ-เสนอขาย |
| limit order | คำสั่งที่กำหนดราคา |
| marketable limit order | limit order ที่ trade ได้ทันที |
| standing limit order | limit order ที่รอจับคู่ |
| hidden order | คำสั่งซ่อน |
| iceberg order | คำสั่ง iceberg (แสดงบางส่วน) |
| good-till-cancelled | มีผลจนกว่าจะยกเลิก (GTC) |
| stop price | ราคาที่เริ่มให้คำสั่งมีผล |
