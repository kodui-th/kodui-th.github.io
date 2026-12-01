# kodui · Free Sample — ปุ่มและหน้า Login CSS ภาษาไทย

ปุ่มและหน้า Login ที่ใช้งานจริงได้ทันที รองรับภาษาไทย มือถือ และธีมมืด/สว่าง
เขียนด้วย HTML + CSS + JavaScript ล้วน ไม่ต้องติดตั้งไลบรารี

## มีอะไรในชุดนี้

| ชิ้น | โฟลเดอร์ | จุดเด่น |
| --- | --- | --- |
| 01 Aurora Button | `components/01-aurora-button/` | ขอบสีหมุน แสงเรืองเมื่อชี้ (CSS ล้วน) |
| 02 Action Button | `components/02-action-button/` | คลื่นตอนกด + สถานะ กำลังบันทึก / บันทึกแล้ว |
| 03 Glass Login | `components/03-glass-login/` | กระจกฝ้า, ป้ายลอย, แสดง/ซ่อนรหัสผ่าน, ข้อความแจ้งเตือนภาษาไทย |

เปิด `index.html` เพื่อดูทุกชิ้นพร้อมกัน

## วิธีใช้

1. คัดลอกโฟลเดอร์ของชิ้นที่ต้องการไปไว้ในโปรเจกต์
2. ใส่ `<link rel="stylesheet" href="style.css">` ใน `<head>`
3. คัดลอก HTML จาก `index.html` ไปวางในหน้าเว็บ
4. ถ้าชิ้นนั้นมี `script.js` ให้ใส่ `<script src="script.js"></script>` ก่อนปิด `</body>`

ฟอนต์แนะนำ: IBM Plex Sans Thai จาก Google Fonts (มีลิงก์อยู่ใน `index.html` แล้ว)
ถ้าไม่ใส่ฟอนต์ ระบบจะใช้ Noto Sans Thai หรือฟอนต์ของเครื่องแทน

## ปรับแต่ง

ทุกชิ้นใช้ CSS Variables เปลี่ยนสีได้โดยไม่ต้องแก้ไฟล์ CSS

```html
<button class="ui-aurora" style="--ui-a1:#facc15; --ui-a2:#fb7185; --ui-a3:#f97316">สมัครสมาชิก</button>
```

| ชิ้น | ตัวแปรหลัก |
| --- | --- |
| Aurora Button | `--ui-a1` `--ui-a2` `--ui-a3` `--ui-surface` `--ui-text` |
| Action Button | `--ui-from` `--ui-to` `--ui-ok` |
| Glass Login | `--ui-accent` `--ui-glass` `--ui-error` และสีพื้นหลัง `--ui-blob-1..3` |

**ธีมมืด/สว่าง** เปลี่ยนตามระบบอัตโนมัติ หรือบังคับด้วย `<html data-theme="dark">` / `<html data-theme="light">`

**เชื่อมระบบจริง**
- Action Button: แทนที่ `fakeRequest()` ใน `script.js` ด้วย `fetch` ไปยัง API ของคุณ
- Glass Login: ใส่ `fetch('/api/login', …)` ตรงจุดที่เขียนว่า "ตัวอย่าง" ใน `script.js`
- ASP.NET Razor: ใช้ HTML เดิมได้เลย แล้วเพิ่ม `asp-for` และ `@Html.AntiForgeryToken()` ในฟอร์ม

## รองรับเบราว์เซอร์

Chrome, Edge, Safari, Firefox รุ่นปัจจุบัน
เอฟเฟกต์กระจกฝ้าใช้ `backdrop-filter` ถ้าเบราว์เซอร์ไม่รองรับ จะแสดงเป็นการ์ดโปร่งแสงธรรมดา
ผู้ใช้ที่ตั้งค่า "ลดการเคลื่อนไหว" ในเครื่อง จะเห็นแอนิเมชันน้อยลงโดยอัตโนมัติ

## สิทธิ์การใช้งาน

ใช้ได้ฟรีทั้งงานส่วนตัวและงานลูกค้า ไม่จำกัดจำนวนโปรเจกต์
ห้ามนำไปขายหรือแจกต่อในรูปแบบชุด UI หรือไฟล์ต้นฉบับ ดูรายละเอียดใน `LICENSE.txt`

---
kodui · https://kodui-th.github.io · [ลิงก์ร้าน] · [LINE OA]
