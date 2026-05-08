# Node102 Chat

เว็บแชทแบบควบคุมบัญชีโดยผู้ดูแล สร้างด้วย Node.js ล้วน ๆ และรองรับฐานข้อมูล PostgreSQL ของ Supabase ผ่าน `DATABASE_URL`

## ฟีเจอร์หลัก

- ผู้ดูแลสร้างบัญชีผู้ใช้ พร้อมรับ username/password หลังสร้าง
- ผู้ดูแลลบบัญชีผู้ใช้ได้ ข้อความ direct message และ membership ของบัญชีนั้นจะถูกลบตาม
- แชทส่วนตัวแบบ 1 ต่อ 1
- สร้างกลุ่มแชทและเชิญผู้ใช้เข้ากลุ่ม
- ข้อความในระบบจะถูกลบอัตโนมัติเมื่ออายุเกิน 30 วัน
- ใช้ไฟล์ `data/db.json` ได้ตอนรัน local และใช้ Supabase PostgreSQL สำหรับงานจริง
- มีไฟล์ `Dockerfile` และ `fly.toml` สำหรับ deploy บน Fly.io

## รันในเครื่อง

```bash
npm install
npm start
```

เปิดเว็บที่:

```text
http://localhost:3000
```

ค่า login เริ่มต้นตอน local:

```text
username: NotexXR24
password: SigmaLMPAGT3586
```

## Environment Variables

ตั้งค่าจริงบน hosting หรือในไฟล์ `.env` ของเครื่องตัวเอง:

```text
NODE_ENV=production
PORT=3000
ADMIN_USERNAME=NotexXR24
ADMIN_PASSWORD=change-this-before-deploy
SESSION_TTL_MS=43200000
MESSAGE_RETENTION_DAYS=30
DATABASE_URL=postgresql://postgres:[YOUR-PASSWORD]@[YOUR-SUPABASE-HOST]:5432/postgres
```

หมายเหตุ: โปรเจกต์นี้ไม่ได้โหลด `.env` เอง ถ้ารัน local ด้วย `.env` ให้ export env ก่อน หรือใช้ shell/hosting ที่ inject env ให้

## ใช้ Supabase เป็น Database

1. สร้าง project ใน Supabase
2. ไปที่ Project Settings > Database
3. คัดลอก connection string แบบ PostgreSQL
4. ใส่เป็น environment variable ชื่อ `DATABASE_URL`
5. ตั้ง `ADMIN_USERNAME` และ `ADMIN_PASSWORD`
6. start server

เมื่อ server เริ่มทำงานครั้งแรก ระบบจะสร้างตารางเหล่านี้ให้อัตโนมัติ:

- `users`
- `groups`
- `group_members`
- `messages`

ข้อความ direct message จะเก็บ `to_id` ส่วนข้อความกลุ่มจะเก็บ `group_id`

## การลบข้อความอายุเกิน 30 วัน

ระบบเรียก cleanup ตอน server start และจะทำซ้ำทุก 6 ชั่วโมง โดยลบแถวใน `messages` ที่ `created_at` เก่ากว่า `MESSAGE_RETENTION_DAYS`

ค่า default คือ:

```text
MESSAGE_RETENTION_DAYS=30
```

## Deploy บน Fly.io

ติดตั้ง Fly CLI แล้ว login:

```bash
fly auth login
```

สร้าง app:

```bash
fly launch --no-deploy
```

ถ้าใช้ชื่อ app อื่น ให้แก้ `app = "node102-chat"` ใน `fly.toml`

ตั้ง secrets:

```bash
fly secrets set ADMIN_USERNAME="NotexXR24"
fly secrets set ADMIN_PASSWORD="your-real-admin-password"
fly secrets set DATABASE_URL="postgresql://postgres:[YOUR-PASSWORD]@[YOUR-SUPABASE-HOST]:5432/postgres"
fly secrets set MESSAGE_RETENTION_DAYS="30"
```

Deploy:

```bash
fly deploy
```

เปิดเว็บ:

```bash
fly open
```

Health check path:

```text
/api/health
```

## API ที่เพิ่มเข้ามา

```text
GET    /api/groups
POST   /api/groups
POST   /api/groups/:id/invite
DELETE /api/admin/users/:id
GET    /api/messages?group=:id
POST   /api/messages { groupId, text }
```

## ข้อควรรู้

ถ้าไม่มี `DATABASE_URL` ระบบจะใช้ `data/db.json` เหมาะสำหรับทดลองในเครื่องเท่านั้น เพราะบน hosting บางแบบไฟล์อาจหายเมื่อ restart

สำหรับใช้งานจริงบน Fly.io ให้ใช้ Supabase PostgreSQL เสมอ เพื่อให้ข้อมูลบัญชี กลุ่ม และข้อความคงอยู่ระยะยาว
