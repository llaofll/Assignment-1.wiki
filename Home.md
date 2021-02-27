# ** **การใช้งาน jenkins ร่วมกับ github** **
# _*ขึ้นตอนการติดตั้ง jenkins*_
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
# _*ทำให้ Jenkins สามารถ Pull code จาก GitHub ได้*_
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
