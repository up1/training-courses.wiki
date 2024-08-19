## กรอบการติดตั้งระบบ Apache Kafka และการ Monitoring

## 1. เตรียมโครงสร้างพื้นฐานและติดตั้ง Apache Kafka Cluster (Minimum High Availability)
* ติดตั้ง Apache Kafka with KRaft mode จำนวน 2 เครื่อง
  * ในแต่ละเครื่องประกอบไปด้วย Kafka broker และ Controller
* ติดตั้งระบบ Monitoring ของ Apache Kafka จำนวน 1 เครื่อง
  * Prometheus
  * Grafana

## 2. Configuration และ ทดสอบ Apache Kafka
* Kafka broker
* Create Topics
  * Produce and consume message
* Performance testing

## 3. Config monitoring system สำหรับ Apache Kafka
* Tools
  * Prometheus
  * Grafana
  * Open Telemetry
* Broker
* Topic
  * Number of message-in/out
  * Latency of message
  * Customer group
* Basic monitoring
  * CPU usage
  * Memory usage

## 4. Configuration และ ทดสอบระบบ Monitoring
* Kafka Exporter
* JME Exporter
* สร้าง Grafana dashboard
  * Custom from requirement
* ทดสอบ จัดเก็บข้อมูล และ แสดงผลในระบบ Dashboard
* สร้าง Rule และการ Alert ในกรณีต่าง ๆ ตาม requirement

## 5. ทดสอบแบบ End-to-End
* ทดสอบการทำงานของ Apache Kafka และ ระบบ Monitoring
* ทดสอบสถานการณ์ต่าง ๆ เช่น การ load ที่สูง และ ระบบล่ม เป็นต้น

## 6. จัดทำเอกสาร และ การ trainging
* เอกสารการติดตั้ง Apache Kafka
* เอกสารการติดตั้งระบบ Monitoring
* ตัวอย่างของ code ในการใช้งาน Apache Kafka

