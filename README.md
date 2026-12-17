# In out King

ระบบลงเวลาเข้า-ออกงานของพนักงาน King Group (ประมาณ 10 สาขา) ใช้บนมือถือ ลงเวลาด้วย PIN + GPS + รูปถ่าย
เป็นส่วนหนึ่งของระบบ [King Portal](https://github.com/monai-web/king-portal) และซิงก์ผู้ใช้/สิทธิ์กับ King Group ACC

- หน้าใช้งาน: https://monai-web.github.io/in-out-king/ (GitHub Pages จากกิ่ง `main`)
- เวอร์ชันหน้าเว็บปัจจุบัน: v2.12
- ผู้ดูแล: โม (เจ้าของ) · เอกสารนี้เขียนเมื่อ 17 ธ.ค. 2569

> **ข้อควรระวัง:** repo นี้เป็น **สาธารณะ** ห้าม commit รหัสผ่าน PIN คีย์ ข้อมูลพนักงาน ค่าจ้าง รูปถ่าย
> หรือโค้ด backend (โค้ด backend อยู่ใน Apps Script ไม่อยู่ใน repo นี้)

## สถาปัตยกรรม

```
มือถือพนักงาน
   │  เปิดหน้า index.html (GitHub Pages, ไฟล์เดียว)
   │  POST JSON  { a: ชื่อ action, p: พารามิเตอร์, t: token, d: รหัสอุปกรณ์ }
   ▼
Google Apps Script Web App  (โปรเจค "In out King + King Portal Backend")
   │   รันด้วยสิทธิ์เจ้าของ · เข้าถึงได้แบบไม่ต้องล็อกอิน Google (ตรวจสิทธิ์เองด้วย PIN/token)
   ├──► Google Sheet "In out King DB"   (ฐานข้อมูล 13 แท็บ)
   ├──► Google Drive โฟลเดอร์ "InOutKing_Files" (รูปถ่ายตอนลงเวลา แยกสาขา/เดือน)
   └──► Google Sheet "King Group ACC" แท็บ "ผู้ใช้" (ซิงก์ผู้ใช้/สิทธิ์ เมื่อผู้จัดการเพิ่ม-แก้-ลบพนักงาน)

King Portal (repo monai-web/king-portal) ──► เรียก Web App ตัวเดียวกันนี้ (action boot / login / portal / verify)
```

จุดสำคัญ: **Web App ตัวเดียวใช้ร่วมกันทั้ง In out King และ King Portal** (และผูกกับชีต ACC)
ถ้า backend ล่ม หรือเปลี่ยน URL ระบบทั้งสองจะใช้ไม่ได้พร้อมกัน

URL ของ Web App ฝังอยู่ในตัวแปร `API_URL` ในไฟล์ `index.html` (และในโค้ดของ king-portal)

## ส่วนประกอบและ ID ที่เกี่ยวข้อง

| ส่วน | ที่อยู่ / ID |
|---|---|
| หน้าเว็บ | repo นี้ · ไฟล์ `index.html` (บรรทัดเดียว ย่อขนาดแล้ว ~112 KB) |
| Backend | Google Apps Script · Script ID `12KbpyJICsaUJdlI_Q0Rqqp0JEcnm-BRtzmVJO3Sr--xyz1IusxGfoLHF` · ชื่อโปรเจค "In out King + King Portal Backend" · ไฟล์ `รหัส.gs` (~1,080 บรรทัด), `index.html` (สำเนาหน้าเว็บที่เสิร์ฟผ่าน `doGet`), `appsscript.json` |
| ฐานข้อมูล | Google Sheet "In out King DB" · ID `198RpSgTRsMTPmOjTIcTonQhJTEt19WBVeeDU3eae1ZA` (ผูกกับสคริปต์แบบ container-bound) |
| รูปถ่าย | Drive โฟลเดอร์ `InOutKing_Files` (เก็บ ID ไว้ใน Script Properties ไม่ระบุที่นี่ เพราะเป็นรูปพนักงาน) |
| ซิงก์ผู้ใช้ | Google Sheet "King Group ACC" แท็บ "ผู้ใช้" (ID ฝังอยู่ใน backend ไม่ระบุที่นี่) |
| Timezone | Asia/Bangkok |

ID ข้างบนไม่ใช่รหัสผ่าน การเข้าถึงจริงถูกควบคุมด้วยสิทธิ์แชร์ของ Google ในบัญชีเจ้าของ

## แท็บในฐานข้อมูล (In out King DB)

| แท็บ | เก็บอะไร |
|---|---|
| `Branches` | สาขา พิกัด รัศมี อีเมลผู้จัดการ |
| `Employees` | พนักงาน (รหัส ชื่อ สาขา บทบาท กะ แฮช PIN รหัสอุปกรณ์ โควตาลา สถานะ `openIn` = รอบที่ยังไม่กดออก ฯลฯ) |
| `Logs_YYYY-MM` | บันทึกลงเวลารายเดือน (เข้า/ออก เวลา พิกัด ระยะห่าง รูป สาย OT ฯลฯ) |
| `Requests` | คำขอ: ลา (`LEAVE`), OT, แก้เวลา (`FIX`), ลืมกดออก (`MISS`), ลงเวลานอกรัศมี (`LOC`) พร้อมสถานะอนุมัติ |
| `Shifts` / `Overrides` | กะงาน / วันพิเศษที่เปลี่ยนเวลากะ |
| `Holidays` / `Positions` | วันหยุด / ตำแหน่งงาน |
| `Apps` / `AppAccess` | รายการแอปและสิทธิ์ที่แสดงใน King Portal |
| `EditLog` | บันทึกการแก้ชีตด้วยมือ (สร้างโดยทริกเกอร์ `onEdit`) |
| `Logs` (เก่า) | ชีตสำรองจากก่อนแยกรายเดือน |

⚠️ ชีตมีข้อมูลอ่อนไหว (ค่าจ้าง เบอร์/อีเมล แฮช PIN พิกัด GPS) ห้ามคัดลอกออกไปที่อื่น

## การทำงานหลัก (action ที่หน้าเว็บเรียก)

- ทุกคน: `boot` (รายชื่อสาขา/คนสำหรับหน้าล็อกอิน), `login`, `state`, `clock` (ลงเวลาเข้า/ออก), `forgotOut` (แจ้งเวลาออกย้อนหลัง), `hist` (ประวัติ), `req` (ยื่นคำขอ), `file` (ดูรูปของตัวเอง), `changePin`, `hols`, `portal`, `verify`
- ผู้จัดการ/บัญชี/เจ้าของ: `logs`, `pending`, `decided`, `decide` (อนุมัติ/ปฏิเสธ), `summary`, `emps`, `saveEmp`, `delEmp`, `member`, `accSave`, `branches`, `saveBranch`, `saveHol`, `logSave`, `shifts`, `saveShift`, `saveOverride`, `savePosition`, `assignShift`
- บัญชี/เจ้าของ: `appsAdmin`, `saveApp`, `saveAccess` · เจ้าของ: `dedupFix`
- บทบาท: `staff` < `manager` < `acc` < `owner`

กติกาลงเวลา: ต้องมี PIN ถูกต้อง + รูปถ่าย + อยู่ในรัศมีสาขา (ถ้าอยู่นอกรัศมีต้องใส่เหตุผลและส่งผู้จัดการอนุมัติ) รองรับลงเวลาออฟไลน์ย้อนหลังไม่เกิน 3 วัน

## ความปลอดภัย (สรุป ไม่มีค่าลับในที่นี้)

- PIN เก็บเป็นแฮช SHA-256 ผสมค่าลับของระบบ (เก็บใน Script Properties ของ Apps Script)
- token ลงชื่อด้วย HMAC ผูกกับอุปกรณ์และ PIN ปัจจุบัน อายุ 30 วัน
- กรอก PIN ผิด 5 ครั้ง ล็อก 15 นาที
- ตัวส่งออก CSV ป้องกัน formula injection

## วิธี deploy

**หน้าเว็บ (repo นี้)**
1. แก้ `index.html` แล้ว commit เข้ากิ่ง `main` GitHub Pages เผยแพร่เองภายในไม่กี่นาที (เบราว์เซอร์แคช ~10 นาที)
2. ทดสอบบนมือถือจริงก่อนแจ้งพนักงาน

**Backend (Apps Script)**
1. สำรองก่อนเสมอ: ทำสำเนาชีต "In out King DB" (ไฟล์ > สร้างสำเนา) และจดเวอร์ชันที่ใช้อยู่ตอนนี้
2. แก้โค้ดในตัวแก้ไข Apps Script ทดสอบกับสำเนา (ชีตสำเนา + web app ทดสอบ) ก่อน
3. ใช้งานจริง: การทำให้ใช้งานได้ > **จัดการการทำให้ใช้งานได้** > ไอคอนดินสอ > เวอร์ชัน = **เวอร์ชันใหม่** > ทำให้ใช้งานได้
   - **ห้ามสร้าง "การทำให้ใช้งานได้ใหม่"** เพราะ URL เปลี่ยน ทำให้ In out King และ King Portal ใช้ไม่ได้ทันที
4. ย้อนกลับ: ที่หน้าเดิม เลือกเวอร์ชันก่อนหน้าแล้วทำให้ใช้งานได้ (URL เดิมไม่เปลี่ยน)
5. เวอร์ชันที่ web app รันอยู่ ณ 17 ธ.ค. 2569: เวอร์ชัน 29
6. ห้ามแก้ backend ในช่วงลงเวลาหนาแน่น (ต้นกะของสาขา) และห้ามลงเวลาทดสอบในชีตจริง

ทริกเกอร์ที่มี: `dailyDigest` ทุกวัน 10:00 (อีเมลสรุปคำขอที่ค้างอนุมัติ), `onEdit` (บันทึก `EditLog`)

## ความเชื่อมกับระบบอื่น

- **King Portal** ([monai-web/king-portal](https://github.com/monai-web/king-portal)): ใช้ PIN และ backend เดียวกัน เรียก action `boot`, `login`, `portal` และ `verify` รายการแอปมาจากแท็บ `Apps` / `AppAccess`
- **King Group ACC**: เมื่อเพิ่ม/แก้/ลบพนักงานใน In out King (`saveEmp`, `delEmp`, `accSave`) backend จะซิงก์บทบาท ชื่อ รหัสร้าน และสถานะใช้งานไปที่แท็บ "ผู้ใช้" ของ ACC อัตโนมัติ
- **King Group Control Center**: อยู่ในรายการแอปของพอร์ทัล แยกโปรเจคจากนี้

## เอกสารโปรเจค

แผนงาน สถานะ และการวัดความเร็วอยู่ในโฟลเดอร์ทีมของเจ้าของ (ไม่อยู่ใน repo สาธารณะนี้)
