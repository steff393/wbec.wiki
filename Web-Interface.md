### Web Interface 3
![web3](https://i.ibb.co/3sg0YdL/wbec-web3.png)

Umschaltungung mehrerer Wallboxen: s. boxSelection im Quelltext

### Web Interface 2 (vor November 2022)  

Wenn man mehrere Wallboxen an einer wbec-Box betreibt gibt es die Möglichkeit, im Web Interface (http://wbec.local/) zwischen den Wallboxen umzuschalten. Dafür müssen mittels http://wbec.local/edit die folgenden Dateien angepasst werden:  
  
web.html:  
Entfernen der Kommentarzeichen `<!--` und `-->` in folgendem Bereich:    
https://github.com/steff393/wbec/blob/56ff9f2c9519feb7bc52eb076e65ab170f9028e6/data/web.html#L20-L27


web.js:  
Entfernen der Kommentarzeichen `/*` und `*/` in folgendem Bereich:  
https://github.com/steff393/wbec/blob/56ff9f2c9519feb7bc52eb076e65ab170f9028e6/data/web.js#L93-L103

Dort sind Umschaltbuttons für 3 Wallboxen vorgesehen. Es ist aber auch möglich, den dritten zu entfernen und weitere hinzuzufügen.  
Außerdem kann in der Datei web.html auch die Beschriftung individuell angepasst werden, z.B. statt 1, 2, 3 dann Audi, VW, Tesla oder Garage1, Garage2, Carport.  