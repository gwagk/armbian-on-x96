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


## บันทึกการใช้งานจริง: ติดตั้ง Brother HL-1210W เป็น Print Server (20 ธ.ค. 2569)

### 1. สภาพแวดล้อมและอุปกรณ์
* **Print Server:** กล่อง TV Box X96 (Amlogic S905X, RAM 1 GB, ROM 8 GB) บูต Armbian (Debian Trixie, kernel `6.18.66-ophub`) จาก USB Flash Drive
* **เครือข่าย:** เชื่อมต่อสาย LAN ภายในวงแลน (`192.168.0.191`) เปิดใช้งาน **CUPS** (พอร์ต `631`) และ **Avahi** (mDNS / AirPrint / Mopria)
* **เครื่องพิมพ์:** Brother HL-1210W (GDI/HBP ไม่มีพอร์ต LAN ในตัว) เชื่อมต่อผ่านสาย USB
  * **Device URI:** `usb://Brother/HL-1210W%20series?serial=E74264B2N306820`
  * **PPD / Filter ที่ใช้งาน:** `/usr/share/ppd/cupsfilters/pxlmono.ppd` (`gstopxl`)

---

### 2. สรุปขั้นตอนและปัญหาที่พบระหว่างติดตั้ง

1. **ติดตั้งไดรเวอร์ `printer-driver-brlaser` แล้วไม่พบ PPD ตรงรุ่น**
   * แม้จะติดตั้ง `printer-driver-brlaser (6.2.7-1)` สำเร็จ แต่คำสั่ง `lpinfo -m` ไม่พบ PPD ของ `HL-1210W` หรือ `brlaser`
   * **วิธีแก้:** ค้นหา PPD ที่มีจริงในระบบ (`find /usr/share/ppd -type f`) และเลือกใช้ `/usr/share/ppd/cupsfilters/pxlmono.ppd` แทน

2. **สร้างคิวพิมพ์และเปิดแชร์ในวงแลน**
   ```bash
   sudo lpadmin -p Brother_HL-1210W -E \
     -v "usb://Brother/HL-1210W%20series?serial=E74264B2N306820" \
     -P /usr/share/ppd/cupsfilters/pxlmono.ppd \
     -o printer-is-shared=true \
     -o media=A4

   sudo cupsctl --remote-admin --remote-any --share-printers
