# รายการตรวจสอบและงานค้าง — Thanabunyapat Mini ERP
วันที่ตรวจ: 2026-11-28 (Asia/Bangkok)
ขอบเขต: development branch เท่านั้น; ห้ามแก้ main, ห้าม deploy หรือ migrate ฐานข้อมูลจริงก่อนผ่าน release gates

## สิ่งที่ตรวจจากโค้ดและเอกสาร
- `erp/extended.py`: Customer XLSX import มี mapping ภาษาไทย/อังกฤษ, รองรับข้อมูล legacy และจำกัดขนาด/จำนวนแถว; ยังไม่ได้ทดสอบกับไฟล์ลูกค้าจริงบนแอปที่ deploy อยู่
- `erp/customer_lookup.py`: ก่อนแก้ ค้นหาเฉพาะชื่อ/เลขผู้เสียภาษี แม้โมเดลเก็บ phone/external_code ได้; เพิ่มการค้นหา phone/external_code และ regression tests ใน `tests/test_customer_lookup.py` (commits 6703db3, 53378e3, 6a635ee) แต่ **ยังไม่มีหลักฐาน CI ผ่านสำหรับ HEAD**
- `erp/static/online/app.js`: มีฟอร์มนำเข้า XLSX, ปุ่มค้นหาลูกค้าฝั่ง server และปุ่มดูประวัติเก่ากว่า; ต้องตรวจสอบ UI จริง, กรณีลูกค้าจำนวนมากและแสดงข้อความผิดพลาดจาก import
- `erp/static/online/printer.js`: มี BLE ESC/POS และตั้งค่า printer profile; ยังไม่พิสูจน์กับเครื่องจริง
- `WORK_HANDOFF_2026-11-12.md` และ `RELEASE_GATES_2026-11-12.md`: ฟีเจอร์ใบวางบิล/ใบลดหนี้เป็นแบบร่าง; Render staging เดิมใช้สาขาเก่าและยังไม่มี backup/restore ที่ยืนยันแล้ว

## งานค้างที่ต้องปิดก่อนเปิดใช้จริง

| ความเร่งด่วน | ระบบ | ช่องว่าง / สิ่งที่ยังยืนยันไม่ได้ | เกณฑ์รับงาน |
| --- | --- | --- | --- |
| P0 | CI / safety | HEAD ล่าสุดยังไม่มีผล CI ที่ยืนยันว่าผ่านครบ | Ruff, migration test, PostgreSQL pytest, browser smoke ผ่านบน commit HEAD |
| P0 | Render/PostgreSQL | Staging ใช้สาขาเก่า ตามบันทึก 2026-11-12; Free DB หมดอายุ 2026-12-06 ตามบันทึก; สถานะสดยังไม่ตรวจ | ยืนยัน workspace/service/branch/DB ownership, สำรองเข้ารหัสและกู้คืนบน DB แยก, health ผ่านก่อน deploy |
| P0 | ข้อมูลลูกค้า | ยังไม่มีการรับรองว่ารับไฟล์ XLSX ลูกค้าที่ผู้ใช้นำเข้าจริงได้ครบ และไม่มีข้อมูลหาย | ทดสอบไฟล์จำลองโครงสร้างเดียวกับไฟล์จริง, row errors ชัดเจน, จำนวนก่อน-หลังตรง, ไม่เพิ่มซ้ำ/ไม่แก้ข้อมูลเดิม |
| P0 | บัญชีและภาษี | ใบกำกับ/ใบเสร็จและใบลดหนี้ยังไม่ผ่านการยืนยันข้อกำหนดกับผู้ทำบัญชี | workflow อนุมัติ เลขเอกสาร วันที่ VAT ยกเลิก/คืนเงิน และ audit ผ่านการตรวจทาน |
| P1 | POS บนมือถือ | ต้องทดสอบ customer select, ราคาพิเศษ, กระบวนการออกบิล, หน้า mobile UI กับอุปกรณ์จริง | ขายและดูหนี้/ประวัติได้ด้วยข้อมูลจำลอง ไม่มีบิลซ้ำ |
| P1 | 58mm / A4 | Fake BLE/browser test ไม่เท่าการต่อ printer จริง | ทดสอบ model/protocol, ไทย, ตัดคำ, QR, re-connect, duplicate printing บนอุปกรณ์จริง |
| P1 | Cost / profit | มีหลักฐานต้นทุนซื้อ แต่ยังไม่มี opening stock valuation / cost-at-sale/COGS | อนุมัตินโยบายต้นทุน, บันทึกต้นทุนขายอย่างตรวจสอบย้อนหลังได้, งบกำไรขั้นต้นทดสอบแล้ว |
| P1 | LINE OA | Webhook มี signature/dedup และใบสั่งซื้อร่าง; ยังไม่มี real LINE callback / auto route | ทดสอบรับข้อความจริง, ยืนยันคำสั่งซื้อก่อนตัดสต๊อก, ไม่มี duplicate, ตรวจความจุรถก่อนจัดส่ง |
| P2 | ลูกหนี้/รายงาน | Aging, วันครบกำหนด, export และกรองข้อมูลยังไม่ครบ | รายงานตรงยอด sale/payment, filter/export และแบ่งหน้าได้ |
| P2 | Mini PC self-host | เป็นแผน ไม่ใช่ server ที่ติดตั้งแล้ว | แยกทดสอบ Linux+Docker+Postgres, backup/restore, firewall, UPS, remote secure access |

## หลักการทำงาน
1. เขียน test ให้เห็น defect ก่อนแก้ behavior; แก้เฉพาะ branch สำหรับ staging
2. ใช้ synthetic/disposable DB; ไม่ทดสอบบน DB จริงและไม่ rollback migration กับข้อมูลผู้ใช้
3. ห้ามอ้างว่า “ใช้งานได้แล้ว” หาก CI, staging health, hardware หรือ UAT ยังไม่ผ่าน
4. หลังทุก batch บันทึก commit, tests, DB migration, URL staging (ถ้า deploy), ปัญหาค้างและ next steps

## สรุปงานที่ทำวันที่ 2026-11-28
- เพิ่ม regression test ให้ค้นหาลูกค้าด้วยเบอร์โทรและรหัสลูกค้า (เช่นข้อมูล XLSX ที่นำเข้า) โดยคง wildcard escaping แบบ literal
- เพิ่มเงื่อนไขค้นหาฝั่ง server ใน `erp/customer_lookup.py` โดยไม่แก้ schema/DB
- สถานะ: โค้ด committed บน branch development; CI ยังไม่มีผลยืนยันและไม่ได้ deploy

## Continuation — customer directory improvement (2026-11-28)
- `erp/customer_lookup.py`: ค้นหาด้วย name, tax ID, phone, external customer code, address และ source customer ID โดย escape SQL wildcard เป็น literal
- `erp/customer_lookup.py`: คืน phone และ external_code สำหรับแสดงผลในรายชื่อลูกค้า โดยไม่เปลี่ยนฐานข้อมูล
- `erp/static/online/app.js`: แสดงโทรศัพท์และรหัสลูกค้า และใช้ข้อมูลเหล่านี้ในการกรองรายชื่อ
- `tests/test_customer_lookup.py`: เพิ่มกรณี phone/code/address/source_id รวมถึงข้อมูลตอบกลับ
- `tests/ui_smoke.py`: เพิ่ม mobile browser checks สำหรับค้นหาด้วยเบอร์โทรและแสดงข้อมูลติดต่อ
- Code HEAD: `0a315b513dc6dfa2fe7b1c46364ef1c1baf54389` ณ ตอนแก้เอกสาร; ยังคงต้องตรวจผล CI ของ commit เอกสารล่าสุด
- ไม่มี migration, ไม่มี deploy, ไม่ใช้ข้อมูลจริง; สิ่งที่ยังไม่ผ่านหลักฐาน: full CI, ทดสอบ XLSX ไฟล์ลูกค้าจริง, Render, printer จริง
