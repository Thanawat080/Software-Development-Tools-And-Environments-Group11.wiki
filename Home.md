` Matching post or user เป็นfeature สำหรับ การ matching กับ post or user กับ tag ที่ user เพิ่มลงไป เพื่อง่ายต่อการค้นหา post หรือ user ที่มีปัญหาที่คล้ายกับตัว user เอง `
* ### User flow
   ![User flow](https://media.discordapp.net/attachments/933351742496710728/937635630412886016/unknown.png?width=1106&height=151)
  > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดปุ่มโปรไฟล์เพื่อเปิดเข้าไปยังหน้าโปรไฟล์หลักของตนเอง
   > * ผู้ใช้กดปุ่มแก้ไขโปรไฟล์เพื่อเปิดหน้าแก้ไขโปรไฟล์และเพิ่ม tag ที่ตนเองสนใจลงไป
   > * เมื่อเพิ่ม tag ที่สนใจเสร็จสิ้นผู้ใช้ทำการกดปุ่มยืนยันและกลับมาที่หน้าโปรไฟล์พร้อมกับ tag ที่ user สนใจมาโชว์ยังหน้า profile
   > * ผู้ใช้กดกลับไปยังหน้า Home เพื่อดู post หรือ user ที่ matching กับ tag ที่ user ใส่ลงไป
* ### UI flow
    ### Home Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Profile Page
   ![ui flow](https://www.img.in.th/images/93402e12326b454f1db72b438dd44366.png)
   ### Edit Profile Page
   ![Edit](https://www.img.in.th/images/55566e88a3e05c34eea98991d8f7818a.png)

* ### Acceptance test
   | case no | case name | case description |input : Tag(length <= 20)|expected result |
   |------------- |------------- |------------- |------------- |------------- |
   | 1  |show success|show success|ออกกำลังกายลดต้นขา|หน้า home โชว์ user หรือ post ที่มีการพูดถึงเกี่ยวกับการออกกำลังกายลดต้นขา|
   | 2  |edit fail|เพิ่ม tag เกิน20ตัวอักษร|ออกกำลังกายเพื่อลดหน้าท้อง|aleart message: tag เกิน 20 ตัวอักษร|
   | 3  |edit fail|ใส่ tag เป็น space bar|" "|aleart message: เตือนว่าให้ใส่ tag|
* ### Technical
  ### Frontend
  ![ui flow](https://www.img.in.th/images/4da535ff74ac098341e09c541d4932aa.png)
  ### พัฒนาโดยใช้ vue
   ### Home.js (หน้า Home)
       หน้า home ในflowของ create post ส่วนประกอบหลักๆจะมีhearderที่มีlogoของเว็ป body ที่มีหัวข้อของโพสที่userแต่ละคนโพสไว้
       right-menu มีปุ่มเพื่อกดไปยังหน้า createpost
   ### CreatePost.js (หน้าสร้างโพส)
       หน้าสร้างโพสส่วนที่ต้องทำคือ body ที่มี textinput ให้ใส่หัวข้อโพส textfield ให้ใส่รายละเอียด button 3ปุ่ม ได้แก่
       1.ปุ่มสำหรับเพิ่มรูปภาพประกอบ 2.ปุ่มสำหรับกดยืนยันการสร้าโพส 3.ปุ่มสำหรับยกเลิกการสร้างโพส 