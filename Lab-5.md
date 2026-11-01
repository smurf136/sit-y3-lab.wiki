# แลป 5: เพิ่มสารบัญบรรทัดเดียว มันเรียกเครื่องมือเอง

เครื่องมือ: Google AI Studio  ·  อยู่ในสไลด์หน้า 23

## ขั้นตอน

1. แผง Run settings > Tools เปิด Function calling แล้วกด Edit
2. เลือกแท็บ Code Editor วาง JSON ด้านล่าง กด Save
3. เปิด System instructions ชุด กติกาทีม แก้ประโยคท้ายสารบัญเป็น: ก่อนเริ่มงานใด ถ้ามีคู่มือที่ตรงกับงาน ให้เรียกเครื่องมือ read_skill ด้วยชื่อคู่มือนั้น แล้วรอผล ห้ามเริ่มทำจนกว่าจะได้คู่มือ ถ้าไม่มีคู่มือที่ตรง ให้ทำงานได้เลย
4. กด + เปิดแชทใหม่ สั่งโจทย์เดิม
5. มันจะเรียก read_skill {"name": "gpa-app"} และเปิดกล่อง Enter a function response วางเล่ม gpa-app ลงไป กด Send
6. ลองสั่ง เขียน function Python แปลงเมตรเป็นฟุต มันต้องไม่เรียก read_skill

## ข้อความที่ต้องวาง

Function declaration (วางใน Code Editor):

```text
[{"name": "read_skill", "description": "อ่านคู่มือเฉพาะงาน (skill) ทั้งเล่มจากชั้นหนังสือของทีม ใช้เมื่อสารบัญใน System instructions มีคู่มือที่ตรงกับงานที่ได้รับ ต้องเรียกก่อนเริ่มทำงานนั้น", "parameters": {"type": "object", "properties": {"name": {"type": "string", "description": "ชื่อคู่มือตามสารบัญ เช่น gpa-app"}}, "required": ["name"]}}]
```

## ผลที่ถูกต้อง

เห็นกล่องเรียกเครื่องมือพร้อม argument ก่อน code และโจทย์ที่ไม่มีเล่มตรงไม่เรียกเครื่องมือ

## ถ้าไม่เป็นแบบนั้น

Function declaration จะติดอยู่กับ AI Studio ข้ามแชทใหม่ได้ ไม่ต้องประกาศซ้ำ แต่ถ้าเปิด Code execution ค้างอยู่ Function calling จะเปิดไม่ได้ ปิด Code execution ก่อน

## ภาพจริงจากการรัน

![AI Studio (1 พ.ย. 2026) เรียก read_skill พร้อม argument gpa-app ที่ 380 token แล้วเปิดกล่อง Enter a function response รอให้พี่ส่งเล่ม](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ais-01-function-call.jpg)

*AI Studio (1 พ.ย. 2026) เรียก read_skill พร้อม argument gpa-app ที่ 380 token แล้วเปิดกล่อง Enter a function response รอให้พี่ส่งเล่ม*

ก่อนหน้า: [แลป 4](Lab-4)  ·  [หน้าแรก](Home)  ·  ถัดไป: [แลป 6](Lab-6)
