## กรอบการติดตั้งระบบ Apache Kafka และการ Monitoring

## 1. เตรียมโครงสร้างพื้นฐานและติดตั้ง Apache Kafka Cluster (Minimum High Availability)
* ติดตั้ง Apache Kafka with KRaft mode จำนวน 2 เครื่อง
* ติดตั้งระบบ Monitoring ของ Apache Kafka จำนวน 1 เครื่อง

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
