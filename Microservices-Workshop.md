### Microservices Workshop (Design -> Develop -> Deploy)

### เป้าหมาย
Microservices architecture เป็นอีกแนวคิดหนึ่งสำหรับการออกแบบและพัฒนา software
ซึ่งทำการแบ่งส่วนการทำงานของ software ออกเป็นส่วนการทำงานเล็ก ๆ
เพื่อช่วยทำให้แต่ละส่วนการทำงานเป็นอิสระต่อกัน 
สามารถ deploy และรองรับการขยายตัวได้อย่างอิสระ

ใน course นี้จะอธิบายให้เข้าใจว่า
Microserivices คืออะไร
ทำไม Microservices จึงได้รับความนิยม
Microservices ช่วยแก้ไขปัญหาและมีประโยชน์อย่างไร
ตลอดจนข้อเสียต่าง ๆ ที่ต้องรับมือจากการนำ Microservices มาปรับใช้งาน

จากนั้นใน course จะมีการลงมือทำ workshop 
เพื่อออกแบบ พัฒนาและ deploy ระบบงาน
ตลอดจนเรื่องของการ maintain และ monitoring ระบบงาน

### กลุ่มเป้าหมาย
* Software Developer/Programmer
* Software Analyst
* Software Architect
* Operation/Infrastructure


### Duration
* 2-3 Days
* 70% Workshop (design + develop + deploy)
* 30% Theory


### Tools
* Docker
* Kubernetes (optional)

### Course Outlines

* **Design**
    * Evolution of Architecture
      * Monolith
      * Tier/Layer
      * Service-Oriented Architecture (SOA)
      * Microservices
      * Function-as-a-Service (FaaS)
    * Why we need Microservices ?
    * Basic of Microservices
      * Benefits
      * Charactieristics
      * Tradeoff
    * Problem/Challenge of Microservices
    * How to break/isolate services into Microservices ?
    * Communication between services ?
      * Synchronous (Request-Response Model)
      * Asynchronous (Observer/Event)
    * Workshop :: design your services  

* **Develop (Java or Go or NodeJS)**
    * การติดตั้งและ setup เครื่องมือในการพัฒนา
    * Testing Microservices Strategy
      * Unit testing
      * Integration testing
      * Component testing
      * Contract testing
      * End-to-End testing
    * Workshop :: Develop your service

* **Deploy**
    * Deployment strategy
      * Bigbang deployment
      * Canary deployment
      * Blue-green deployment
    * Concerns
      * Loggings
      * Tracings
      * Metrics
      * Security
    * Workshop :: Deploy your service