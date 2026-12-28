# LM6-L5 · Monte Carlo vs Bootstrap: Practice & Review

เปรียบเทียบสองวิธี และโจทย์รวม LM6

โมดูล: LM6 Simulation Methods

## เป้าหมายการเรียนรู้

เปรียบเทียบ Monte Carlo กับ bootstrap และทบทวนโจทย์ทั้งบท

## สรุปเนื้อหา

- ทั้งสองวิธีใช้ขั้นตอนหลักเดียวกัน: ระบุปริมาณที่สนใจ → แบ่งเวลา → สร้างข้อมูลสุ่ม → คำนวณค่าและคิดลด → ทำซ้ำหลาย trial → เฉลี่ย ต่างกันที่ขั้นที่ 3
- Monte Carlo: สุ่มจากการแจกแจงที่ผู้วิเคราะห์กำหนด (parametric) · Bootstrap: สุ่มจาก empirical distribution ของข้อมูลจริงแบบใส่คืน (nonparametric)
- รู้หรือเชื่อรูปการแจกแจงของ risk factor → Monte Carlo · มีข้อมูลสังเกตและไม่อยากสมมติการแจกแจง → bootstrap · ทั้งสองไม่ให้คำตอบแน่นอน (statistical estimates)
- r_cc = ln(160/112) + ln(120/160) = 35.67% − 28.77% = 6.90% (HPR รวม = 120/112 − 1 = 7.14%)
- เพราะราคาติดลบไม่ได้ (ขอบล่าง 0) และเบ้ขวา ส่วนผลตอบแทน cc ใช้ normal ได้
- Monte Carlo (bootstrap ใช้ข้อมูลที่สังเกตได้)
- μ = 0.6%/เดือน, σ = 3.0%/เดือน, 12 เดือน → mean 7.2%, SD 10.39% · ตรวจสอบว่า SD ไม่ใช่ 36%
- r_cc = ln(P_T/P₀) · E(Y) = exp(μ + 0.5σ²) · SD ราย T ช่วง = σ√T · Δt = T/K · SE ≈ s/√trials

## สูตร

| ชื่อ | สูตร | อ่านว่า |
|---|---|---|
| Holding period return from r_cc | HPR = exp(r_cc) − 1 | The holding period return equals e to the power r minus one. |
| Lognormal mean | E(Y) = exp(μ + 0.5σ²) | The mean of Y equals e to the power mu plus one half sigma squared. |
| Standard error of a simulated mean | SE = s / √I | The standard error equals the standard deviation divided by the square root of the number of trials. |

## กับดักข้อสอบ

- กับดักข้อสอบ: อย่าสับสน r_cc (6.90%) กับ HPR (7.14%) — ตัวเลือกหลอกมักใช้ตัวเลขของอีกตัว
- กับดักข้อสอบ: โจทย์ถาม “ใครต้องระบุการแจกแจง” = Monte Carlo ไม่ใช่ bootstrap
- กับดักข้อสอบ: SE ลดตาม √trials ไม่ใช่ตามจำนวน trials

## คำศัพท์

| English | ไทย |
|---|---|
| parametric | อิงพารามิเตอร์/การแจกแจงที่กำหนด |
| nonparametric | ไม่ระบุรูปการแจกแจง |
| statistical estimate | ค่าประมาณทางสถิติ |
| exact result | ผลลัพธ์แน่นอน |
| trial | การทดลองหนึ่งรอบ |
| assumption | สมมติฐาน |
| insight | ความเข้าใจเชิงลึก |
| complement | ส่วนเสริม |
