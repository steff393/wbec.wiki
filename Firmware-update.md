# Preconditions
Before updating, it's recommended to update the content of cfg.json (using http://x.x.x.x/edit).  
Values can be adapted of course.

# Flashing via USB
Bin files can be flashed with https://github.com/marcelstoer/nodemcu-pyflasher  
Erasing is usually not needed (and would delete the WiFi credentials).

# Flashing via Web browser (available since Release 0.3.0)
Make sure, that the WiFi connection is good. When the update is interrupted, the device can only be flashed via USB.  
When powerfox function is active: Deactivate it by removing at least one of the cfpPfox... parameters (e.g. your e-mail), followed by a reset (http://x.x.x.x/reset).   
- Open http://x.x.x.x/update  (some old versions had /ota instead)
- Select Bin file (wbec_**firmware**_x.y.z.bin --> DON'T use wbec_complete__x.y.z.bin)
- Click "Update" button
- Wait few seconds, until OK message
  
Sometimes the OK message doesn't come, although the update was successful. You can check the version via /json