# teedingoo.com — Landing Page

ที่ดินแปลงใหญ่ 50 ล็อก อ.สังขะ จ.สุรินทร์

## โครงสร้างไฟล์
- `index.html` — หน้า Landing Page หลัก (single file, โหลดเร็ว)
- `assets/images/` — รูป mockup ที่ดิน (5 ภาพคุณภาพสูงที่สร้างด้วย AI)

## วิธีใช้งานทันที
1. เปิดไฟล์ `index.html` ด้วยเบราว์เซอร์โดยตรง (double click)
2. หรือใช้ Live Server (VS Code) / http-server

## วิธี Deploy (แนะนำ)
- **วิธีที่ดีที่สุด**: GitHub + Vercel (อธิบายละเอียดในไฟล์ [DEPLOY-VERCEL.md](./DEPLOY-VERCEL.md))
- **เร็วที่สุด**: ลากโฟลเดอร์ขึ้น [Netlify Drop](https://app.netlify.com/drop) หรือ [Vercel](https://vercel.com)
- GitHub Pages, Cloudflare Pages ก็ดี
- ซื้อโดเมน teedingoo.com แล้วชี้ไปที่ hosting

## การปรับแต่ง
- เปลี่ยนรูปภาพใน `assets/images/`
- แก้ไขข้อมูลราคา / จำนวนแปลง / ที่อยู่ ได้ใน index.html
- ฟอร์มติดต่อปัจจุบันใช้ alert demo — เชื่อมต่อจริงด้วย Formspree, Tally, หรือ backend ได้ง่าย

## Performance
- ใช้ Tailwind Play CDN (โหลดเร็วมากสำหรับ landing)
- รูปภาพ lazy load
- JavaScript แบบ vanilla น้อยชิ้น
- Responsive ดีทั้งมือถือและเดสก์ท็อป

## ข้อมูลที่ดินสรุป
- 50 แปลง (ล็อก)
- แปลงละ 50 ตารางวา
- ราคา 100,000 บาท / ตารางวา
- แปลงละ 5,000,000 บาท
- จองแล้ว 30% (15 แปลง) → เหลือ 35 แปลง
- ที่ตั้ง: ต.สังขะ อ.สังขะ จ.สุรินทร์

สร้างด้วยความสวยงาม โทนขาว-เขียวพาสเทล และเน้นความเร็วในการโหลด

---

พร้อมใช้งานทันทีสำหรับ teedingoo.com
