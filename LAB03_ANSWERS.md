# Lab 03 คำตอบ
ชื่อ-สกุล: กนกวรรณ แสนกล  รหัสนักศึกษา: 367402360001

## Q0
(วางผล git --version และ git config --list --global)
git version 2.56.1.windows.1

nser.name=Kanokwan sankol
user.email=kanokwan.sank@rmutsvmail.com
user.name=Kanokwan sankol
init.drfaultbranch=main
init.defaultbranch=main
pull.rebase=false
core.editor=code --wait

## Q1.1 ... Q5.2

## Q1.1
หลังใช้คำสั่ง patch ไฟล์ calc_restore.py จะมีค่า b = 7 เพราะคำสั่ง patch นำการเปลี่ยนแปลงจากไฟล์ change.patch ไปใช้กับไฟล์สำเนาเดิม

## Q1.2
- วิธีคัดลอกไฟล์: มีไฟล์หลายชุด ทำให้เปลืองพื้นที่และสับสนว่าไฟล์ใดเป็นเวอร์ชันล่าสุด
- วิธีแพตช์: หากมีการแก้ไขหลายครั้ง จะมีไฟล์แพตช์จำนวนมากและอาจเกิดปัญหาเมื่อนำไปใช้ผิดเวอร์ชัน
- ผู้ที่บอกเหตุผลในการแก้ไขแต่ละเวอร์ชันได้ คือผู้พัฒนาที่เป็นคนเขียนคำอธิบายการแก้ไข

## Q2.1
?? หมายถึงไฟล์ใหม่ที่ Git ยังไม่ได้ติดตาม ส่วน A หมายถึงไฟล์ใหม่ที่ถูกเพิ่มเข้า Staging Area แล้ว เพื่อเตรียม Commit

## Q2.2
git diff ใช้ตรวจสอบความแตกต่างของไฟล์ที่แก้ไขแต่ยังไม่ได้ Stage ส่วน git diff --staged ใช้ตรวจสอบความแตกต่างของไฟล์ที่ถูกเพิ่มเข้า Staging Area แล้ว

Git มี Staging Area เพื่อให้เลือกตรวจสอบและกำหนดไฟล์ที่จะบันทึกในแต่ละ Commit ได้

## Q2.3
Commit ID เกิดจากการคำนวณค่า Hash จากข้อมูลของ Commit ซึ่งใช้ระบุการเปลี่ยนแปลงแต่ละครั้ง ใน CI/CD สามารถใช้ระบุเวอร์ชันของโค้ดที่นำไปทดสอบหรือ Deploy ได้อย่างถูกต้อง

## Q3.1
git restore ใช้ยกเลิกการแก้ไขไฟล์ที่ยังไม่ได้ Commit ส่วน git revert ใช้ย้อนกลับการเปลี่ยนแปลงจาก Commit ที่เคยบันทึกไปแล้ว โดยสร้าง Commit ใหม่ขึ้นมา

## Q3.2
Commit ที่ผิดยังคงอยู่ใน git log เพราะ git revert ไม่ได้ลบประวัติเดิม แต่สร้าง Commit ใหม่เพื่อย้อนกลับการเปลี่ยนแปลง

ทีม DevOps นิยมใช้ revert เพราะไม่ทำให้ประวัติ Commit เดิมหายไป และปลอดภัยกว่าสำหรับ Branch ที่ทำงานร่วมกันหลายคน

## Q4.1
ข้อ 4.1 เป็น Fast-forward เพราะ Branch main ไม่มี Commit ใหม่ที่แยกออกจาก Branch feature/multiply ทำให้ Git สามารถเลื่อนตำแหน่ง Branch main ไปยัง Commit ล่าสุดได้โดยตรง

ส่วนข้อ 4.2 เกิด Merge Commit เพราะทั้งสอง Branch มีการ Commit แยกกัน ทำให้ Git ต้องรวมประวัติการเปลี่ยนแปลงเข้าด้วยกัน

## Q4.2
<<<<<<< HEAD หมายถึงโค้ดใน Branch ปัจจุบัน ส่วน ======= เป็นตัวแบ่งระหว่างโค้ดทั้งสองฝั่ง และ >>>>>>> fix/title หมายถึงโค้ดจาก Branch fix/title

Git ไม่สามารถเลือกได้เองว่าควรใช้โค้ดฝั่งใด เพราะทั้งสองฝั่งแก้ไขบรรทัดเดียวกัน จึงต้องให้ผู้พัฒนาตรวจสอบและเลือกแก้ไขด้วยตนเอง

## Q4.3
เมื่อ Push Branch feature/* ระบบ CI ควรทำงานเพื่อตรวจสอบโค้ดและรัน Test ก่อนนำไปรวมกับ main

เมื่อ Merge เข้า main ระบบ CI ควรตรวจสอบอีกครั้ง และหากผ่านการทดสอบจึงเข้าสู่ขั้นตอน CD เพื่อนำระบบไป Deploy

## Q5.1
ใน Local VCS หาก User B บันทึกงานทับงานของ User A อาจทำให้งานเดิมสูญหายได้

แต่ Git จะปฏิเสธการ Push เมื่อพบว่ามีการเปลี่ยนแปลงบน Remote ที่เครื่องของเรายังไม่มี ผู้ใช้จึงต้อง Pull เพื่อรวมงานก่อน Push อีกครั้ง ทำให้งานของทั้งสองเครื่องยังคงอยู่ครบ

## Q5.2
หมายความว่า Git เป็น Distributed VCS ที่แต่ละเครื่องมี Repository พร้อมประวัติ Commit และ Tag ของตนเองอย่างครบถ้วน

หาก GitHub ล่ม นักศึกษายังสามารถ Commit งานในเครื่องของตนเองได้ตามปกติ แต่ยัง Push หรือ Pull ไม่ได้จนกว่า GitHub จะกลับมาใช้งานได้

## Q6.1 ผล git log --oneline --graph --all --decorate
git log --oneline --graph --all --decorate
(
*   bee19eb (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/kanokwan2006/devops-lab03-367402360001
|\
| * ca474a0 feat: เพิ่มฟังก์ชัน power (จากเครื่อง B)
* | 7a2caa7 docs: ระบุเวอร์ชันล่าสุดใน README (จากเครื่อง A)
|/
*   dbc135f (tag: v1.1.0) Merge branch 'fix/title'
|\
| * 189b643 docs: เปลี่ยนชื่อเป็น Simple Calculator
* | bf76f57 docs: เปลี่ยนชื่อเป็น Python Calculator
|/
*   335d349 Merge branch 'feature/divide'
|\
| * d68bdc8 feat: เพิ่มฟังก์ชัน divide
* | f9a4b67 docs: เพิ่มชื่อผู้จัดทำ
|/
* a72b1b5 feat: เพิ่มฟังก์ชัน multiply พร้อมเทสต์
* 6fc9364 Revert "refactor: ปรับปรุง subtract"
* 284f78f refactor: ปรับปรุง subtract
* 80cbce1 (tag: v1.0.0) docs: เพิ่มวิธีรันเทสต์ใน README
* 6be9fc5 test: เพิ่ม unit test และ .gitignore
* 4294688 feat: เพิ่มฟังก์ชัน add และ subtract)

## Q6.2

เมื่อมีการ Push Commit ที่ทำให้การทดสอบผิดพลาดขึ้น GitHub Actions จะทำงานและรัน Unit Test โดยอัตโนมัติ หาก Test ไม่ผ่าน ระบบจะแสดงสถานะ Failed ทำให้ทีมทราบว่ามีปัญหาเกิดขึ้น

ทีมสามารถตรวจสอบได้ว่าใครเป็นผู้ Commit จากประวัติ Commit ใน GitHub โดยดูชื่อผู้ Commit และรายละเอียดการแก้ไข
