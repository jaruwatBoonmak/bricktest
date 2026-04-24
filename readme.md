# 🧱 Bricktest

> No-Code Automated Testing — สร้าง test อัตโนมัติโดยไม่ต้องเขียน code

---

## 📥 การติดตั้ง

1. ดาวน์โหลดไฟล์ **Bricktest Setup.exe** จาก [Releases](../../releases)
2. ดับเบิลคลิกติดตั้ง → Next → Install
3. ดับเบิลคลิก icon **Bricktest** บน Desktop เพื่อเปิดใช้งาน

> ✅ ไม่ต้องติดตั้ง Node.js หรือ browser เพิ่มเติม

---

## 🚀 การใช้งานเบื้องต้น

### 1. สร้าง Test

- คลิก step ที่ต้องการจาก **Step Library** ทางซ้าย
- กรอก Selector และค่าต่างๆ
- ลาก card เพื่อเรียงลำดับ

**Step ที่มีให้:**

| หมวด | Steps |
|---|---|
| Navigation | เปิด URL, Reload, กลับหน้าก่อน |
| Actions | Click, Fill, Select, Check, Hover, Double Click, Press Key, Upload |
| Assertions | Expect Visible, Expect Text, Expect Value, Expect URL |
| Wait | Wait (ms), Wait for Element, Screenshot, Scroll |
| Data-Driven | Data Table, Loop Start/End |

---

### 2. Record Mode (บันทึกการใช้งาน)

1. กดปุ่ม **⏺ Record** ใน topbar
2. กรอก URL → กด **Start Recording**
3. ใช้งาน browser ตามปกติ — คลิก, กรอก, navigate
4. กด **⏹ Stop & Import Steps**
5. Steps จะถูก import เข้า canvas อัตโนมัติ

---

### 3. Element Inspector

**Scan ปกติ:**
1. คลิก tab **Inspector**
2. กรอก URL → กด **Scan**
3. เลือก element → กด **+ Add to Step**

**หน้าที่ต้อง Login:**
1. กรอก URL → กด **🔓 Login**
2. Login ในหน้าต่าง browser ที่เปิดขึ้น
3. กดปุ่ม **✅ Ready — Scan Now** ที่มุมล่างขวา

---

### 4. Data-Driven Testing

**Data Table** — รัน test หลายชุดข้อมูลพร้อมกัน:
1. เพิ่ม **⊞ Data Table** step
2. กำหนด columns เช่น `username`, `password`
3. กรอกข้อมูลแต่ละแถว หรือ **Import CSV**
4. กำหนด Selector ว่าแต่ละ column ใช้กับ element ไหน

**Loop** — วน steps ซ้ำด้วยข้อมูลต่างกัน:
```
▶ Loop Start  (กรอก columns และข้อมูล)
  → Click     ปุ่มเพิ่มรายการ
  → Fill      username  (เลือก column จาก dropdown)
  → Fill      password  (เลือก column จาก dropdown)
  → Click     ปุ่ม Submit
■ Loop End
```

---

### 5. รัน Test

1. ตั้งค่าใน **Config tab** (URL, Browser, Timeout)
2. กด **▶ Run Test**
3. ดู log real-time ใน **Terminal tab**
4. ผลลัพธ์จะแสดง ✅ PASS หรือ ❌ FAIL

---

### 6. Test History

- ดูประวัติการรัน test ทั้งหมดใน **History tab**
- คลิก record เพื่อดู log ย้อนหลัง
- Export เป็น **JUnit XML** สำหรับ Jenkins / Azure DevOps

---

### 7. Export

| ปุ่ม | ได้อะไร |
|---|---|
| 📤 Export | บันทึก test เป็น `.json` |
| 📥 Import | โหลด `.json` กลับมาแก้ต่อ |
| ⬇ .spec.ts | TypeScript สำหรับ CI/CD |
| 📊 Excel | Excel 2 sheets (Steps + Data) |
| ⬇ XML | JUnit XML report |

---

## ❓ ปัญหาที่พบบ่อย

| ปัญหา | วิธีแก้ |
|---|---|
| จุด server แดง | รอสักครู่ให้ app โหลดเสร็จ |
| Test timeout | เพิ่ม Timeout ใน Config tab |
| Inspector scan ไม่ได้ | ลองใช้ปุ่ม 🔓 Login แทน |
| Record ได้แค่ goto | ใช้งาน browser สัก 2-3 action ก่อนกด Stop |

---

## 📞 ติดต่อ

หากพบปัญหาหรืออยากแนะนำ feature เพิ่มเติม สามารถแจ้งได้ที่ [Issues](../../issues)
