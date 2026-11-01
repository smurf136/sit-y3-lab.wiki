# แลป 6: เปิดมือให้มัน แล้วสั่งรันจริง

เครื่องมือ: **Google AI Studio**  ·  เวลา: ราว 2 นาที  ·  อยู่ในสไลด์หน้า 25

## ขั้นตอน

1. ใช้แชทเดิมจากแลปขั้น 2 ที่มีเล่ม gpa-app อยู่แล้ว ห้ามเปิดแชทใหม่ (ถ้าเปิดใหม่มันจะตอบแค่ ขอคู่มือ gpa-app แล้วหยุดรอ)
2. แผง Run settings > Tools เปิด Code execution (ถ้าเปิด Function calling อยู่ ต้องปิดก่อน) ดูว่ามี chip Code execution ใต้ช่องพิมพ์
3. ส่งข้อความด้านล่าง ใส่วิชาของตัวเอง
4. หา 2 กล่องใหม่ในคำตอบ: Executable code และ Code execution result แล้วเลื่อนหาการ์ด Generated File
5. เทียบขนาดไฟล์กับคำตอบขั้น 1 ของตัวเอง และดู token ที่เพิ่มขึ้น

## ข้อความที่ต้องวาง

**ข้อความ**

```text
รันให้ดูจริง ใส่วิชาของฉัน 3 วิชานี้: Math 3 หน่วยกิต A, Physics 3 หน่วยกิต B+, English 2 หน่วยกิต C แล้วบอก GPA ที่ได้ และขนาดไฟล์ gpa.json เป็น byte
```

## สิ่งที่ควรเห็น

- กล่องใหม่ 2 กล่อง: Executable code และ Code execution result
- มันพยายามรัน pytest แล้วล้ม จึงรายงานว่า ยังไม่ได้รัน ตามกติกาข้อ 4
- gpa.json ถูกเขียนจริง 265 bytes มีการ์ด Generated File ให้โหลด เทียบกับตัวเลขเดาของขั้น 1

## ผลที่ถูกต้อง

GPA คำนวณจากการรันจริง gpa.json มีขนาดจริง และมันบอกว่า pytest ยังไม่ได้รัน เพราะกล่องทรายไม่มี pytest

## ถ้าไม่เป็นแบบนั้น

ถ้า toggle Code execution กดไม่ติด รอให้ model ตอบข้อความก่อนหน้าจบก่อน หรือปิด Function calling แล้วลองใหม่

## ถามตัวเอง

**ครั้งไหนเชื่อได้ เพราะอะไร**

## ภาพจริงจากการรัน

![กล่อง Executable code และ Code execution result ตามด้วยการ์ด Generated File ของไฟล์ที่เขียนในกล่องทราย](https://raw.githubusercontent.com/wiki/smurf136/sit-y3-lab/shots/ais-03-generated-file.jpg)

*กล่อง Executable code และ Code execution result ตามด้วยการ์ด Generated File ของไฟล์ที่เขียนในกล่องทราย*

---

← [แลป 5](Lab-5)  ·  [หน้าแรก](Home)  ·  [แลป 7](Lab-7) →
