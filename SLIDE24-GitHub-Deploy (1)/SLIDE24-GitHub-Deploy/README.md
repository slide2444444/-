# SLIDE 24 — GitHub + Deploy

โปรเจกต์นี้เป็นเว็บ Node.js ที่มี Backend และ SQLite ไม่ใช่เว็บ Static อย่างเดียว

## โครงสร้างไฟล์

```text
SLIDE24-GitHub-Deploy/
├── server.js
├── package.json
├── Dockerfile
└── public/
    ├── index.html
    ├── customer.html
    ├── customer-phone-login.html
    ├── driver.html
    ├── admin.html
    ├── admin-register.html
    └── admin-console.html
```

## อัปโหลดขึ้น GitHub

1. สร้าง Repository ใหม่
2. แตกไฟล์ ZIP นี้ในคอมพิวเตอร์
3. อัปโหลด **ทุกไฟล์และโฟลเดอร์ด้านใน** ไปไว้ที่ระดับบนสุด (root) ของ Repository
4. ตรวจสอบว่า `server.js`, `package.json`, `Dockerfile` อยู่ระดับบนสุด และมีโฟลเดอร์ `public`
5. กด Commit changes

## เปิดออนไลน์

GitHub เก็บซอร์สโค้ด แต่ GitHub Pages ไม่สามารถรัน `server.js`, API หรือ SQLite ได้
ให้เชื่อม Repository นี้กับบริการที่รองรับ Docker/Node.js เช่น Render หรือ Railway แล้วตั้งค่าให้ Deploy จาก Dockerfile

ข้อกำหนด:
- Node.js 22.13 ขึ้นไป
- ตั้ง Environment Variables: `NODE_ENV=production`, `APP_SECRET`, `ID_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
- `APP_SECRET` และ `ID_KEY` ต้องเป็นค่าลับที่สุ่มแข็งแรงและเก็บไว้ให้ปลอดภัย ห้ามใส่ลงในไฟล์โค้ดหรือ GitHub
- ตั้ง Persistent Disk/Volume ที่ `/app/data` เพื่อเก็บ `slide24.db` ไม่ให้ข้อมูลหายเมื่อ Deploy ใหม่
- ตั้งค่า SMS provider (`SMS_API_URL`, `SMS_API_KEY`) ก่อนใช้งาน OTP จริง; หากไม่ตั้งค่า ระบบจะพิมพ์ OTP ลง log ของเซิร์ฟเวอร์เพื่อทดสอบเท่านั้น

## ทดสอบในเครื่อง

```bash
npm start
```

จากนั้นเปิด `http://localhost:3000`

## เส้นทางหน้าเว็บ

- `/` หน้าแรก
- `/customer` หน้าลูกค้า
- `/customer/login` เข้าระบบลูกค้าด้วย OTP
- `/driver` หน้ารถร่วม/คนขับ
- `/admin` ภาพรวมแอดมิน
- `/admin/console` ศูนย์ควบคุมแอดมิน
- `/admin/register` ขอสิทธิ์แอดมิน

หมายเหตุ: หน้าบางส่วนเรียก API จาก Backend จึงจะทำงานได้เมื่อ Deploy ตัวเซิร์ฟเวอร์แล้วเท่านั้น
