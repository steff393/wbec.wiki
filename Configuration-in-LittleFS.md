Some parameters can be configured in the file cfg.json in LittleFS.

The files can be found under http:// < ip > /edit  
![](https://i.ibb.co/6wDWWY0/1.png)

Explanation of parameters:
`{`  
`"cfgApSsid":"wbec",      // name of the access point, which will be opened when normal Wifi is not available`  
`"cfgApPass":"cebw1234",  // password of this access point`  
`"cfgCntWb":1,            // number of wallboxes on the modbus`  
`"cfgMbCycleTime":3       // [s] wait time between the modbus communications`  
`}`  

Changes will become effective after a reset of wbec.