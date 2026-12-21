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

สรุปบทเรียนภาคปฏิบัติการแก้ปัญหา Brother HL-1210W บนกล่อง X96 (Armbian) ไว้เป็น Markdown พร้อมก๊อปแปะขึ้น repo gwagk/armbian-on-x96 บน GitHub ได้เลยงับ:Markdown# บันทึกบทเรียนภาคปฏิบัติ: ตั้งค่า Brother HL-1210W บน Armbian (X96)

## 1. สภาพแวดล้อมระบบ (Environment)
* **Print Server:** กล่อง TV Box X96 (Armbian / Linux)
* **Static IP:** `192.168.0.191/24` (Gateway `192.168.0.1`, Interface `eth0` / `Wired connection 1`)
* **Printer:** Brother HL-1210W (GDI / Host-based laser printer เชื่อมต่อผ่าน USB)
* **Client Devices ที่ทดสอบผ่าน:** Ubuntu (`ubuntu-nuc`), Windows (Intel NUC), iPhone (AirPrint), Samsung Galaxy S22 (Default Print Service)

---

## 2. ปัญหาหลักที่พบและวิธีแก้ที่ได้ผลจริง (Root Causes & Fixes)

### ปัญหาที่ 1: ไดรเวอร์ `pxlmono` ส่งงานไม่ออก / คิวค้าง
* **สาเหตุ:** Brother HL-1210W เป็นเครื่องพิมพ์แบบ GDI/Host-based ไม่รองรับชุดคำสั่ง PCL/PS ทั่วไป
* **วิธีแก้:** เปลี่ยนมาใช้ไดรเวอร์ **`printer-driver-brlaser`** (`drv:///brlaser.drv/br1200.ppd`) และตั้งค่าหน้ากระดาษเป็น `A4`
  ```bash
  sudo lpadmin -p Brother_HL-1210W -m "drv:///brlaser.drv/br1200.ppd" -o media=A4
  sudo cupsenable Brother_HL-1210W
  sudo cupsaccept Brother_HL-1210W
ปัญหาที่ 2: โมดูล usblp แย่งพอร์ต USB กับ CUPSสาเหตุ: Kernel โหลดโมดูล usblp มาจับพอร์ต USB ทำให้ CUPS เข้าถึงเครื่องพิมพ์ไม่ได้หรือค้างหลังรีบูตวิธีแก้: ถอดโมดูลออกและสร้างไฟล์ Blacklist ถาวรBashsudo rmmod usblp 2>/dev/null || true
echo "blacklist usblp" | sudo tee /etc/modprobe.d/blacklist-usblp.conf
sudo systemctl restart cups
ปัญหาที่ 3: กลัว IP เปลี่ยนหลังรีบูต / ไฟดับวิธีแก้: ล็อก Static IP ที่ 192.168.0.191/24 ผ่าน nmcli บนกล่อง Armbian โดยตรง (ไม่ต้องไปแก้ DHCP Reservation ในเราเตอร์)Bashsudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.0.191/24
sudo nmcli con mod "Wired connection 1" ipv4.gateway 192.168.0.1
sudo nmcli con mod "Wired connection 1" ipv4.dns "1.1.1.1 8.8.8.8"
sudo nmcli con mod "Wired connection 1" ipv4.method manual
sudo nmcli con up "Wired connection 1"
3. การตั้งค่าและข้อสังเกตฝั่งเครื่องลูกข่าย (Client Notes)ระบบปฏิบัติการวิธีเชื่อมต่อหมายเหตุจากการใช้งานจริงUbuntu (ubuntu-nuc)IPP: ipp://192.168.0.191:631/printers/Brother_HL-1210Wอาจเห็น 2 คิวซ้ำ (_X96 กับ _armbian) แนะนำลบเหลือคิวเดียวที่เทสต์แล้วตรง A4Windows (Intel NUC)กด Add device ที่ Brother_HL-1210W @ armbianอย่าเลือกตัว [c894023c3f76] ซึ่งเป็น Wi-Fi Direct เดิมของเครื่องพิมพ์iPhone (iOS)AirPrint อัตโนมัติ (ต่อ Wi-Fi วง 192.168.0.x)แคช mDNS/Bonjour ดีมาก จำชื่อเครื่องพิมพ์ได้เร็ว ไม่ต้องสแกนใหม่บ่อยAndroid (Samsung S22)Default Print Service (192.168.0.191)แอนดรอยด์เวอร์ชันเก่ามักไม่จำรายการเครื่องพิมพ์ ต้องรอสแกนใหม่ทุกครั้ง4. บทเรียนสำคัญ (Lessons Learned)รันคำสั่งให้ถูกเครื่อง: ระวังสับสนชื่อคิวระหว่างแท็บ SSH (gwagk@armbian) กับเครื่อง Client (gwagk@ubuntu-nuc)Blacklist usblp คือหัวใจ: สำหรับเครื่อง Brother ตระกูล GDI บน Linux/Armbian ต้องล็อก blacklist usblp ไว้เสมอ ไม่อย่างนั้นหลังรีบูตจะกลับมาพังอีกพฤติกรรมมือถือต่างกันชัดเจน: iOS จำแคช AirPrint ได้ฉลาดกว่า ขณะที่ Android รุ่นเก่าถ้าจะให้ไวควรลงแอปอย่าง Mopria Print Service แล้วล็อก IP 192.168.0.191 เอง
