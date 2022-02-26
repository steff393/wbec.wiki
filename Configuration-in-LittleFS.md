Some parameters can be configured in the file cfg.json in LittleFS.

The files can be found under http:// < ip > /edit  
![](https://i.ibb.co/6wDWWY0/1.png)

You can also right-click on a file to delete/download it.

Explanation of parameters:
|Type     |Name              |Explanation|
|---------|------------------|-----------|  
|char     |cfgApSsid[32]     |SSID of the initial Access Point|
|char     |cfgApPass[63]     |Password of the initial Access Point|
|uint8_t  |cfgCntWb          |number of connected wallboxes in the system|  
|uint8_t  |cfgMbCycleTime    |cycle time of the modbus (in seconds)|
|uint16_t |cfgMbDelay        |delay time of the modbus before sending new message (in milliseconds)|
|uint16_t |cfgMbTimeout      |Reg. 257: Modbus timeout (in milliseconds)|
|uint16_t |cfgStandby        |Reg. 258: Standby Function Control: 0 = enable standby, 4 = disable standby|
|char     |cfgMqttIp[16]     |IP address of MQTT broker, "" to disable MQTT (only IP, no port needed)|
|uint8_t  |cfgMqttLp[WB_CNT] |Array with assignments to openWB loadpoints, e.g. [4,2,0,1]: Box0 = LP4, Box1 = LP2, Box2 = no MQTT, Box3 = LP1 (mandatory for MQTT usage, e.g. [1], because it's needed for the topic name)|
|char     |cfgMqttUser[32]   |MQTT: Username|
|char     |cfgMqttPass[32]   |MQTT: Password|
|char     |cfgNtpServer[30]  |NTP server e.g. "fritz.box" for local access, if empty: "europe.pool.ntp.org"|

Changes will become effective **after a reset** of wbec.
## Default values of firmware releases
### 0.4.4 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.4.4/total?color=blue&style=flat-square)  

### 0.4.3 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.4.3/total?color=blue&style=flat-square)  

### 0.4.2 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.4.2/total?color=blue&style=flat-square)  

### 0.4.1 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.4.1/total?color=blue&style=flat-square)  

### 0.4.0 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.4.0/total?color=blue&style=flat-square)  

### 0.3.0 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.3.0/total?color=blue&style=flat-square)  
`{"cfgApSsid":"wbec","cfgApPass":"wbec1234","cfgCntWb":1,"cfgMbCycleTime":10,"cfgMbDelay":100,"cfgMbTimeout":60000,"cfgStandby":4,"cfgMqttIp":"","cfgMqttLp":[]}`

### 0.2.0 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.2.0/total?color=blue&style=flat-square)  
`{"cfgApSsid":"wbec","cfgApPass":"wbec1234","cfgCntWb":1,"cfgMbCycleTime":3,"cfgMbDelay":100,"cfgMbTimeout":60000,"cfgStandby":4,"cfgMqttIp":"","cfgMqttLp":[]}`

### 0.1.0 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.1.0/total?color=blue&style=flat-square)  
`{"cfgApSsid":"wbec","cfgApPass":"wbec1234","cfgCntWb":1,"cfgMbCycleTime":3,"cfgMbTimeout":60000,"cfgStandby":4,"cfgMqttIp":""}`

### 0.0.2 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.0.2/total?color=blue&style=flat-square)  
`{"cfgApSsid":"wbec","cfgApPass":"cebw1234","cfgCntWb":1,"cfgMbCycleTime":10}`

### 0.0.1 
![GitHub release (by tag)](https://img.shields.io/github/downloads/steff393/wbec/v0.0.1/total?color=blue&style=flat-square)  
`---`