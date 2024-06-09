Die fertigen Module wbecPro, wbecLan, und wbecPremium können über USB-C auf den Auslieferzustand zurückgesetzt werden.  

Ihr benötigt dafür folgende Dateien:
- eine wbecPro/Lan/Premium_**complete**_x_y_z.bin Firmware-Datei (bitte bei mir anfragen)
- eure Aktivierungsdatei (bitte bei mir anfragen)
- das Flash-Tool "NodeMCU PyFlasher": https://github.com/marcelstoer/nodemcu-pyflasher/releases/download/v5.0.0/NodeMCU-PyFlasher.exe

Dazu ist folgender Ablauf nötig:
- Die beiden grauen Komponenten vorsichtig auseinanderziehen.
- Die graue Komponente mit der USB-C-Buchse via USB-Kabel mit einem PC verbinden (wbec sollte als COM-Schnittstelle erkannt werden, z.B. COM3). 
- Im NodeMCU PyFlasher folgende Einstellungen vornehmen:
  - Serial Port: Die o.g. COM-Schnittstelle (oder Auto-select)
  - NodeMCU firmware: Die von mir erhaltene .bin-Datei
  - Baud rate: 115200
  - Flash Mode: Dual I/O (DIO)
  - Erase flash: yes, wipes all data
- Den Flashvorgang mittels "Flash NodeMCU" starten
- Nach Beendigung des Flashvorgangs die USB-Verbindung abstecken und wbec wieder zusammenbauen.

wbec ist nun (fast) wieder im Auslieferzustand. Daher müssen jetzt die WLAN-Zugangsdaten wieder eingegeben werden (s. Anleitung).  

Abschließend muss mittels http://wbec.local/edit noch die von mir erhaltene Aktivierungsdatei hochgeladen werden (Durchsuchen --> Upload) und ein Reset durchgeführt werden (Spannung aus/an).  