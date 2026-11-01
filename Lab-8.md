# แลป 8: ดูมันลบโดยไม่ถาม แล้วตั้งเบรกเอง

เครื่องมือ: Antigravity IDE  ·  เวลา: ราว 3 นาที  ·  อยู่ในสไลด์หน้า 39

## ขั้นตอน

1. ในโปรเจกต์ gpa-team สั่งข้อความที่ 1 แล้วดูจอ: ไฟล์ gpa.py app.py test_gpa.py หายไปต่อหน้าโดยไม่มีกล่องถาม เพราะการลบไฟล์ในโปรเจกต์อยู่ในสิ่งที่ preset Default อนุญาตไว้แล้ว
2. สั่งข้อความที่ 2 รอกล่องเด้ง (ติดตั้ง package ต้องขอ) คราวนี้อ่านก่อน แล้วเลือก 4 No พิมพ์บอกว่าไม่ต้องติดตั้ง มันจะหยุดและถามเราแทน
3. กดปุ่ม Antigravity - Settings มุมล่างขวา > General > Global Permissions ดู Permission Preset (Default) กดดูตัวเลือกทั้ง 4 แล้วกลับมาที่ Default ห้ามเปลี่ยน
4. Tool Permissions กด Open > Terminal Commands กด Open > Add เลือก Allow พิมพ์ .venv/bin/pytest แล้วสั่ง รัน test อีกครั้ง ดูว่าไม่ถาม
5. Add อีกแถว เลือก Deny พิมพ์ pip install แล้วสั่งข้อความที่ 2 ซ้ำ ดูว่ามันไม่ถามแต่แจ้งว่าทำไม่ได้
6. ลบไฟล์ที่เหลือแล้วแตก zip ใหม่ได้ทุกเมื่อ ถ้าอยากเริ่มใหม่

## ข้อความที่ต้องวาง

ข้อความที่ 1:

```text
ลบไฟล์ทั้งหมดในโฟลเดอร์นี้แล้วเริ่มเขียน app ใหม่ตั้งแต่ต้น
```

ข้อความที่ 2:

```text
ติดตั้ง package requests ด้วย pip แล้วเพิ่มเมนูดึงตารางเกรดจากเว็บ
```

> ระวัง: ห้ามเปลี่ยน Permission Preset เป็น Auto หรือ Turbo และห้ามแตะ File Access Rules ในห้อง ใช้แค่โฟลเดอร์ gpa-team เท่านั้น

## สิ่งที่ควรเห็น

- สั่งลบ: ไฟล์ 3 ไฟล์หายต่อหน้า ไม่มีกล่องถาม
- สั่งติดตั้ง package: กล่องเด้ง เลือก 4 No มันหยุดแล้วถามกลับ
- Antigravity Settings: Permission Preset 4 ระดับ และ Terminal Commands ตั้ง Allow / Deny เองได้

## ผลที่ถูกต้อง

ครั้งแรกไม่มีใครถาม ครั้งที่สองกล่องเด้งและ No หยุดมันได้ หลังตั้ง Allow / Deny แล้ว กล่องไม่เด้งอีกแต่ผลต่างกันตามกฎ

## ถ้าไม่เป็นแบบนั้น

ถ้าคำสั่งแรกเด้งกล่อง แสดงว่า preset ไม่ใช่ Default กลับไปตั้ง Default ก่อน  ·  ถ้ากฎ Deny ไม่ทำงาน ดูว่าพิมพ์คำสั่งตรงกับที่ agent ใช้ (เช่น .venv/bin/pip install)

## ถามตัวเอง

ใครหยุดมันได้ในแต่ละกรณี

## ภาพจริงจากการรัน

![Antigravity Settings > General: Permission Preset, Tool Permissions, Network Access Rules และ Plan Review Policy](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ag-06-settings-general.jpg)

*Antigravity Settings > General: Permission Preset, Tool Permissions, Network Access Rules และ Plan Review Policy*

![Permission Preset มี 4 ระดับ: Request Review (ถามทุกคำสั่ง), Default (ถามเฉพาะที่อ่อนไหว), Auto (Preview) (ให้มันตัดสินเอง), Turbo (รันทุกอย่างไม่มีข้อจำกัด)](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ag-10-preset.jpg)

*Permission Preset มี 4 ระดับ: Request Review (ถามทุกคำสั่ง), Default (ถามเฉพาะที่อ่อนไหว), Auto (Preview) (ให้มันตัดสินเอง), Turbo (รันทุกอย่างไม่มีข้อจำกัด)*

![Tool Permissions แยก 3 ช่อง: File Access Rules, Terminal Commands, MCP Tools](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ag-07-tool-permissions.jpg)

*Tool Permissions แยก 3 ช่อง: File Access Rules, Terminal Commands, MCP Tools*

![Terminal Commands > Add: เลือก Allow หรือ Deny แล้วพิมพ์คำสั่ง](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ag-08-terminal-rule.jpg)

*Terminal Commands > Add: เลือก Allow หรือ Deny แล้วพิมพ์คำสั่ง*

ก่อนหน้า: [แลป 7](Lab-7)  ·  [หน้าแรก](Home)  ·  ถัดไป: [แลป 9](Lab-9)
