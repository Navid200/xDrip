---
title: "Troubleshooting xDrip Sync"
description: "Fix xDrip sync issues by ensuring 'Use xDrip Cloud' is enabled and 'Disable all sync features' is turned off on both master and follower devices."
---
  
# xDrip Sync Troubleshooting
[xDrip](../) >> [Troubleshooting](./Troubleshooting_page.md) >> xDrip Sync troubleshooting  
<br/>  
  
[Update xDrip](./Updates.md) to ensure you are using at least the latest stable release.  
<br/>  
  
---  
  
Ensure `Disable all sync features` is unchecked (disabled) on both the master and all follower devices.  
![DisableAllSyncFeatures](./images/DisableAllSyncFeatures.png)  
<br/>  
  
---  
  
Enable `Be master for followers` only on the master.  This same setting must be disabled on all followers.  
![BeMasterForFollowers](./Follow/images/BeMasterForFollowers.png)  
<br/>  
  
---  
  
Tap `Handset Group Security Sync Key` to reveal the security key.  An example is shown below:  
![xDripSyncKey](./Follow/images/xDripSyncKey.png)  
  
Keep this key private.  Ensure the key on the master matches the key on the follower(s) exactly.  If they do not match, edit one to match the other.  
<br/>  
  
---  
  
The `Use xDrip Cloud` setting should be enabled on both the master and all follower devices.  
<br/>  
  
---  
  
If you have occasional disconnects, you can try enabling `Use TLS connection` to see if it can help.  
<br/>  
  
---  
  
If you continue to experience disconnects, you can also try disabling `Use xDrip Cloud` on both the master and all follower devices.  
<br/>  
  
---  
  
#### [xDrip Sync setup instructions](./xDripSync.md)  
  
