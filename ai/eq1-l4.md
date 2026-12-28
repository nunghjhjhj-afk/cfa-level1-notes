# EQ1-L4 · Contracts: Forwards, Futures, Swaps, Options and Insurance

สัญญา forward, futures (clearinghouse และ margin), swap, option, CFD, insurance และ CDS พร้อมตัวอย่างคำนวณ margin call ของ futures

โมดูล: EQ1 Market Organization and Structure

## เป้าหมายการเรียนรู้

อธิบายประเภทหลักของสัญญาที่ซื้อขายในตลาด พร้อมลักษณะเด่นและประเภทย่อย

## สรุปเนื้อหา

- underlying = สินทรัพย์อ้างอิง
- physical settlement vs cash settlement
- ดูที่สินทรัพย์อ้างอิง
- futurity = มูลค่าขึ้นกับเหตุการณ์ในอนาคต
- ตัวอย่าง 8
- ตัวอย่างอะโวคาโด: 15,000 กก. ราคาตก 10 เปโซ เสีย 150,000 เปโซถ้าไม่ hedge
- ตัวอย่าง 9
- จึงเกิด futures เพื่อแก้สองปัญหานี้
- buyer = ฝั่งรับมอบ · seller = ฝั่งส่งมอบ
- ทำให้หนี้สินสะสมไม่ใหญ่
- การเติมคือกลับไปที่ initial margin ไม่ใช่แค่ถึง maintenance
- ใช้แปลงกระแสเงินสดคงที่เป็นลอยตัว หรือกลับกัน
- ตัวอย่าง 12
- exercise call เมื่อราคาตลาดสูงกว่า strike · put เมื่อต่ำกว่า
- CDS ใช้ทั้ง hedge และเก็งกำไร

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Futures margin loss | Loss = price change × contract size × number of contracts | The loss is the price change times the contract size times the number of contracts. |
| Example 10 calculation | 3 × 1,000 × 10 = $30,000 · $77,630 − $30,000 = $47,630 < $57,500 → add $30,000 | The client must add thirty thousand dollars of margin. |
| Option exercise rule | Call: exercise if market price > strike · Put: exercise if market price < strike | Holders exercise a call when the market price is above the strike. |
| Forward versus futures | Futures = standardized forward + clearinghouse guarantee | A futures contract is a standardized forward guaranteed by a clearinghouse. |

## กับดักข้อสอบ

- กับดักข้อสอบ: forward มี counterparty risk และขาดสภาพคล่อง · futures ลดทั้งสองด้านด้วย clearinghouse และความเป็นมาตรฐาน (ข้อ 13–14)
- กับดักข้อสอบ: margin call เติมกลับไปเท่า initial margin ไม่ใช่ถึงแค่ maintenance
- กับดักข้อสอบ: option ให้สิทธิ์ไม่ใช่ข้อผูกพันแก่ผู้ถือ แต่ผู้ขาย (writer) ต้องปฏิบัติตามถ้าถูกใช้สิทธิ · ทำเครื่องหมายว่า call/put ใช้สิทธิตามเงื่อนไข strike ให้ถูก

## คำศัพท์

| English | ไทย |
|---|---|
| counterparty risk | ความเสี่ยงที่คู่สัญญาผิดนัด |
| clearinghouse | สำนักหักบัญชี |
| initial margin | หลักประกันเริ่มต้น |
| maintenance margin | หลักประกันขั้นต่ำที่ต้องรักษา |
| strike price | ราคาใช้สิทธิ |
| option premium | เบี้ยออปชัน |
| credit default swap | สัญญาแลกเปลี่ยนความเสี่ยงผิดนัดชำระหนี้ (CDS) |
| writer | ผู้ขายออปชัน |
