# Den ATtiny flashen
Schimpfolinos böses, durchtriebenes Hirn, ein **ATtiny85** oder die (unwesentlich) preisgünstigeren **ATtiny25/45**, muss natürlich vorher mit der Software beschrieben werden.  
  
Wer sich nicht auskennt und keinen entsprechenden Programmer zur Hand hat, dem oder der sei hier geholfen: Der ATtiny lässt sich mit Hilfe eines **Arduinos**, **Arduino-IDE** und eines **10 µF-Elkos** leicht programmieren.

### Arduino-IDE vorbereiten  
  
Zunächst muss die ATtiny-Unterstützung installiert werden.  
  
1. Unter ``` Datei > Einstellungen ``` soll im Feld ``` Zusätzliche Bordverwalter-URLs ``` folgende URL eingetragen werden:
  
``` https://drazzy.com/package_drazzy.com_index.json ```  
  
2. Mit *OK* bestätigen.  
3. IDE neu starten.  
4. Im Menü ``` Werkzeuge > Board > Board-Verwaltung... ``` den Boardverwalter starten.  
5. ``` ATTinyCore von Spence Konde ``` suchen und auf ``` Installieren ``` klicken.  

Nun ist die ATtiny-Unterstützung installiert. Jetzt muss der Arduino vorbereitet werden.  

> [!NOTE]
> Manchmal gibt die Installation einen Fehler zuück, weil die Quelle offline ist.  
> Bitte hier im [ATTinyCore GitHub](https://github.com/SpenceKonde/ATTinyCore/blob/v2.0.0-devThis-is-the-head-submit-PRs-against-this/) den Anweisungen zur manuellen Installation folgen.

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
  
Naja, eigentlich ist es gar kein Bootloader, die IDE nennt es nur so. Rein technisch werden nur die Fuses (interne Sicherungen) gesetzt bzw. "programmiert". Dabei wird auch die Taktfrequenz festgelegt. Schimpfolinos ATtiny läuft mit 8 Mhz und dem internen Taktgeber.  Ein echter Bootloader wird benötigt, um Software über einen anderen Weg auf den ATTiny zu spielen. Brauchen wir aber nicht, nimmt nur Platz weg.

1. Den Arduino wieder mit dem PC verbinden. Unter ``` Werkzeuge > Port ``` ggf. wieder den verbundenen Port anpassen.
2. Unter ``` Werkzeuge > Programmer > Arduino as ISP ``` einstellen. Für den **UNO R4** ist die Einstellung ``` Werkzeuge > Programmer > Arduino Leo/Micro as ISP (ATmega32U4) ```. 
3. Unter ``` Werkzeuge > Board > ATTinyCore > ATtiny25/45/85 (No bootloader) ``` einstellen.
4. Unter ``` Werkzeuge > B.O.D. Level [...] > B.O.D. Disabled (saves power) ``` auswählen.  
5. Unter ``` Werkzeuge > Chip ``` nun ``` ATtiny85 ``` bzw. ``` ATtiny45 ``` oder  ``` ATtiny45 ``` auswählen.  
6. **Für V1.X**: Unter ``` Werkzeuge > millis()/micros() > Disabled (saves flash) ``` auswählen.
7. Unter ``` Werkzeuge > Bootloader brennen ``` starten.  
  
Nach einigen Sekunden ist der Bootloader gebrannt und der ATtiny kann mit eigenen Sketchen bespielt werden.  

## Schimpfolino-Firmware einrichten und flashen

Jetzt fehlt noch der entsprechende Sketch, der jetzt installiert werden soll:
* **Schimpfolino.ino**: Der Standardsketch mit für ATtiny45/85 mit EEPROM aus dem Make Artikel. 
* **Schimpfolino_noeeprom.ino**: Wie oben für ATtiny85 mit 4,85 kByte großem Wortschatz **mit oder ohne EEPROM**.
* **Schimpfolino_new.ino**: Neue Version für neue Techniken und Displays, passt auch in den ATtiny25 **(empfohlen)**.
* **Schimpfolono_eeprom_new.ino**: Das Gleiche mit 7 kByte Wortschatz, seit V1.5 ist der Wortschatz komplett, seit V1.6 sogar größer!      
  
Die Software ist mit meines Erachtens monstertypisch böse genug und muss nicht verändert oder angepasst werden. Wer allerdings eine **fette Schriftart** bevorzugt, entfernt in der Datei **oled.h** bei ```  // #define bold ``` die Kommentarstriche ``` // ``` am Angang der Zeile. Das geht allerdings nur für bei **_new**-Versionen (V1.X).  
  
Den Sketch des Vertrauens in der IDE öffnen. Mit ``` Sketch -> Mit Programmer hochladen ``` (IDE < 2.3.3) bzw. einem Klick auf den Upload-Button (IDE 1.X oder IDE => 2.3.3) wird nun der ATtiny bespielt. Dabei sollten die LEDs das Arduinos hektisch blinken. Fertig.   
  
Das Hochladen funktioniert natürlich auch mit jedem anderen Sketch. Wer mag, kann sich auch an dem AVR-Winzling austoben und z.B. einen mächtigen Blink-Sketch (mit entsprechender Hardware) ausprobieren. Ansonsten kann die Verbindung nun getrennt und der ATtiny entfernt werden. 
  
## Hinweise für Linux-Nutzer
Bei einigen Debian-basierten Distributionen wie Ubuntu oder Mint kann eine Fehlermeldung beim Hochladen des Sketches auf den Attiny auftreten:  
``` avrdude: ser_open(): can't open device "/dev/ttyUSB0": Permission denied. ```  
Das Problem kann behoben werden, indem der eigene User zur dialout-Gruppe hinzugefügt wird. Dazu muss ein Terminal geöffnet und folgendes eingegeben werden:  
``` sudo usermod -a -G dialout $USERNAME ```.  
Nun das Passwort eingeben und neu starten. Das Hochladen sollte nun funktionieren.  
  
Und wenn nicht: Wird ein **Arduino Nano Klon** mit **CH340 Chip** verwendet, zeigt die IDE bei manchen Distributionen nicht den Port an. Das liegt an einem Konflikt mit dem Braille Treiber. Wird dieser nicht benötigt kann er mit  
``` sudo apt-get remove brltty ```  
entfernt werden. Die IDE sollte den Port nach einem Neustart nun finden.    

## Weiter  
  
Nun ist das EEPROM dran, Schimpfolinos Gedächnis. Sofern nicht **Schimpfolino_noeeprom_new.ino** verwendet wird, geht es hier [weiter](EEPROM).