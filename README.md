# Armbian on X96 (Amlogic S905X) — LAN Print Server & AirPrint Bridge

คู่มือการนำกล่อง Android TV Box รุ่นเก่า **X96 (Amlogic S905X, RAM ~1GB)** มารัน **Armbian Linux (Debian Trixie)** ผ่านแฟลชไดรฟ์ USB โดยไม่กระทบระบบ Android เดิมในเครื่อง (eMMC) เพื่อใช้เป็น **เซิร์ฟเวอร์ Print Server / AirPrint Bridge** ในวง LAN ด้วย **CUPS + Avahi**

---

## 1. อุปกรณ์ที่ใช้ (Hardware & Environment)

* **กล่อง TV Box:** X96 (ชิป Amlogic S905X, RAM ~784MB usable)
* **สื่อบันทึกข้อมูล:** แฟลชไดรฟ์ USB (พื้นที่ใช้งาน ~14GB)
* **คอมพิวเตอร์สำหรับรีโมท:** แล็ปท็อป Ubuntu Linux (MSI Modern 15)
* **เครือข่าย:** เชื่อมต่อผ่านสาย LAN ในวงเครือข่ายเดียวกัน
* **เครื่องพิมพ์ที่ทดสอบ/เตรียมรองรับ:** HP LaserJet P1505n (มีพอร์ต LAN ในตัว — ในเคสนี้พบภายหลังว่าภาคจ่ายไฟเดิมเสีย จึงเตรียมระบบ Print Server รอไว้สำหรับเครื่องพิมพ์ในอนาคตหรือการซ่อมบอร์ดภาคจ่ายไฟ)

---

## 2. ภาพรวมการบูตและเข้าใช้งานผ่าน SSH

เมื่อบูตกล่อง X96 เข้า **Armbian Linux** ผ่านแฟลชไดรฟ์ USB สำเร็จ และได้รับ IP ในวง LAN (ตัวอย่าง: `192.168.0.x`) สามารถรีโมทจากคอมพิวเตอร์ Ubuntu เข้าไปจัดการได้ทันทีผ่าน SSH:

```bash
ssh <username>@192.168.0.x
