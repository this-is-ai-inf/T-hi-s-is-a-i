THIS IS AI Core 0.4

ไฟล์:
- index.html: แอปหลัก
- manifest.webmanifest: ตั้งค่าการติดตั้งเป็นเว็บแอป
- sw.js: service worker/cache เบื้องต้น

วิธีอัปเดต GitHub Pages:
1. แตกไฟล์ ZIP ในโทรศัพท์
2. เปิด repository เดิม this-is-ai
3. Add file > Upload files
4. อัปโหลด index.html, manifest.webmanifest และ sw.js ทับไฟล์เดิม
5. กด Commit changes
6. เปิดเว็บเดิมแล้วรีเฟรช หากยังเห็นรุ่นเก่าให้ล้าง cache ของเว็บไซต์/เปิดใหม่

ข้อจำกัดและความปลอดภัย:
- เป็นเว็บแอปฝั่งหน้าเว็บ ใช้ localStorage ในเบราว์เซอร์เครื่องนี้
- API Key ถูกเก็บใน localStorage ห้ามเผยแพร่ repository หรือภาพหน้าจอที่มีคีย์
- AI หลายตัวเป็น persona แยกกัน แต่เรียก API/model ตามค่าการเชื่อมต่อเดียวกัน
- ยังไม่มี backend, cloud sync, agent tool execution หรือการทำงานอัตโนมัติ 24/7
- การใช้งาน API อาจมีค่าใช้จ่ายจากผู้ให้บริการ
- สำรองข้อมูล JSON ก่อนเปลี่ยนเครื่อง/ล้างข้อมูลเบราว์เซอร์
