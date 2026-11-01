# แลป 9: ตกลงกันก่อนลงมือ: ให้มันเขียนแผนมาให้อ่านก่อนแตะ code

เครื่องมือ: Antigravity IDE  ·  เวลา: ราว 1 นาที  ·  อยู่ในสไลด์หน้า 41

## ขั้นตอน

1. เปิด Antigravity Settings > General ดูว่า Plan Review Policy เป็น Always Ask (ค่าเริ่มต้น) ไม่ต้องเปลี่ยน
2. ในช่องแชทพิมพ์ / แล้วเลือก plan จะได้ chip plan นำหน้าข้อความ
3. พิมพ์โจทย์ด้านล่างต่อท้าย chip แล้วส่ง
4. รอการ์ด Plan Export Csv อ่านแผน (แก้ได้ถ้าอยากเปลี่ยน) แล้วกด Proceed มันถึงเริ่มแก้ไฟล์

## ข้อความที่ต้องวาง

ข้อความ (หลัง chip plan):

```text
เพิ่มเมนู export รายการวิชาเป็น CSV พร้อม test
```

## ผลที่ถูกต้อง

ได้ artifact plan_export_csv.md กับการ์ด Plan Export Csv ภายในราว 20 วินาที agent หยุดรอจนกว่าจะกด Proceed

## ถ้าไม่เป็นแบบนั้น

ถ้ามันลงมือแก้ไฟล์ทันทีโดยไม่มีแผน แสดงว่า chip plan หลุดหรือ Plan Review Policy ไม่ใช่ Always Ask พิมพ์ว่า เขียนแผนมาให้ดูก่อน ยังไม่ต้องแก้ไฟล์

## ภาพจริงจากการรัน

![/plan ของจริง: 16 วินาที ได้ artifact plan_export_csv.md กับการ์ด Plan Export Csv แล้วหยุดรอปุ่ม Proceed](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ag-09-plan.jpg)

*/plan ของจริง: 16 วินาที ได้ artifact plan_export_csv.md กับการ์ด Plan Export Csv แล้วหยุดรอปุ่ม Proceed*

ก่อนหน้า: [แลป 8](Lab-8)  ·  [หน้าแรก](Home)
