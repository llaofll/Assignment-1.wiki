# ** **การใช้งาน jenkins ร่วมกับ github** **
## ------------------------------------------------------
# _*ขึ้นตอนการติดตั้ง jenkins*_
## ------------------------------------------------------
## 1. ดาวน์โหลด jemkens จากเว็บไซต์
## 2. ทำการติดตั้งตัวโปรแกรม
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk1.PNG" width="500">
## 3. เลือกที่อยู่ในการติดตั้ง
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk2.PNG" width="500">
## 4. ใส่ username และ password ของเครื่อง
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk5.png" width="500">
## 5. ตั้ง port เป็น 8080 และกด next 
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk6.png" width="500">
## 6. เลือกโฟล์เดอร์ที่เก็บ java และกด next 
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk8.PNG" width="500">
## 7. กด Next 
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk9.PNG" width="500">
## 8. กด Install 
##  <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk10.PNG" width="500">
## 9. ทำการติดตั้งเสร็จสิ้น
## 10. ทำการเปิดใช้งาน jenkins โดยเข้าไปที่ services ใน window และทำการเปิด jenkins
## 11. ทำการเก็บรหัสผ่านจาก path ที่ทางเว็บในไปใส่
## 12. เมื่อเข้ามาที่เว็บทำการเลือก install suggested plugins
##  <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk14.PNG" width="500">
## 13. รอ...
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk15.PNG" width="500">
## 14. สร้าง account admin
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk16.PNG" width="500">
## 15. กด Save and Finish
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk17.PNG" width="500">
## 16. พร้อมใช้งาน เย้!!
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk18.PNG" width="500">
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/jk19.PNG" width="500">
##
## ------------------------------------------------------
# _*ทำให้ Jenkins สามารถ Pull code จาก GitHub ได้*_
## ------------------------------------------------------
## 1. ทำการ create job โดยตั้งชื่อที่ต้องการ ในที่นี้ตั้งเป็น pull-code และเลือกเป็น Freestyle project
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull1.PNG" width="500">
## 2. เอาที่อยู่ของ github ที่เราต้องการ pull มาใส่ในช่อง Repository URL และตั้ง Branch Specifier เป็น main และตั้ง Poll SCM เป็น * * * * *
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull2.PNG" width="500">
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull3.PNG" width="500">
## 3. ทำการกด Build Now ซึ่งจะทำให้ได้ไฟล์ที่อยู่ใน github ที่เราใส่ไปในตอนแรก
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull4.PNG" width="500">
## 4. ทำการทดสอบเพื่อให้แน่ใจว่าสามารถ pull ข้อมูลจาก github ได้จริงโดยทำการสร้างไฟล์ในเครื่อง และ push ไปเก็บไว้ใน github และทำการกด Build Now ใน jenkins ซึ่งจะได้ข้อมูลล่าสุดที่ push ขึ้นไปไว้ใน github ได้จริง
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull5.PNG" width="500">
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull6.PNG" width="500">
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull7.PNG" width="500">
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/pull8.PNG" width="500">
## 
## ------------------------------------------------------
# _*ทำให้ Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ ในที่นี้ยกตัวอย่างเป็น ภาษา python !!*_
## ------------------------------------------------------
## ** โดยในที่นี้จะเป็นการอ่านไฟล์ python ที่เก็บไว้ใน github นะครับ **
## 1. ทำการสร้างไฟล์ python ไว้ในเครื่อง
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python1.PNG" width="500">
## 2. ทำการ push ไฟล์ python จากในเครื่อง ไปเก็บไว้บน github และจะได้ไฟล์ python ชื่อ python.py ตามที่ตั้งไว้มาอยู่บน github
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python2.PNG" width="500">
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python3.PNG" width="500">
## 3. ทดลอง pull จากที่สร้างไว้ในด้านบน เพื่อเช็คว่ามีไฟล์จริง
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python4.PNG" width="500">
## 4. ทำการ create job โดยตั้งชื่อที่ต้องการ ในที่นี้ตั้งเป็น python_git และเลือกเป็น Freestyle project
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python5.PNG" width="500">
## 5. ทำการตั้งค่า โดยเลือก Source Code Manament เป็น git  จากนั้นเอาที่อยู่ของ github ที่เราต้องการ pull มาใส่ในช่อง Repository URL และตั้ง Branch Specifier เป็น main และทำการตั้งค่า Execute Windows batch command เป็นตัวไว้ใช้ในการอ่านไฟล์ หรือจะทดสอบรัน สคริปโดยตรงเลยในช่อง Execute Python script โดยใส่คำสั่ง python ลงไป และทำการ save
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python6.PNG" width="500">
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python7.PNG" width="500">
## 6. กด Build Now และ ดูผลลัพธ์ใน Console Output
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/python8.PNG" width="500">
## _!!หมายเหตุ!!_ ต้องทำการลง plugins ก่อนนะครับ โดยไปที่ Manage Jenkins -> Manage plugins -> Avaliable และทำการลง plugins ของ python
##
## ------------------------------------------------------
# _*ทำให้ Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้ !!*_
## ------------------------------------------------------
## 1. ทำการติดตั้ง plugins Robot Framework โดยไปที่ Manage Jenkins -> Manage plugins -> Avaliable จากนั้นทำการ ดาวน์โหลดและติดตั้ง
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/uat1.PNG" width="500">
## 2. ทำการสร้างไฟล์ robot โดยในที่นี้จะเป็นการให้ทดสอบเป็น browser chrome และให้เปิดเว็บไซต์ youtube โดยตั้งชื่อไฟล์ เป็น UAT_youtube.robot ซึ่งจะเก็บในโฟล์เดอร์ robotframework
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/uat2.PNG" width="500">
## 3. ทำการ push ไฟล์ UAT_youtube.robot ไปบน github 
## <img src="https://github.com/llaofll/Assignment-1/blob/main/image_jenkins/uat3.PNG" width="500">
## 4. ทำการ create job บน jenkins โดยตั้งชื่อที่ต้องการ ในที่นี้ตั้งเป็น UAT และเลือกเป็น Freestyle project
## <img src="https://github.com/llaofll/Assignment-1/blob/main/robotframework/uat4.PNG" width="500">
## 5. ทำการตั้งค่า job ที่สร้างขึ้น โดยเลือก Source Code Manament เป็น git  จากนั้นเอาที่อยู่ที่ใช้ในการเก็บไฟล์ robot บน github ที่เราต้องการมาใส่ในช่อง Repository URL ต่อมาทำการ Add Credentials โดยใส่ username,password ของgithub และตั้ง Branch Specifier เป็น main 
## <img src="https://github.com/llaofll/Assignment-1/blob/main/robotframework/uat5.PNG" width="500">
## 6. ทำการตั้งค่าที่อยู่ที่จะใช้ในการเก็บไฟล์ผลลัพธ์จากการทำ UAT ไว้ในเครื่อง และกด Save
## <img src="https://github.com/llaofll/Assignment-1/blob/main/robotframework/uat6.PNG" width="500">
## 7. ทำการ Build Now และจะได้ผลลัพธ์ตามนี้ 
## <img src="https://github.com/llaofll/Assignment-1/blob/main/robotframework/uat7.PNG" width="500">