# Den ATtiny flashen
Schimpfolinos böses, durchtriebenes Hirn, ein **ATtiny85** oder der (unwesentlich) preisgünstigere **ATtiny45**, muss natürlich vorher mit der Software beschrieben werden.  



Wer sich nicht auskennt und keinen entsprechenden Programmer zur Hand hat, dem oder der sei hier geholfen: Der ATtiny lässt sich mit Hilfe eines **Arduinos**, **Arduino-IDE** und eines **10µF-Elkos** leicht programmieren.

### Arduino-IDE vorbereiten  
  
Zunächst muss die ATtiny-Unterstützung installiert werden.  
  
1. Unter ``` Datei > Einstellungen ``` im Feld ``` Zusätzliche Bordverwalter-URLs ``` folgende URL eingetragen werden:
  
``` https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json ```  
  
2. Mit *OK* bestätigen.  
3. IDE neu starten.  
4. Im Menü ``` Werkzeuge > Board > Board-Verwaltung... ``` den Boardverwalter starten.  
5. ``` ATtiny Microcontrollers (1.0.2) ``` suchen und auf ``` Installieren ``` klicken.  

Nun ist die ATtiny-Unterstützung installiert. Jetzt muss der Arduino vorbereitet werden.  

### Arduino vorbereiten  
 
1. Den Arduino mit dem PC verbinden.
2. Kontrollieren, ob auch das richtige Board unter ``` Werkzeuge > Board ``` eingestellt ist, also ``` Arduino XXX ```.  
3. Unter ``` Datei > Beispiele > ArduinoISP > ArduinoISP ``` öffnen und mit ``` Sketch > Hochladen ``` auf den Arduino laden.
  
### ATtiny und Arduino verbinden

Verbindung trennen und den Arduino wie folgt mit dem ATtiny verbinden, dabei den **Elko** nicht vergessen: 
  
![ATTINY-ARDUINO](http://www.nikolairadke.de/NOKOlino_2/attiny_steckplatine.png)  

**Hinweis für den Arduino Mega**  
Bei den großen Brüdern gilt eine andere Pinbelegung:

```
Tiny  -> Mega 
Pin 1 -> Pin 53 | Pin 8 -> 5V
Pin 2 -> leer   | Pin 7 -> Pin 52
Pin 3 -> leer   | Pin 6 -> Pin 50
Pin 4 -> GND    | Pin 5 -> Pin 51
```  
Bei manchen **Klonen** wird *Pin 1* nicht mit *Pin 53* verbunden, sondern mit *Pin 10*. Ausprobieren.   

### Bootloader flashen  
  
Der ATtiny benötigt einen Bootloader, um richtig laufen zu können. Naja, eigentlich ist es gar kein Bootloader, die IDE nennt es nur so. Rein technisch werden nur die Fuses (interne Sicherungen) gesetzt bzw. "programmiert". Dabei wird auch die Taktfrequenz festgelegt. Nokolinos ATtiny läuft mit 8 Mhz und dem internen Taktgeber.  

1. Den Arduino wieder mit dem PC verbinden. Unter ``` Werkzeuge > Port ``` ggf. wieder den verbundenen Port anpassen.
2. Unter ``` Werkzeuge > Programmer > Arduino as ISP ``` einstellen.  
3. Unter ``` Werkzeuge > Board > ATtiny25/45/85 ``` einstellen.
4. Unter ``` Werkzeuge > Prozessor ``` nun ``` ATtiny85 ``` bzw. ``` ATtiny45 ``` auswählen.  
5. Unter ``` Werkzeuge > Clock > 8 MHz (internal) ``` auswählen.  
4. Unter ``` Werkzeuge > Bootloader brennen ``` starten.  
  
Nach einigen Sekunden ist der Bootloader gebrannt und der ATtiny kann mit eigenen Sketchen bespielt werden.  
  
## Schimpfolino-Firmware flashen

Jetzt fehlt noch der entsprechende Sketch, der jetzt installiert werden soll. Dazu wird **Schimpfolino.ino** in der IDE geöffnet. Soll auf ein EEPROM verzichtet werden, so soll **Schimpfolino_noeeprom.ino** die richtige Wahl sein. Mit ``` Sketch -> Mit Programmer hochladen ``` wird nun der ATtiny bespielt. Dabei sollten die LEDs das Arduinos hektisch blinken. Fertig.   
    
Die Software ist mit meines Erachtens monstertypisch böse genug und muss nicht verändert oder angepasst werden.  
    
Das Hochladen funktioniert natürlich auch mit jedem anderen Sketch. Wer mag, kann sich auch an dem AtmelL-Winzling austoben und z.B. einen mächtigen Blink-Sketch (mit entsprechender Hardware) ausprobieren. Ansonsten kann die Verbindung nun getrennt und der ATtiny entfernt werden. 
  
### Hinweise für Linux-Nutzer
Bei einigen Debian-basierten Distributionen wie Ubuntu oder Mint kann eine Fehlermeldung beim Hochladen des Sketches auf den Attiny auftreten:  
``` avrdude: ser_open(): can't open device "/dev/ttyUSB0": Permission denied. ```  
Das Problem kann behoben werden, indem der eigene User zur dialout-Gruppe hinzugefügt wird. Dazu muss ein Terminal geöffnet und folgendes eingegeben werden:  
``` sudo usermod -a -G dialout $USERNAME ```.  
Nun das Passwort eingeben und neu starten. Das Hochladen sollte nun funktionieren.  


## Weiter  
  
Nun ist das EEPROM dran, Schimpfolinos Gedächnis. Hier geht es [weiter](EEPROM).