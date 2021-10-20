Kibana
+ Import data => Index elasticsearch
  - Dev Tool
+ Setting => mapping index es -> kibana
  - Data (tx, time-series)
+ Kibana features
  - explore (table) => Query API
  - viz (pie, line,.....) !!!
  - dashboard
  - canvas (option)
+ workshop

Kibana => Aggregation API
  + metric
  + bucket/pipeline

Specials
  + index mapping
    - text => Query API
    - keyword => Aggregation API


```
ข้อมูลเก็บไว้ใน elastic search เช่นข้อมูล mobile device, mobile user, 
ข้อมูลการ authentication,  ข้อมูล การทำรายการต่างๆผ่านช่องทาง mobile 

ต้องการทำ dashboard 
เพื่อวิเคราะห์ mobile device model และการใช้งาน ของลูกค้าเพื่อวิเคราะห์กลุ่มลูกค้า 
และพฤติกรรมการใช้งานผ่านช่องทาง เพื่อปรับปรุง features หรือ cross sale

โดยอยากให้ทีมมีความสามารถที่จะทำได้ตั้งแต่ขบวนการทดสอบ เพื่อ 
1. สร้าง dashboard/metrics ง่ายๆ 
เพื่อเช็คคุณภาพข้อมูลที่จัดเก็บ และสร้างจำลอง dashboard/metric 
ที่ต้องการใช้งานเองได้บน production 
2.เพื่อสามารถสร้าง dashboard/metrics ในการใช้งานจริงบน production
```