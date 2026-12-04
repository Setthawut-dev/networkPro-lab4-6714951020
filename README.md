# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายเสฎฐวุฒิ น้อยนอนเมือง 6714951020

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
ผลการทดสอบการทำงาน แบบฝึกหัดที่2 monitor
ภาพแสดงสถานะระบบตอนปกติ (Online)
Server Online
<img width="1919" height="1079" alt="Screenshot 2026-12-04 140858" src="https://github.com/user-attachments/assets/89ce1554-b77c-4a05-8bb9-62077dffd1f3" />


ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
Server Offline ```
<img width="1919" height="1079" alt="Screenshot 2026-12-04 141149" src="https://github.com/user-attachments/assets/89c73280-8944-4294-b6bd-dbf246bcb9b5" />


ผลการทดสอบการทำงาน แบบฝึกหัดที่1 load-balance
เรียก Sever1
<img width="1919" height="1079" alt="Screenshot 2026-12-04 140138" src="https://github.com/user-attachments/assets/d8aab6b0-3006-4f46-a662-200cb80ac7ea" />

เรียก Sever2
<img width="1917" height="1074" alt="Screenshot 2026-12-04 140146" src="https://github.com/user-attachments/assets/d5c3a1f3-ee03-47f5-b9f7-53cdbb562c64" />
