# Course :: Workflow automation workshop
* 2 days

## Goals
* ทำการออกแบบและสร้างต้นแบบ automation workflow ในแต่ละ use case
  * Strategy team สำหรับให้คำแนะนำในการลงทุน แบบรายวันและรายสัปดาห์
  * Mutual Fund Publication หรือ กองทุนรวม

## Software requirements
* [Python 3.13+](https://www.python.org/downloads/)
* [VS Code](https://code.visualstudio.com/)
* Google Account และ Gemini API Key ผ่าน [Google AI Studio](https://aistudio.google.com/)

## Outline
* ทำการออกแบบ workflow ในแต่ละส่วนงาน
  * Input
  * Process
  * Output
* การใช้งาน Generative AI (Gen AI) สำหรับจัดการข้อมูลต่าง ๆ
  * Prompt Engineering แนวทางการเขียน prompt หรือ คำสั่งที่ดีในการใช้งานระบบ AI
    * Role/Persona
    * Context
    * Tasks
    * Format
    * Constraints and Examples
  * General best practices of Prompt Engineering
    * Be specific and clear
    * Iterate and refine
    * Use delimiters
    * Avoid jargon words
  * Workshop การเขียน prompt และ การเชื่อมต่อกับ Google Gemini chat และ API เพื่อสร้างระบบการทำงานอย่างง่าย
* Workshop :: สร้าง workflow สำหรับ use case ต่าง ๆ
  * ทำการการอ่านข้อมูลจากไฟล์ในรูปแบบต่าง ๆ เช่น Microsoft word, PDF และ Audio เป็นต้น
  * ทำการสรุปข้อมูลในรูปแบบที่ต้องการ เช่น
    * ข้อความสำหรับส่งทาง LINE chat
    * สร้างเป็นไฟล์ PDF เพื่อส่งไปยังลูกค้าต่อไป
    * ทำการสร้าง Podcast หรือ audio จากข้อมูลที่ทำการสรุป
  * ทำการเชื่อมต่อกับระบบอื่น ๆ เช่น 
    * LINE Chat ผ่าน Messaging API
  * สร้างระบบ Chatbot เพื่อถามตอบคำถามต่าง ๆ ตามชุดคำถามและคำตอบที่ทำการจัดเตรียมไว้
    * ทำงานร่วมกับ Generative AI สำหรับการถามตอบ
    * เชื่อมต่อผ่าน LINE Chat ผ่าน Messaging API
* Workshop :: สร้าง Workflow automation ในแต่ละ use case
  * Strategy team สำหรับให้คำแนะนำในการลงทุน แบบรายวันและรายสัปดาห์
  * Mutual Fund Publication หรือ กองทุนรวม
