# web

Control Panel — UI refresh (single-file app: index.html).

## ไฟล์
- index.html — แอปทั้งหมด (HTML + CSS + JS ในไฟล์เดียว) ใช้เปิดตรงในเบราว์เซอร์ หรือ host บน GitHub Pages / Netlify / Cloudflare Pages ได้เลย

## การเปลี่ยนแปลงรอบนี้ (UI เท่านั้น)
- ปรับดีไซน์ใหม่ทั้งหน้า: design tokens (สี, เงา, radius), ฟอนต์, spacing, ปุ่ม, ฟอร์ม, การ์ดลิงก์
- หน้า Sign in / Quick access ใหม่
- Dashboard: topbar แบบ blur, การ์ดลิงก์ hover/focus ชัดขึ้น, ช่องค้นหา
- Scoreboard: การ์ดคะแนน, ปุ่ม +/-, อันดับ (gold/silver/bronze), responsive มือถือ
- Panels / Modals / FAB: เงาละเอียด, animation เข้า-ออก, กระจกเบลอเบื้องหลัง
- เพิ่มปุ่มสลับธีม (Auto / Light / Dark) บน topbar — จำค่าไว้ใน localStorage
- รองรับ prefers-reduced-motion และ safe-area ของ iOS

## ข้อควรรู้
- ไม่ได้แก้ logic: credential เดิม, Google Apps Script URL, Google Form endpoint, รายการลิงก์ (BASE_LINKS / HIDDEN_LINKS) และการทำงานของ scoreboard/polling เหมือนเดิมทุกจุด
- ข้อมูล credential ยังฝังอยู่ในฝั่ง client เหมือนเดิม (ตามต้นฉบับ)
