# FAQ - Häufig gestellte Fragen

### Ich habe manchmal komische Zeichen oder Rechtecke statt Wörter! Was ist da los?  
Selten kommt es beim Beschreiben des EEPROMs zu Fehlern. Einfach nochmal neu beschreiben, ggf. das Delay leicht erhöhen.   

### Er geht einfach so aus oder manchmal nicht an.  
Das Batteriefach ist nicht übermäßig stabil und kann ausleiern. Am besten die Batterie mit einem Streifen transparenten Klebefilm fixieren. Deckel drauf, sieht keiner.  

### Das Display ist quadratisch. Es gibt auch schmalere Displays, die zweizeilig sind.
Das ist richtig, die sind aber schwerer verfügbar und oftmals zu verschieden. Das verwendete SSD1306 0,96 Zoll Display ist schnell und einfach zu bekommen. Wer es gern größer hätte, kann aber zu 1,3 Zoll-Displays greifen. Dann müssen aber das Gehäuse und Platine angepasst werden.    
  
### Mein Display funktioniert nicht. Warum?
Oftmals werden bei Online-Händlern auch Displays mit SH1106-Chipsatz verkauft, obwohl sie anders beschrieben sind. Das ist ärgerlich, kann aber passieren. Ab V1.2.1 werden auch diese Displays recht zuverlässig unterstützt. Natürlich gibt es immer Ausnahmen, da unzählige Varianten mit ihren Eigenheiten auf dem Markt sind - und, wohl aus Schlechtigkeit, alle gleich aussehen.     

### Ich finde kein günstiges 24AA64-EEPROM.  
Ein 24LC64 tut es auch. Messungen zeigten, dass es auch mit 2,3 V noch problemlos funktionierte. Die Batterieverschwenung ist eher gering.      

### Warum wird kein ESP32 mit Wifi und Farbdisplay verwendet?
Gegenfrage: warum wird kein Macbook Pro verwendet? Minimalismus ist der Schlüssel zur Antwort.  
  
### Warum gibt es zwei Programmversionen, wenn die größere Variante mit eigenen Wortlisten auch mit EEPROM läuft?  
Weil es dann nicht mehr in einen ATtiny25 passt. Geneigte NutzerInnen können so nicht im unteren zweistelligen Centbereich sparen. Darum. Sehr nerdy, ich weiß.  

### Und warum gibt es jetzt noch zwei weitere, neue Programmversionen?
V1.0 ist auf dem Stand der Make-Artikel. Ab V1.01 gibt es Änderungen, die vom Artikel abweichen, So wurde z.B. der Zufallsgenerator geändert, dabei die Funktion millis() wurde durch eine Timerabfrage ersetzt und auf die Library sleep.h verzichtet, eine neue I2C-Library wurde eingebunden. Das spart Flashspeicher und die Version ohne EEPROM bekommt so mehr Wörter. Zudem werden nun SH1106-Displays und Displays mit 1,3 Zoll und seit V1.4 sogar der ATtiny25 unterstützt. V1.5 benötigt nicht einmal mehr ein EEPROM.  
  
### Gibt es Schimpfolino auch als App?
Ja, gibt es, für Android im [Playstore](https://play.google.com/store/apps/details?id=de.mide.android.schimpfmeister&pli=1), erstellt von MDecker.    

### Ich habe Ideen für Schimpfwörter. Kann ich die einreichen?
Sehr gerne. Aber bitte nicht einzeln, sondern gesammelt und nachgeprüft, ob sie schon in den Listen existieren. Unter 5 x 2, also mindestens zwei Wörter für jede der fünf Listen, nehme ich nichts an. Oder nur höchst ungern.  
  
### Kann Schimpfolino auch eine Schimpfolina oder ganz anders sein?   
Natürlich. Namen und Pronomen sind frei wählbar. Ich habe mich für Schimpfolino entschieden, analog zu Nokolino. 

### Wäre es nicht toll, wenn er wie Nokolino sprechen könnte?
Ja klar - aber unfassbar aufwändig. Sprachmodule klingen furchtbar und mit menschlicher Sprache müsste alles von professionellen SprecherInnen eingesprochen werden, was teuer ist. Es wäre andere Hardware nötig und es wäre damit ein vollkommen anderes Gerät. Und nein, KI-Sprache ist KEIN gleichwertiger Ersatz. Texte ohne innere Haltung gesprochen sind leer.  
  
Aber bauen würde ich sowas schon gerne... Vielleicht in Zukunft.  
  
## Lust auf mehr? 
Gibt es hier: [Schimpfolino im Make Magazin](Make)
