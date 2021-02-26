# ขั้นตอนการติดตั้ง Jenkins
1. เข้าไปโหลด Jenkins ที่ [Jenkins Download](https://www.jenkins.io/download/)

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/download.png)

2. ไปที่โฟลเดอร์ที่เก็บไฟล์ **jenkins.war** และทำการเปิด Command line จากนั้นพิมพ์ `java -jar jenkins.war` และกด **Enter**

3. รอจนดาวน์โหลดเสร็จ และได้รับ Password ในการเข้าใช้งาน Jenkins
  
![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/getPassword.png)

4. เปิดบราวเซอร์ และไปที่เว็ปไซต์ http://localhost:8080/ จากนั้นกรอกรหัสที่ได้จากการติดตั้งไฟล์ **jenkins.war** 

5. เลือกติดตั้ง Plugin ที่มีการแนะนำ

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/choose.png)

6. รอให้ระบบติดตั้ง Plugin ให้เรียบร้อย

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/gettingStart.png)

7. กด **skip and continues as admin** เพื่อเป็นการเลือกใช้ชื่อผู้ใช้เป็น admin และรหัสผ่านที่ได้จากข้อ 3.

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/createUser.png)

8. กดปุ่ม **Save and Finish**

9. กดปุ่ม **Start Using Jenkins** เพื่อเริ่มการทำงาน

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/startJenkins.png)

10. จากนั้นจะเข้าสู่หน้า Dashboard แสดงถึงการติดตั้งสำเร็จ

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/dashboard.png)