# วิธี Deploy เว็บ teedingoo.com ขึ้น Vercel (ละเอียด)

## ⚠️ ข้อควรรู้ก่อน Deploy

**หมายเหตุ:** ส่วนวิดีโอตัวอย่างที่ดินได้ถูกนำออกจากโปรเจกต์แล้ว (รวมถึงไฟล์ใน `assets/videos/`) เพื่อลดขนาดและความซับซ้อน

### ขนาดเว็บโดยรวม
- `index.html` + รูปภาพ 5 ไฟล์ (ประมาณ 2 MB)
- Tailwind ใช้ CDN → โหลดเร็วมาก
- เหมาะสำหรับ Static Hosting

**คำแนะนำ:** ถ้าต้องการเพิ่มวิดีโอในอนาคต ควรบีบอัดหรือฝังจาก YouTube/Vimeo แทนการใส่ไฟล์โดยตรง

---

## วิธีที่ 1: Deploy ผ่าน GitHub + Vercel (แนะนำที่สุด)

วิธีนี้ดีที่สุดเพราะ:
- อัปเดตเว็บอัตโนมัติทุกครั้งที่ push โค้ด
- มี Preview URL ให้ทดสอบก่อนขึ้น Production
- จัดการ Custom Domain ง่าย

### ขั้นตอนละเอียด (Windows)

#### ขั้นตอนที่ 1: เตรียมโปรเจกต์
1. เปิด **PowerShell** หรือ **Terminal**
2. เข้าโฟลเดอร์โปรเจกต์
   ```powershell
   cd "C:\Users\wakar\teedingoo-landing"
   ```

#### ขั้นตอนที่ 2: สร้าง Git Repository
1. ตรวจสอบว่า Git ติดตั้งแล้วหรือยัง
   ```powershell
   git --version
   ```
   ถ้ายังไม่มี → ดาวน์โหลดจาก https://git-scm.com/download/win

2. สร้าง repository ใหม่
   ```powershell
   git init
   git add .
   git commit -m "Initial landing page for teedingoo.com"
   ```

3. สร้าง Repository บน GitHub
   - ไปที่ https://github.com/new
   - ตั้งชื่อ repo เช่น `teedingoo-landing` หรือ `teedingoo.com`
   - **อย่า** tick "Add a README file"
   - กด **Create repository**

4. เชื่อม GitHub กับโปรเจกต์ของคุณ
   ```powershell
   # แทนด้วย URL ของ repo ที่คุณเพิ่งสร้าง
   git remote add origin https://github.com/USERNAME/teedingoo-landing.git
   git branch -M main
   git push -u origin main
   ```
   (เปลี่ยน `USERNAME` เป็นชื่อ GitHub ของคุณ)

#### ขั้นตอนที่ 3: Deploy บน Vercel
1. ไปที่ https://vercel.com
2. Login ด้วย **GitHub** (แนะนำ)
3. กดปุ่ม **Add New Project**
4. Vercel จะแสดงรายการ repo จาก GitHub
5. เลือก repo `teedingoo-landing`
6. Vercel จะ detect อัตโนมัติว่าเป็น **Static Site**
   - Framework Preset: **Other**
   - Root Directory: `/` (ค่าเริ่มต้น)
   - Build Command: ว่างไว้ (ไม่ต้องใส่)
   - Output Directory: ว่างไว้
7. กด **Deploy**

รอประมาณ 1-2 นาที เว็บจะขึ้น

#### ขั้นตอนที่ 4: ตรวจสอบผลลัพธ์
- Vercel จะให้ **Preview URL** เช่น `teedingoo-landing-abc123.vercel.app`
- กดเข้าไปดูว่าเว็บขึ้นถูกต้องไหม

---

## วิธีที่ 2: Deploy ด้วย Vercel CLI (เร็วที่สุด ไม่ต้องใช้ Git)

เหมาะสำหรับทดสอบเร็ว ๆ

1. ติดตั้ง Vercel CLI
   ```powershell
   npm install -g vercel
   ```

2. เข้าโฟลเดอร์โปรเจกต์
   ```powershell
   cd "C:\Users\wakar\teedingoo-landing"
   ```

3. Login
   ```powershell
   vercel
   ```
   - เลือก login ด้วย GitHub

4. Deploy
   ```powershell
   vercel
   ```

5. ตอบคำถาม:
   - Set up and deploy? → **Y**
   - Which scope? → เลือกบัญชีของคุณ
   - Link to existing project? → **N**
   - What’s your project’s name? → กด Enter หรือพิมพ์ชื่อ
   - In which directory is your code located? → กด Enter
   - Want to override settings? → **N**

Vercel จะ deploy และให้ URL มาเลย

**อัปเดตครั้งต่อไป** แค่พิมพ์:
```powershell
vercel --prod
```

---

## วิธีที่ 3: Drag & Drop (ง่ายสุดสำหรับทดสอบ)

1. ไปที่ https://vercel.com
2. Login
3. กด **Add New Project**
4. ลากทั้งโฟลเดอร์ `teedingoo-landing` ไปวางในช่อง "Drag your project here"
5. กด Deploy

(วิธีนี้ไม่เหมาะกับการอัปเดตบ่อย เพราะต้องลากใหม่ทุกครั้ง)

---

## การตั้งค่า Custom Domain (teedingoo.com)

1. หลัง deploy สำเร็จ → ไปที่ Project บน Vercel
2. เลือกแท็บ **Settings** → **Domains**
3. พิมพ์ `teedingoo.com` แล้วกด **Add**
4. Vercel จะให้ค่า **A Record** และ **CNAME** มา
5. ไปที่เว็บที่คุณซื้อโดเมน (เช่น Namecheap, GoDaddy, ThaiHost, Cloudflare)
6. เพิ่ม DNS Record ตามที่ Vercel บอก:
   - `A` record ชี้ไปที่ IP ที่ Vercel ให้
   - หรือ `CNAME` สำหรับ www
7. รอ 5-60 นาที (บางครั้งนานกว่านั้น)
8. กด **Verify** บน Vercel

**คำแนะนำ:** ใช้ **Cloudflare** เป็น DNS (ฟรีและเร็ว) จะดีที่สุด

---

## การอัปเดตเว็บในอนาคต

### ถ้าใช้ GitHub
แค่แก้ไขไฟล์แล้ว push:
```powershell
git add .
git commit -m "แก้ไขข้อความและอัปเดตรูป"
git push
```
Vercel จะ deploy อัตโนมัติ

### ถ้าใช้ Vercel CLI
```powershell
vercel --prod
```

---

## Tips การทำให้เว็บเร็วขึ้น

1. **วิดีโอ** (ปัญหาหลัก)
   - บีบอัดให้เหลือต่ำกว่า 5MB
   - หรือฝัง YouTube/Vimeo แทน

2. **รูปภาพ**
   - ใช้เครื่องมืออย่าง TinyPNG หรือ Squoosh.app บีบอัดก่อน
   - เปลี่ยนเป็น WebP ถ้าต้องการ

3. **เพิ่ม vercel.json** (optional)
   สร้างไฟล์ `vercel.json` ใน root เพื่อควบคุม caching:

   ```json
   {
     "headers": [
       {
         "source": "/assets/(.*)",
         "headers": [
           {
             "key": "Cache-Control",
             "value": "public, max-age=31536000, immutable"
           }
         ]
       }
     ]
   }
   ```

---

## ปัญหาที่พบบ่อย

- **เว็บขึ้นช้า**: ไฟล์มีขนาดใหญ่เกินไป
- **Custom Domain ไม่ขึ้น**: รอ DNS propagate + ตรวจสอบว่าใช้ A record ถูกต้อง

---

## สรุปคำแนะนำ

**วิธีที่ดีที่สุดในตอนนี้:**
1. ใช้ **GitHub + Vercel** (วิธีที่ 1)
2. ตั้ง Custom Domain `teedingoo.com`

หากต้องการเพิ่มวิดีโอในอนาคต แนะนำให้บีบอัดหรือฝังจาก YouTube/Vimeo แทนการใส่ไฟล์ MP4 โดยตรง

ต้องการให้ผมช่วยปรับปรุงคู่มือหรือสร้างไฟล์อื่นเพิ่มไหมครับ?