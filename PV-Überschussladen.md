## PV-Laden mit Hilfe externer Systeme
PV-Überschussladen lässt sich einfach mit folgenden Systemen umsetzen:  
- openWB
- evcc
- Android App "Wallbox Steuerung"

wbec dient dann nur WLAN-Schnittstelle für die Wallbox und bekommt von den o.g. Systemen den Sollstrom mitgeteilt.  

## PV-Laden nur mit wbec
wbec hat auch eine primitive Regelung um eigenständig den richtigen Strom für das Überschussladen zu ermitteln.  

### Funktionsprinzip
Die wesentliche Information für das PV-Überschussladen ist die aktuelle Einspeisung ins Stromnetz. Wenn diese hoch genug ist, dann sollte der Ladevorgang gestartet werden. Wenn sie zu niedrig ist (bzw. wenn sogar Strom aus dem Netz bezogen wird), dann soll das Laden unterbrochen werden.  

... Fortsetzung folgt ...