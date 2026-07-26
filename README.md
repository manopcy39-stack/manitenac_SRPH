# ระบบแจ้งซ่อมบำรุงออนไลน์ + LINE Notify

ระบบเว็บสำหรับแจ้งซ่อมบำรุง พร้อมส่งแจ้งเตือนผ่าน **LINE Notify** ไปยังช่างแต่ละคน

## ไฟล์
| ไฟล์ | คำอธิบาย |
|------|----------|
| `index.html` | หน้าผู้แจ้ง (Requester) |
| `admin.html` | หน้าแอดมิน / ช่างเทคนิค + ตั้งค่า LINE |
| `README.md` | คู่มือนี้ |

---

## การเข้าใช้งาน

### หน้าผู้แจ้ง
เปิด `index.html` → กรอกฟอร์ม → ส่งคำขอ

### หน้าแอดมิน
เปิด `admin.html`  
**Username:** `admin`  
**Password:** `admin123`

---

## ระบบ LINE Notify (ใหม่)

### 1. วิธีรับ Token
1. เข้า [https://notify-bot.line.me/th/](https://notify-bot.line.me/th/)
2. ล็อกอินด้วยบัญชี LINE ของ**ช่างแต่ละคน**
3. กด **Generate token** → ตั้งชื่อ (เช่น "ระบบซ่อม") → เลือก 1:1 หรือกลุ่ม
4. คัดลอก Token มาใส่ในระบบ

### 2. ตั้งค่าในระบบ
1. เข้าหน้าแอดมิน → กดปุ่ม **💬 ตั้งค่า LINE** (มุมขวาบน)
2. ใส่ **Token หลัก** (ใช้กรณีช่างยังไม่มี Token แยก)
3. ใส่ Token แยกตามช่างแต่ละคนได้
4. (แนะนำ) ใส่ **URL ของ Proxy** เพื่อแก้ปัญหา CORS
5. กด **บันทึกการตั้งค่า**
6. ทดสอบส่งข้อความได้ทันที

### 3. การทำงาน
- เมื่อ**มอบหมายงาน** ระบบจะส่ง LINE อัตโนมัติ (ถ้าติ๊กถูก)
- กดปุ่ม **ส่ง LINE** ในตารางได้ตลอดเวลา
- ข้อความจะถูก**คัดลอกไปคลิปบอร์ด**เสมอ (แม้ส่ง API ไม่สำเร็จ)

---

## แก้ปัญหา CORS (แนะนำสำหรับใช้งานจริง)

LINE API **ไม่รองรับการเรียกจากเบราว์เซอร์โดยตรง**

### วิธีที่ง่ายที่สุด: ใช้ Google Apps Script เป็น Proxy

1. ไปที่ [https://script.google.com](https://script.google.com) → สร้างโปรเจกต์ใหม่
2. วางโค้ดนี้:

```javascript
function doPost(e) {
  const data = JSON.parse(e.postData.contents);
  const token = data.token;
  const message = data.message;

  const options = {
    method: 'post',
    headers: {
      'Authorization': 'Bearer ' + token,
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    payload: 'message=' + encodeURIComponent(message)
  };

  try {
    const res = UrlFetchApp.fetch('https://notify-api.line.me/api/notify', options);
    return ContentService.createTextOutput(JSON.stringify({
      ok: true,
      status: res.getResponseCode()
    })).setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({
      ok: false,
      message: err.toString()
    })).setMimeType(ContentService.MimeType.JSON);
  }
}
```

3. กด **Deploy** → **New deployment** → ประเภท **Web app**
4. Execute as: **Me**
5. Who has access: **Anyone**
6. คัดลอก URL ที่ได้ มาวางในช่อง **URL ของ Backend / Google Apps Script** ในหน้าตั้งค่า LINE

เสร็จแล้วระบบจะส่งผ่าน Proxy ได้ปกติโดยไม่มีปัญหา CORS

---

## ฟีเจอร์อื่น ๆ

- Dashboard KPI (งานทั้งหมด, รอรับงาน, กำลังทำ, เวลาเฉลี่ย)
- กรองตามสถานะ / ความเร่งด่วน / ช่าง
- ส่งออก / นำเข้า Excel
- แนบรูปภาพในคำขอ
- เปลี่ยนสถานะงาน

---

## หมายเหตุ
- ข้อมูลเก็บใน **localStorage** ของเบราว์เซอร์
- Token LINE เก็บใน localStorage เช่นกัน (อย่าใช้เครื่องสาธารณะ)
- ต้องการอินเทอร์เน็ตเพื่อโหลด Tailwind + SheetJS

---

## จัดการช่าง / ผู้ใช้งาน (ใหม่)

ในหน้าแอดมินมีปุ่ม **👥 จัดการช่าง**

สามารถ:
- เพิ่มช่างใหม่ (ชื่อ, เบอร์โทร, หมายเหตุ)
- แก้ไขข้อมูลช่าง
- ลบช่างออกจากระบบ
- ดูสถานะว่าช่างคนไหนมี LINE Token แล้วบ้าง

รายชื่อช่างจะถูกอัปเดตอัตโนมัติใน:
- ตัวกรอง (Filter)
- หน้าต่างมอบหมายงาน
- หน้าตั้งค่า LINE Notify

เมื่อแก้ไขชื่อช่าง ระบบจะอัปเดตงานที่มอบหมายไว้และ Token ที่เกี่ยวข้องให้อัตโนมัติ

---

## หน้ารายงาน + ช่องค้นหา (ใหม่)

### ช่องค้นหาข้อมูลทั้งหมด
- อยู่ในแถบด้านซ้าย (กรอง & ค้นหา)
- ค้นหาได้จาก: รหัสงาน, ชื่อผู้แจ้ง, แผนก, อุปกรณ์, รายละเอียด, ช่าง, สถานะ, ความเร่งด่วน
- ใช้ร่วมกับตัวกรองสถานะ / ความเร่งด่วน / ช่าง ได้
- มีปุ่ม "ล้างตัวกรองทั้งหมด"

### หน้ารายงาน (ปุ่ม 📊 รายงาน)
- สรุปตัวเลข: ทั้งหมด / รอรับงาน / กำลังทำ / เสร็จสิ้น
- กราฟแท่งสัดส่วนตามสถานะ และความเร่งด่วน
- ตารางสรุปตามช่าง (จำนวนงานแต่ละสถานะ + เวลาเฉลี่ย)
- ตารางสรุปตามแผนกผู้แจ้ง
- รายการงานที่เสร็จล่าสุด 10 รายการ
- ปุ่มส่งออกรายงาน Excel (2 ชีท: รายการทั้งหมด + สรุปตามช่าง)
