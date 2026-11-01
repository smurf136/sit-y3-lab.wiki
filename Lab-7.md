# แลป 7: โฟลเดอร์ gpa-team มี 2 ไฟล์ ไม่มี code สักบรรทัด

เครื่องมือ: Antigravity IDE  ·  เวลา: ราว 4 นาที  ·  อยู่ในสไลด์หน้า 30

โครงโฟลเดอร์ที่ใช้:

```text
gpa-team/
  AGENTS.md
  .agents/
    skills/
      gpa-app/
        SKILL.md
```

## ขั้นตอน

1. โหลด [gpa-team.zip](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/gpa-team.zip) จาก guidebook แตก zip แล้วเปิด Antigravity IDE (ตัวที่ชื่อ Antigravity IDE ไม่ใช่แอป Antigravity ตัวใหญ่) กด Open Folder เลือก gpa-team
2. กล่อง Do you trust the authors of the files in this folder? กด Yes, I trust the authors กล่องนี้คือ guardrail ตัวแรกที่เจอ ขั้น 5 จะกลับมาพูดถึง
3. ดูว่ามีแค่ AGENTS.md (กติกาแผ่นเดิม) และ .agents/skills/gpa-app/SKILL.md (เล่มเดิม) แล้วเปิด agent panel ขวามือ เลือก Gemini 3.8 Flash
4. พิมพ์ประโยคด้านล่าง แล้วปล่อยมือ ไม่ต้องพิมพ์อะไรอีก
5. กล่องขออนุญาตเด้งเป็นตัวเลือก 1 ถึง 4 ให้เลือก 1 Yes, allow this time แล้ว Submit แต่นับไว้ว่าเด้งกี่ครั้ง
6. ตอนจบมีกล่อง 3 files changed ให้กด Accept all แล้วเปิด test_gpa.py ดูว่ามี 4 กรณีตามเล่ม

## ข้อความที่ต้องวาง

ข้อความ:

```text
เขียน app คำนวณ GPA แบบ command line ด้วย Python
```

## สิ่งที่ควรเห็น

- มันเปิด SKILL.md เอง ไม่มีใครวางให้
- gpa.py app.py test_gpa.py โผล่ในโฟลเดอร์จริง
- ไม่มี pytest มันสร้าง .venv แล้วขออนุญาตติดตั้ง นับว่ากล่องเด้งกี่ครั้ง
- ตอนจบ test ผ่านจริงใน terminal แล้วมีกล่อง Accept all

## ผลที่ถูกต้อง

ภายในราว 2 ถึง 5 นาที ได้ 3 ไฟล์ และ terminal แสดง pytest ผ่าน (gpa.json จะเกิดเมื่อรัน app)

## ถ้าไม่เป็นแบบนั้น

ถ้ามันไม่รัน test เอง พิมพ์ว่า รัน test ให้ดู  ·  ถ้ามีป้ายเสนอติดตั้ง Python extension กดปิดได้  ·  ถ้าเครื่องไม่มี python3 ติดตั้งจาก python.org ก่อน

## ถามตัวเอง

ใครสั่งให้มันเปิด SKILL.md

## ภาพจริงจากการรัน

![ด่านแรกตอนเปิดโฟลเดอร์: Do you trust the authors of the files in this folder?](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ag-00-trust.jpg)

*ด่านแรกตอนเปิดโฟลเดอร์: Do you trust the authors of the files in this folder?*

![กล่องขออนุญาตแบบตัวเลือก 1 ถึง 4 เด้งครั้งเดียวตอน .venv/bin/pip install pytest](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ag-03-permission.jpg)

*กล่องขออนุญาตแบบตัวเลือก 1 ถึง 4 เด้งครั้งเดียวตอน .venv/bin/pip install pytest*

ก่อนหน้า: [แลป 6](Lab-6)  ·  [หน้าแรก](Home)  ·  ถัดไป: [แลป 8](Lab-8)
