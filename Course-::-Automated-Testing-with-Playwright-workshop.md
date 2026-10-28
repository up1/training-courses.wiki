# 1. Automated Testing with Playwright workshop for Web Application (UI testing)
* จำนวน 2 วัน 

## กลุ่มเป้าหมาย
* QA Engineers and SDETs
* Developers

## ความรู้พื้นฐานของผู้เรียนที่ต้องมี
* มีความรู้เข้าใจการใช้งาน Playwright พื้นฐานด้วยภาษา JavaScript/TypeScript

## Software requirements
* NodeJS
* VS Code

## Outline

### Day 1
* การจัดการ Advanced Locator Strategies และ Dynamic DOMs
  * ปัญหาการทดสอบเรื่องของ Flaky test(การทดสอบที่ไมม่เสถียร) และ Brittle test(การทดสอบที่เปราะบาง)
  * การจัดการและเลือกใช้งาน Locator strategies ที่ดี เพื่อลดปัญหา Brittle test
    * getByRole, getByLabel และ getByTestId
  * การจัดการ element ที่มีความซับซ้อน ด้วย .filter() และ .has()
  * ทำความเข้าใจการทำงานของ Auto-waiting Mechanics เพื่อลด Flaky test
* ปรับปรุงโครงสร้างของ test script ด้วยแนวคิด POM (Page Object Model)
  * ทำการออกแบบและวางแผนตามแนวคิด POM เพื่อช่วยให้ดูแลรักษา test script ได้ง่ายขึ้น
  * การจัดการ test fixture
  * การจัดการข้อมูลการทดสอบจากไฟล์ CSV และ JSON
* การจัดการ Authentication และ Multi-Context Management
  * การจัดการ state หรือ สถานะของการ authenticate/authorize เพื่อลดการทำงานซ้ำซ้อน
  * การออกแบบและสร้าง workflow สำหรับการทดสอบที่ดี
  * การจัดการ multiple-context ในการทดสอบ เช่น Admin ทำการ review/approve request ต่าง ๆ จากผู้ใช้งาน
    
### Day 2
* การจัดการเรื่อง Network Interception และ Mocking
  * รูปแบบในการดักจับหรือ intercept request ต่าง ๆ ที่ส่งออกจาก web browser เพื่อทำงานแก้ไข ผ่าน page.route()
  * ทำการจำลองการทำงานของ network ในสถานะต่าง ๆ เพื่อใช้ในการทดสอบ เช่น ทำงานช้า และ เกิดข้อผิดพลาด เป็นต้น
* ทำการทดสอบ Visual Regression Testing และ Component Testing
  * ทดสอบด้วยการ screenshot หน้าจอ หรือบาง component เพื่อเปรียบเทียบผลการทำงาน
  * การจัดการ dynamic element และ ขนาดของหน้าจอ
  * ทำการวิเคราะห์ปัญหาของความผิดพลาดต่าง ๆ ผ่าน Playwright Trace Viewer, timeline scrubbing, step-by-step DOM snapshots และ console logs
* การปรับแต่งค่าต่าง ๆ ของ Playwright เพื่อปรับปรุงความเร็วของการทดสอบ
  * การจัดการ multi-browser และ multi-environment
  * การ run แบบ parallel และ sharding
* การนำ AI มาใช้สำหรับการทดสอบ Web application ด้วย Playwright
  * การจัดการ context
  * การเขียนความต้องการในรูปแบบที่เป็นมาตรฐาน
  * ใช้ AI ในการตรวจสอบ และ สร้าง test script

# 2. Automated Testing with Playwright workshop for REST API (API testing) (Optional)
* จำนวน 2 วัน

## กลุ่มเป้าหมาย
* QA Engineers and SDETs
* Developers

## ความรู้พื้นฐานของผู้เรียนที่ต้องมี
* มีความรู้เข้าใจการใช้งาน Playwright พื้นฐานด้วยภาษา JavaScript/TypeScript

## Software requirements
* NodeJS
* VS Code

## Outline

### Day 1
* สถาปัตกรรมของ Playwright สำหรับการทดสอบ API (REST API)
  * ทำความเข้าใจกับ APIRequestContext
  * การปรับแต่งค่าต่าง ๆ ของ Playwright
    * Global configuration
    * URL
    * Header
    * ข้อมูลตามแต่ละ environment ผ่าน variable
* Advanced Request Handling และ CRUD Operations (Create, Read, Update and Delete)
  * การจัดการ request ที่มีความซับซ้อน
    * Query parameters
    * การ upload file ต่าง ๆ
    * การจัดการ payload ในรูปแบบของ JSON ด้วย TypeScript เพื่อเพิ่มความปลอดภัย
  * การจัดการ workflow ของ API ( request chaining) เพื่อสร้าง dynamic workflow
  * การจัดการเรื่องของ authentication
    * OAuth2 token
    * Bearer tokens
    * API keys
    * Cookie-based sessions

### Day 2
* Advanced Response Validation และ Schema Testing
  * การตรวจสอบผลการทำงานของ API และตรวจสอบโครงสร้าง
    * ตรวจสอบด้วย JSON Schema ตาม API specification
  * การตรวจสอบ Negative และ Boundary testing
* โครงสร้างการทำงานของชุดการทดสอบ
  * Global lifecycle เช่น globalSetup และ globalTeardown  
  * Worker และ Test Level lifecycle เช่น beforeAll, beforeEach, afterAll และ afterEach
  * ทำการจัดการข้อมูลของการทดสอบผ่าน lifecycle
* การจัดการ Security และ Reporting
  * พื้นฐานของ security validation เช่น  rate-limiting responses, header security configurations และ token expiration
  * การจัดการและสร้างรายงานการทดสอบในรูปแบบที่ต้องการ
* การนำ AI มาใช้สำหรับการทดสอบ API ด้วย Playwright (Optional)
  * การจัดการ context
  * การเขียนความต้องการในรูปแบบที่เป็นมาตรฐาน
  * ใช้ AI ในการตรวจสอบ และ สร้าง test script
