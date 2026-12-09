# courtgear-store
# COURTGEAR — Basketball Store (2-page static website)

โปรเจกต์เว็บไซต์ตัวอย่างร้านอุปกรณ์บาสเกตบอล มี 2 หน้า: Home และ Products

## เทคโนโลยี
- HTML5, CSS3, JavaScript (Vanilla)
- Bootstrap 5.3.3 และ Tailwind CSS CDN
- Responsive layout สำหรับ desktop / tablet / mobile
- localStorage สำหรับจำธีมและตะกร้าสินค้าในเบราว์เซอร์

## โครงสร้างไฟล์
```text
courtgear-full/
├── index.html          # หน้าแรก
├── products.html       # หน้ารายการสินค้า
├── styles.css          # ธีมและ responsive styles
├── app.js              # ข้อมูลสินค้าและ interaction
├── README.md           # คู่มือโปรเจกต์และ deployment
├── USER-MANUAL.md      # คู่มือผู้ใช้
├── DEPLOY-VERCEL.md    # ขั้นตอน deploy บน Vercel
└── assets/
    └── README.txt      # หมายเหตุไฟล์ภาพ
```

## เปิดดูในเครื่อง
1. แตกไฟล์ ZIP
2. เปิดโฟลเดอร์ `courtgear-full`
3. เปิด `index.html` ด้วย browser หรือใช้ VS Code + Live Server
4. คลิกเมนู “สินค้า” เพื่อไปหน้า `products.html`

เว็บไซต์นี้เป็น static frontend จึงไม่ต้องติดตั้ง Node.js หรือสั่ง build

## Deploy บน Vercel
อ่าน [DEPLOY-VERCEL.md](DEPLOY-VERCEL.md) หรือทำตามขั้นตอนย่อ:
1. อัปโหลดโฟลเดอร์นี้เป็น GitHub repository
2. เข้า https://vercel.com/new และ import repository
3. Framework Preset เลือก **Other**
4. Build Command เว้นว่าง, Output Directory ใช้ `.` (root), Install Command เว้นว่าง
5. กด Deploy แล้วเปิด URL ที่ Vercel ให้มา

## ฟีเจอร์ที่มี
- หน้าแรก: Hero campaign, หมวดหมู่, แคมเปญ, สินค้าแนะนำ, newsletter demo
- หน้าสินค้า: ค้นหา, กรองหมวดหมู่, กรองราคาสูงสุด, เรียงลำดับ
- เพิ่มสินค้า/นำสินค้าออกจากตะกร้า และคำนวณยอดรวม (เก็บใน localStorage)
- Dark/Light theme (เก็บค่าธีมใน localStorage)
- Export รายการสินค้าเป็น CSV
- Print / Save as PDF ผ่าน browser
- Responsive navigation และ product grid

## ข้อจำกัดและสิ่งที่ต้องทำก่อนใช้งานจริง
- เป็นตัวอย่าง Frontend ไม่มีฐานข้อมูล, ระบบสมาชิก, คำสั่งซื้อจริง หรือ payment gateway
- ข้อมูลสินค้า ราคา สต็อก และรีวิวเป็นข้อมูลตัวอย่าง ต้องแทนที่ด้วยข้อมูลจริง
- ปุ่ม Checkout และ Newsletter เป็น demo ไม่ได้ส่งข้อมูลไป backend
- รูป hero และฟอนต์/ไลบรารีโหลดจาก CDN/Unsplash จึงต้องใช้อินเทอร์เน็ต
- ก่อนเปิดขายจริงควรเพิ่ม backend, validation, privacy policy, terms, secure payment และระบบจัดการสินค้า
