# Deployment Guide — Vercel

## วิธีที่แนะนำ: GitHub → Vercel

### 1) เตรียมไฟล์
- แตกไฟล์ `courtgear-deploy.zip`
- ตรวจสอบว่า `index.html`, `products.html`, `styles.css` และ `app.js` อยู่ที่ root ของโฟลเดอร์

### 2) สร้าง GitHub repository
1. เข้าสู่ระบบ GitHub และเลือก **New repository**
2. ตั้งชื่อ เช่น `courtgear-store`
3. สร้าง repository แล้วเลือก **Add file → Upload files**
4. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดจาก `courtgear-full` (อย่าอัปโหลด ZIP ที่ยังไม่แตก)
5. กด **Commit changes**

### 3) Import เข้า Vercel
1. เปิด https://vercel.com/new
2. Sign in ด้วยบัญชี Vercel แล้วเชื่อม GitHub หากระบบถาม
3. เลือก repository `courtgear-store` แล้วกด **Import**
4. ตั้งค่าดังนี้:
   - Project Name: `courtgear-store` (หรือชื่อที่ต้องการ)
   - Framework Preset: `Other`
   - Root Directory: `./`
   - Build Command: เว้นว่าง (ไม่ต้อง build)
   - Output Directory: `.`
   - Install Command: เว้นว่าง
5. กด **Deploy** และรอให้กระบวนการเสร็จ
6. เปิดโดเมน `.vercel.app` ที่แสดงในหน้าโปรเจกต์

### 4) ตรวจสอบหลัง Deploy
- หน้าแรก: `https://ชื่อโปรเจกต์.vercel.app/`
- หน้าสินค้า: `https://ชื่อโปรเจกต์.vercel.app/products.html`
- ทดสอบเมนู, search/filter, cart, theme, CSV และ Print/PDF

### 5) อัปเดตเว็บไซต์
แก้ไขไฟล์ใน GitHub แล้ว Commit/Push การเปลี่ยนแปลง Vercel จะสร้าง deployment ใหม่ให้อัตโนมัติ

## หมายเหตุ
- โปรเจกต์นี้เป็น Static Site ไม่ต้องตั้ง Environment Variables และไม่ต้องใช้ Build Command
- ถ้าต้องการใช้โดเมนของตัวเอง ให้ไปที่ Project → Settings → Domains ใน Vercel แล้วทำตามขั้นตอน DNS ที่ระบบแสดง
- หากหน้าเว็บไม่แสดง ให้ตรวจว่า `index.html` อยู่ที่ root ของ repository ไม่ได้ซ้อนอยู่ในโฟลเดอร์ย่อย
- การ Deploy ต้องลงชื่อเข้าใช้บัญชี Vercel ของเจ้าของโปรเจกต์ ผู้ช่วยไม่สามารถสร้างบัญชีหรือยืนยันตัวตนแทนได้
