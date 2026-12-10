
# textkit (Lab 4)

เครื่องมือจัดการข้อความต่อยอดจาก Lab 3

## การติดตั้ง

1. ติดตั้ง Python 3.12 ขึ้นไป
2. สร้าง virtual environment: `python -m venv .venv`
3. เปิดใช้: `.venv\Scripts\Activate.ps1` (Windows) หรือ `source .venv/bin/activate` (macOS/Linux)
4. ติดตั้ง dependency: `python -m pip install -r requirements.txt`

## การตั้งค่า

คัดลอก `.env.example` เป็น `.env` แล้วใส่ค่า

- `API_KEY` key สำหรับบริการภายนอก (ขอจากผู้ดูแล ห้าม commit)
- `MAX_WORDS` จำนวนคำสูงสุดของ shorten
- `STUDENT_ID` รหัสนักศึกษา 11 หลัก

## การรัน

รันโปรแกรม:

```cmd
python main.py
```

ทดสอบ:

```cmd
pytest -v
```

## ผู้จัดทำ

69114540350 นาย ภานุพงศ์ บัวขันธ์
