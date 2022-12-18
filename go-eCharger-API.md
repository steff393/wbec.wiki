wbec kann die [go-eCharger API](https://github.com/goecharger/go-eCharger-API-v1) teilweise emulieren. Dazu dienen die folgenden HTTP-Kommandos:  
```c++
Read:
http://x.x.x.x/status
{"car":"1","alw":"1","amp":"6","err":"0","stp":"0","tmp":"307","dws":"5955","ubi":"0","eto":"59","nrg":[231,232,234,0,0,0,0,0,0,0,0,0,0,0,0,0],"fwv":"40"}
{"version":"B","car":"1","err":"0","alw":"1","amp":"6","amx":"6","stp":"0","pha":"63","tmp":"307","dws":"0","dwo":"0","uby":"0","eto":"59","nrg":[233,234,233,0,0,0,0,0,0,0,0,0,0,0,0,0],"fwv":"40","sse":"123456","ama":"16","ust":"2"}

Write:
http://x.x.x.x/mqtt?payload=...
```

Dies stellt eine einfache Möglichkeit dar, um wbec in Energiemanagementsysteme einzubinden, die zwar den go-eCharer unterstützen, aber nicht die Heidelberg Energy Control (z.B. Solaranzeige).  

Hinweis:  
Mittlerweile können viele Energiemanagementsysteme direkt mit wbec kommunizieren, so dass die go-eCharger-Emulation meist nicht mehr erforderlich ist. Sie ist allerdings als Legacy Code weiterhin enthalten.  
Zudem wurde leider die API weiterentwickelt und ist mit manchen System nicht mehr kommpatibel.