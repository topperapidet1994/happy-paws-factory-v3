# Happy Paws Factory V3 — รุ่นเริ่มต้น

เว็บแอปสร้างใบงานภาษาอังกฤษสำหรับเด็กเล็กของ Happy Paws Learning

## สิ่งที่ทำได้ในรุ่นนี้
- สร้างใบงาน Math - Counting และ English - Alphabet
- เลือกภาพประกอบ Animals / Fruits / Vehicles / Objects / Mixed
- เลือกส่งออกภาพสีหรือขาวดำ
- ส่งออก PDF ขนาด US Letter หรือ A4
- สร้างชุดได้สูงสุด 200 หน้า
- มีระบบค้นภาพจาก Unsplash เป็นหลัก และ Pexels / Pixabay ตามโค้ดฐาน V2

> หมายเหตุ: รุ่นเริ่มต้นนี้ยังไม่สร้างเฉลยอัตโนมัติและหน้าปก TPT แยกต่างหาก ฟังก์ชันเหล่านี้เป็นงานพัฒนาระยะถัดไป เพื่อให้เฉลยตรงกับโจทย์ที่สุ่มสร้างจริง

## วิธีทดลองบนคอมพิวเตอร์ Windows

1. ติดตั้ง Python 3.11 หรือใหม่กว่า
2. แตกไฟล์ ZIP
3. เปิด Command Prompt ในโฟลเดอร์ `Happy_Paws_Factory_V3`
4. รันคำสั่ง:

```bash
py -m venv .venv
.venv\Scripts\activate
py -m pip install -r requirements.txt
py -m streamlit run app.py
```

5. เว็บแอปจะเปิดในเบราว์เซอร์โดยอัตโนมัติ

## วิธีเปิดเป็นเว็บไซต์ออนไลน์

1. สร้างบัญชี GitHub และสร้าง repository ใหม่
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้เข้า repository
3. เข้า Streamlit Community Cloud แล้วเลือก Deploy an app
4. เลือก repository และไฟล์หลัก `app.py`
5. กด Deploy

## API Keys (ไม่บังคับสำหรับการเริ่มต้น)

หากต้องการใช้ภาพจากผู้ให้บริการ ให้เพิ่มค่าใน Streamlit Secrets:

```toml
UNSPLASH_ACCESS_KEY = "ใส่คีย์ของคุณ"
PEXELS_API_KEY = "ใส่คีย์ของคุณ"
PIXABAY_API_KEY = "ใส่คีย์ของคุณ"
```

เก็บ API keys เป็นความลับ อย่าอัปโหลดลง GitHub หรือส่งให้ผู้อื่น

## สิทธิ์การใช้ภาพ
ตรวจสอบใบอนุญาตและเงื่อนไขของภาพแต่ละภาพก่อนนำไปจำหน่ายในผลิตภัณฑ์ TPT โดยเฉพาะการใช้ภาพที่ดาวน์โหลดจากผู้ให้บริการภายนอก และเก็บข้อมูลแหล่งที่มาไว้ด้วย
