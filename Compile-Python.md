# ขั้นตอนการประมวลผลภาษาไพธอน

1. ไปที่หน้า Dashboard และเลือกที่เมนู New Item

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/newItem.png)

2. ตั้งชื่อ Item และกดเลือกที่ Freestyle Project

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/pythonItem.png)

3. หน้า Build ให้เลือกตามระบบปฏิบัติการของตนเอง โดยในกรณีนี้จะเลือก Execute Windows batch command และกด save

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/pyExecute.png)

4. เลือกเมนู Build Now และรอจนกว่าจะประมวลผลเสร็จสิ้น โดยสังเกตุจาก Build History

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/pyBuildNow.png)

5. จากนั้นกดเลือกที่วงกลมสีฟ้า และไปที่ Console Output จะพบกับผลลัพธ์ในการ Compile 

![](https://github.com/asa-darlene/Assignment-1/blob/main/image_jenkins/pyResult.png)