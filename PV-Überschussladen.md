## PV-Laden mit Hilfe externer Systeme
PV-Überschussladen lässt sich einfach mit folgenden Systemen umsetzen:  
- openWB
- evcc
- Android App "Wallbox Steuerung"

wbec dient dann nur WLAN-Schnittstelle für die Wallbox und bekommt von den o.g. Systemen den Sollstrom mitgeteilt.  
Vorteil: Es ist möglich, mehrere Wallboxen an einem wbec zu steuern.

## PV-Laden nur mit wbec
wbec hat auch eine primitive Regelung um eigenständig den richtigen Strom für das Überschussladen zu ermitteln. Dies ist jedoch nur für eine einzelne Wallbox möglich (Modbus-ID 1).  

### Funktionsprinzip
Die wesentliche Information für das PV-Überschussladen ist die aktuelle Einspeisung ins Stromnetz. Wenn diese hoch genug ist, dann sollte der Ladevorgang gestartet werden. Wenn sie zu niedrig ist (bzw. wenn sogar Strom aus dem Netz bezogen wird), dann soll das Laden unterbrochen werden.  

### Parameter
```c++
uint8_t  cfgPvActive;                 //     aktiviert (1) oder deaktiviert (0)
uint8_t  cfgPvCycleTime;              // =30 Regelinterval (in s)
uint8_t  cfgPvLimStart;               // =61 Sollstrom, ab dem das Laden gestartet wird (in 0.1A), z.B. 61=6.1A
uint8_t  cfgPvLimStop;                // =50 Sollstrom, unter dem das Laden gestoppt wird (in 0.1A)
uint8_t  cfgPvPhFactor;               // =69 Umrechnungsfaktor Strom zu Leistung z.B. 69: 1A = 690W (3-phasig), 23: 1A = 230W (1-phasig)
uint16_t cfgPvOffset;                 // = 0 Offset für die Berechnung der verfügbaren Leistung (in W); kann genutzt werden, damit keine/weniger Strom aus dem Netz bezogen wird
```

### Berechnung
Die "verfügbare Leistung" für das Laden errechnet sich aus "akt. Einspeisung" + "akt. Ladeleistung" - den Offset. Dieser Wert soll auf nahe Null geregelt werden. 
Im Code: `availPower = -watt + power - cfgPvOffset;`  
Mittels cfgPvPhFactor wird daraus der Soll-Strom errechnet.

Zentrale Größe ist also die aktuelle Einspeisung/Bezug `watt`.  
Wichtig: Positive Werte entsprechen einem Bezug aus dem Netz. Negative Werte entsprechen einer Einspeisung ins Netz.

Wenn kein Wert direkt vom (Haus-)Stromzähler zur Verfügung steht, dann kann hier z.B. auch die aktuell vom Wechselrichter erzeugte Leistung (- Offset) genutzt werden.  

### Anbindung an SolarEdge Wechselrichter
###### Getestete Typen: TBD 
wbec kann den Wechselrichter über Modbus TCP auslesen. Die nötigen Parameter in der Datei cfg.json sind wie folgt:  
`"cfgPvActive":1, "cfgInverterIp":"192.168.xxx.yyy", "cfgInverterType":1`



### Anbindung an Fronius Wechselrichter und Smartmeter
###### Getestete Typen: TBD 
wbec kann den Wechselrichter über Modbus TCP auslesen. Die nötigen Parameter in der Datei cfg.json sind wie folgt:  
`"cfgPvActive":1, "cfgInverterIp":"192.168.xxx.yyy", "cfgInverterType":2`

Nötige Einstellungen am Wechselrichter:  
![Fronius Konfiguration](https://user-images.githubusercontent.com/33346822/187032965-1d27e957-21e0-40d3-a251-484c7f2f11c7.png)


### Anbindung an Kostal Wechselrichter und KSEM
###### Getestete Typen: TBD 
wbec kann den Wechselrichter über Modbus TCP auslesen. Die nötigen Parameter in der Datei cfg.json sind wie folgt:  
`"cfgPvActive":1, "cfgInverterIp":"192.168.xxx.yyy", "cfgInverterType":3`

### Anbindung an powerfox poweropti
Der [powerfox poweropti](https://poweropti.powerfox.energy/) wird an die optische Schnittstelle des Stromzählers angeschlossen und sendet den aktuellen Bezug/Einspeisung an die Cloud (eine lokale Lösung ist leider nicht möglich).  
###### Nachteile
wbec kann die Daten aus der Cloud abrufen und für die PV-Überschussregelung verwenden. Dies erfordert allerdings viel RAM, so dass andere Funktionen (RFID, MQTT, etc.) nicht parallel genutzt werden sollten. Dennoch können sporadische Resets auftreten, die aber nicht per se kritisch sind, da wbec schnell wieder bootet. Eine künftige Änderung der API seitens powerOpti kann die Funktion beeinträchtigen.  

#### Konfiguration
Die Zugangsdaten müssen in der Datei cfg.json hinterlegt werden, z.B.:  
`"cfgFoxUser":"my@mail.com", "cfgFoxPass":"myPassword","cfgFoxDevId":"0123456789AB"`  
--> Bezug/Einspeisung werden nun alle 30s über die powerfox API abgerufen

### Anbindung eigener Systeme