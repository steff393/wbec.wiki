### Web Interface 4
Vielen Dank an [jb-io](https://github.com/jb-io)  
Optisch wie Web Interface 3 (s. Bild unten)

Wenn man mehrere Wallboxen an einer wbec-Box betreibt gibt es die Möglichkeit, im Web Interface (http://wbec.local/) zwischen den Wallboxen umzuschalten. Dafür muss mittels http://wbec.local/edit die folgende Datei angepasst werden:  

web.html:  
https://github.com/steff393/wbec/blob/3ce04e648a8c3a5e9958ace25921cf8810e2ac7c/data/web.html#L37-L41

Für Nutzung des Ladelogs sollte ebenso in der Datei log.js die Anzahl der Wallboxen erhöht werden:  
https://github.com/steff393/wbec/blob/09cb64881b4b0e7c92ed133b2b86eb700515b0db/data/log.js#L44

### Web Interface 3
Vielen Dank an [AMiketta](https://github.com/AMiketta/)  
![web3](https://i.ibb.co/3sg0YdL/wbec-web3.png)

Wenn man mehrere Wallboxen an einer wbec-Box betreibt gibt es die Möglichkeit, im Web Interface (http://wbec.local/) zwischen den Wallboxen umzuschalten. Dafür müssen mittels http://wbec.local/edit die folgenden Dateien angepasst werden (s. "boxSelection" im Quelltext):  

web.js:  
Hier "none" durch "block" ersetzen, um die Buttons anzuzeigen:  
https://github.com/steff393/wbec/blob/edb8ea2bb1ee3ad996375eefd7ab6921ce1ca224/data/web.js#L80

web.html:  
Hier kann die Bezeichnung der 3 Buttons bei Bedarf angepasst werden:  
https://github.com/steff393/wbec/blob/edb8ea2bb1ee3ad996375eefd7ab6921ce1ca224/data/web.html#L40-L44

### Web Interface 2 (vor November 2022)  
  
web.html:  
Entfernen der Kommentarzeichen `<!--` und `-->` in folgendem Bereich:    
https://github.com/steff393/wbec/blob/56ff9f2c9519feb7bc52eb076e65ab170f9028e6/data/web.html#L20-L27


web.js:  
Entfernen der Kommentarzeichen `/*` und `*/` in folgendem Bereich:  
https://github.com/steff393/wbec/blob/56ff9f2c9519feb7bc52eb076e65ab170f9028e6/data/web.js#L93-L103

Dort sind Umschaltbuttons für 3 Wallboxen vorgesehen. Es ist aber auch möglich, den dritten zu entfernen und weitere hinzuzufügen.  
Außerdem kann in der Datei web.html auch die Beschriftung individuell angepasst werden, z.B. statt 1, 2, 3 dann Audi, VW, Tesla oder Garage1, Garage2, Carport.  