### ลักษณะ
เป็น method ที่บรรยาย หรืออธิบาย

### สาเหตุ
Comment มักเกิดจาก Code ที่ยากจะทำความเข้าใจ เพื่อช่วยอธิบาย Code ให้กับคนอื่นที่จะมา Maintain Code ในภายหลังเข้าใจ ในกรณีนี้ Comment เป็นเหมือนน้ำหอมที่กลบกลิ่นเหม็นที่อาจแก้ได้
> **Comment ที่ดีสุดคือการตั้งชื่อ method หรือ class ให้สื่อความหน้าที่ของมัน**

ถ้าหากว่า Code ส่วนไหนยากที่จะเข้าใจหากไม่มี Comment  ควรปรับโครงสร้าง Code ให้ดีขึ้น และสามารถเข้าใจได้โดยไม่ต้องใช้ Comment


### วิธีแก้ไข
* หาก comment มีจุดประสงค์เพื่ออธิบาย expression ซับซ้อน ควรแบ่ง expression ออกเป็น expression ที่เข้าใจได้ง่ายโดยใช้ [Extract Variable](https://sourcemaking.com/refactoring/extract-variable)
* หาก comment อธิบายส่วนของโค้ดส่วนนั้นสามารถเปลี่ยนเป็นชื่อ method ใหม่ได้โดยใช้ [Extract Method](https://sourcemaking.com/refactoring/extract-method) ก็ให้ใช้ชื่อ method นั้นแทน comment
* หากใช้วิธีตามข้อบนแล้ว แต่ยังคงจำเป็นต้อง comment ว่า method ทำอะไร ให้ตั้งชื่ method ที่อธิบายตัวเองได้ ใช้วิธี [Rename Method](https://sourcemaking.com/refactoring/rename-method)
* หาก comment นั้นมีเพื่อบอกสถานะที่จำเป็นสำหรับการทำงานของ method ให้ใช้ [Introduce Assertion](https://sourcemaking.com/refactoring/introduce-assertion) แทน


### ผลที่ได้
code จะใช้งานง่ายและชัดเจนยิ่งขึ้น

