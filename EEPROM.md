# EEPROM flashen

Nachdem Schimpfolinos ATtiny-Hirn programmiert wurde, soll nun das EEPROM, also sein Gedächnis, gefüllt werden, mit 800 völlig sinnfreien Wörtern. Dazu muss der **24AA64** (alternativ 24LC64, wie im Bild) mit dem **Arduino** aus dem vorherigen Kapitel verbunden werden. Also genau wie eben, nur ganz anders. Und ohne Elko. 

> [!NOTE]
> Die neue **Schimpfolino_noeeprom_new.ino** enthält dank eines neuen Algorithmus die **komplette** Wortliste. Ein EEPROM ist also nicht mehr notwendig, um in den vollen Schimpfgenuss zu kommen, sofern ein ATTiny85 verwendet wird!  

Benötigt wird also:
* Der Sketch **eeprom_writer.ino**.
* Ein Arduino Uno/Nano/Wasauchimmer.
* Eine serielle Terminalsoftware, z.B. *CoolTerm* (Windows) oder *CuteCom* (Linux).

### Den Arduino mit dem EEPROM verbinden

1. Den Arduino vom Computer trennen.
2. Den Arduino mit dem EEPROM wie unten dargestellt verbinden. Das ganze ist eine **I2C**-Verbindung. Wer ein anderes Board verwenden will, verbindet **SDA** mit **Pin 5** und **SCL** mit **Pin 6** des EEPROMs.  
  
![EEPROM verbinden](https://www.nikolairadke.de/schimpfolino/eeprom_verbinden.jpg)  
  
**Moment mal!** Fehlt da nicht ein Pull-up Widerstand?  
Ja, das stimmt. I2C benötigt einen Pull-up Widerstand mit **2 kOhm** zwischen **SDA** und **VCC**. Aber: Der Arduino hat einen **20 kOhm** Pull-up Widerstand an jedem I/O-Pin. Diese werden bei I2C-Verbindungen hochgezogen, sofern die Bibliothek **Wire.h** verwendet wird. Das ist zwar nicht der korrekte Wert, aber arbeitet dennoch zuverlässig bei langsamen Verbindungen. Und das hier ist ene sehr langsame Verbindung. Wer unsicher ist, kann natürlich gerne einen externen Pull-up hinzufügen. Bei Schimpfolino bringt das Display diese Widerstände bereits auf dem Board mit.  
  
Beim **UNO R4** ist der Pullup zwingend notwendig!  
  
### Den Inhalt flashen

Seit V1.4 werden neue EEPROM-Dateien benötigt. die liegen im Verzeichnis *files_new*, die alten Dateien im Verzeichnes *files*.

1. Den Arduino mit dem Computer verbinden.
2. den Sketch **eeprom_writer.ino** in der Arduino IDE öffnen und auf den Arduino laden.
3. Die Terminalsoftware öffnen mit folgenden Einstellungen: **9600 Baud, 8-N-1** und ein Delay von **5 ms** nach jedem Zeichen. EEPROMs sind langsam. Kein Linefeed (LF) oder Carriage Return (CR).
4. Der Verbindung mit dem Arduino am angeschlossenen Port öffnen (COM? unter Windows, wird im Gerätemanager oder der IDE angezeigt | /dev/ttyACM0 for Arduino Uno oder /dev/ttyUSB? unter Linux).  
5. Der Arduino sagt über den seriellen Terminal, was eeprom_writer tut. Nun sollen die Dateien **eeprom1.txt** bis **eeprom5.txt** aus dem Verzeichnis ``` src/eeprom/files_new ``` für die Versionen ab V1.4 bzw. ``` src/eeprom/files ```für ältere Versionen nacheinander hochgeladen werden. 
6. Nach jeder Datei wird das letzte geschriebene Wort aus dem EEPROM ausgegeben. So kann geprüft werden, ob der Vorgang erfolgreich war. 
7. Verbindung trennen und das EEPROM entnehmen.  
  
Fertig. So einfach ist das.  

### Dateistruktur von eeprom?.txt

Wer eigene Wörter erstellen oder hinzufügen will, sofern das EEPROM Platz hat und groß genug ist, geht wie folgt vor: Jedes Wort hat genau **zehn Zeichen**, bei kürzeren Wörtern ist das Auffüllen mit Leerzeichen Pflicht! Einfach alle hintereinander weg schreiben. der Sketch wird die Anzahl automatisch berechnen und diese im EEPROM speichern. Das letzte Zeichen einer Datei muss ein **!** sein. Die Bearbeitung muss mit einem Texteditor erfolgen, eine Textverarbeitung geht nicht.    
  
Deutsche Umlaute müssen umgewandelt werden:  
**ä** -> **[** | **ö** -> **]** | **ü** -> **^** | **ß** -> **_** | **Ä** -> **{** | **Ö** -> **|** | **Ü** -> **}**  
Versionen <= V1.3:  
**ä** -> **#** | **ö** -> **$** | **ü** -> **%** | **ß** -> **|** | **Ä** -> **&** | **Ö** -> **'** | **Ü** -> **(**

In den selben Verzeichnissen gibt es einen offline-**Editor** (Achtung: beta und noch recht unschön) **eeprom.html**, mit dem leicht eeprom?.txt-Dateien erstellt oder bearbeitet werden können. Umlaute werden automatisch konvertiert sowie Leerzeichen und das abschließende ! hinzugefügt.  
  
## Fortfahren
Jetzt geht's ans Eingemachte. Die Software ist bereit, der Lötkolben wird geschwungen! Und zwar [hier](Bauanleitung).  

  