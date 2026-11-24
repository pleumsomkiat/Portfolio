# Unitree G1 / R1 Thai Voice Chatbot

เว็บแชตภาษาไทยที่ใช้ Next.js และ FastAPI ถอดเสียงด้วย faster-whisper ใช้คำตอบที่เตรียมไว้หรือ Ollama แล้วอ่านคำตอบด้วย Edge TTS

- [ติดตั้งและเริ่มใช้งาน](README.th.md) ใช้ Ubuntu 22.04, Python 3.10 และ Node.js 20.9 ขึ้นไป ตั้งค่าจาก `backend/.env.example` และ `frontend/.env.example`
- [จุดเริ่มต้นสำหรับทำ R1 ต่อ](README.th.md#ส่งต่อเพื่อพัฒนา-r1) ใช้เว็บและระบบเสียงร่วมกันได้ ส่วนไคลเอนต์ส่งเสียงกับท่าทางต้องตรวจตามรุ่นย่อยของ R1
- [ซ้อมท่าสวัสดีในตัวจำลอง](simulator/README.md) มีท่าที่เซฟเป็น JSON และคลิปตัวอย่างใน `backend/data`

บน Windows เปิดเว็บและ backend จากโฟลเดอร์โปรเจกต์ด้วย PowerShell

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/server.ps1 -Action Start -Wait
```

เปิด <http://localhost:3000> แล้วลองพูด “สวัสดี G1” หรือ “R1 สูงเท่าไหร่” เว็บจะรอให้เสียงดังเกินเสียงพื้นหลังต่อเนื่องก่อนส่งไปตรวจเสียงพูด

การส่งเสียงออกลำโพงหุ่นยังรอตรวจบนเครื่องจริง ตั้ง `ROBOT_AUDIO_ENABLED=false` ไว้ระหว่างทดสอบเว็บ ตัวจำลองและท่าไหว้ในเว็บใช้สำหรับดูตัวอย่างบนคอม

ความคืบหน้าเพิ่มเติมอยู่ใน [PROJECT_STATUS.md](PROJECT_STATUS.md) และ [Issue #1](https://github.com/pleumsomkiat/Portfolio/issues/1)
