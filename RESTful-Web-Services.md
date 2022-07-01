## 📖Theory
REST เป็น "รูปแบบสถาปัตยกรรม" ที่ใช้ประโยชน์จากเทคโนโลยี Web protocol เพื่อใช้ในการสร้าง Web Service ในขณะที่ RESTful คือ Web Service ที่ใช้ REST เป็น Architecture ประกอบไปด้วย Client และ Server

### 👷🏼‍♂️REST Architecture Properties

1. Performance - ทำงานได้ดี
2. Scalability - ขยายออกเพื่อรองรับงานที่หนักขึ้น
3. Simplicity - ไม่ซับซ้อน
4. Modifiability - แก้ไขได้ง่าย
5. Visibility - เห็นการทำงานได้อย่างชัดเจน
6. Portability - ย้ายไปทำงานบน Environment อื่นได้ง่าย
7. Reliability - การทำงานล้มเหลวยาก

### 🌏Architectural constraints of RESTful API

1. Client-server architecture - Client ไม่จำเป็นต้องรู้ Logic ของ Server
2. Statelessness - ทำงานลักษณะ Request-Response
3. Cacheability - สามารถ cache response ได้ การ Response จะต้องสามารถกำหนดได้ว่าจะ Cache หรือไม่
4. Layered system - ทำงานเป็น Heirachy โดยกำหนดแต่ละ Level ด้วยลักษณะการทำงาน
5. Code on demand (optional) - ไม่พยายาม encrypt วิธีการเรียกใช้งานเพื่อเปิดโอกาสให้นำไปพัฒนาเป็น code ใหม่ได้
6. Uniform interface - มีการอธิบาย interface ที่ใช้รับ-ส่งข้อมูลอย่างชัดเจน
   1. **Identification of resources** - You use the URI (IRI) standard to identify a resource. In this case, a resource is a web document.
   2. **Manipulation of Resources Through Representations** - You use the HTTP standard to describe communication. So for example GET means that you want to retrieve data about the URI-identified resource. You can describe an operation with an HTTP method and a URI.
   3. **Self-descriptive Messages** - You use standard MIME types and (standard) [RDF vocabs](https://developer.mozilla.org/en-US/docs/Glossary/RDF) to make messages self-descriptive. So the client can find the data by checking the semantics, and it doesn't have to know the application-specific data structure the service uses.
   4. **Hypermedia as the Engine of Application State (HATEOAS)** - You use hyperlinks and possibly [URI templates](https://en.wikipedia.org/wiki/URI_Template) to decouple the client from the application-specific URI structure. You can annotate these hyperlinks with semantics e.g. [IANA link relations](https://www.iana.org/assignments/link-relations/link-relations.xhtml), so the client will understand what they mean.

อ่านต่อสำหรับสายลึก 👉🏼👉🏼 [Fielding, Roy Thomas, _Architectural Styles and
the Design of Network-based Software Architectures_, Doctoral dissertation, University of California, Irvine, 2000.](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)

> Source: [Sakul Montha, _REST กับ RESTful API ต่างกันนะรู้ยัง_,Jun 1, 2019, Medium](https://iamgique.medium.com/2c70c42990e3)
> and [_What is the code-on-demand constraint, and why is it an optional constraint?_, restcookbook](https://restcookbook.com/Basics/codeondemand/)
> and [Parzh from Ukraine, _REST - What exactly is meant by Uniform Interface?_, Sep 25, 2014, Stack Overflow](https://stackoverflow.com/questions/25172600)

## 💯Practice

Not REST (ps. it actually is RPC style)
```
POST /inventory HTTP/1.1
{
  "NewItem": {
    "name": "new item",
    "price": "9.99",
    "id": "1001"
  }
}

POST /inventory HTTP/1.1
{
  "ItemRequest": {
    "id": "1001"
  }
}
```

REST (using HTTP verbs to correspond directly to the activity on the data.)
```
POST /item HTTP/1.1
{
  "Item": {
    "name": "new item",
    "price": "9.99",
    "id": "1001"
  }
}

GET /item/1001 HTTP/1.1  
```