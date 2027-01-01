---
title: "xDrip inter-app broadcast"
description: "Learn how xDrip sends and receives glucose data with other apps on the same phone."
---
  
# Inter-app broadcast  
[xDrip](../) >> [Features](./Features_page.md) >> Inter-app broadcast  
  
#### **Broadcast to other apps**
xDrip can broadcast to other apps on the same phone, such as AAPS.  
To do this, enable `Settings > Inter-app settings > Broadcast locally`.  
The other options on the **Inter-app settings** page let you customize how xDrip broadcasts to other apps.  
<br/>  
  
#### **Receive broadcasts from other apps**
xDrip can receive broadcasts from other apps installed on the same phone, such as the CareSens Air app.  
To enable this, select **Inter-app broadcast** as your [hardware data source](HardwareDataSource.md).  
  
The sending app must follow the [Incoming broadcast protocol](https://github.com/NightscoutFoundation/xDrip/blob/master/Documentation/technical/Incoming_Glucose_Broadcast.md)  
  
