# Wer oder was ist überhaupt Schimpfolino?

Ein Schimpfwortgenerator in einer beliebigen Hülle. Ein ATtiny, der auf Knopfdruck zufallsbasiert Wörter aus dem EEPROM liest, diese zusammensetzt und auf dem Display ausgibt, um anschließend nach zehn Sekunden in den Tiefschlaf zu fallen. Das klingt aber profan. Also: Schimpfolino ist ein dauerschimpfendes Monster in einer [Nokolino](https://github.com/NikolaiRadke/Nokolino)-Hülle zum selber bauen.    
  
### Was ist daran so besonders?
  
Berechtigte Frage. Display, ATtiny, EEPROM und ein Knopf - das ist in der Tat nichts besonderes. Aaaaaber: Die Idee macht es. Ein witziges, bei zig Probanden getestetes und als toll befundenes Gerät, das leicht zu bauen ist. Der wahre Schatz aber liegt im EEPROM: rund 8 KByte seltsame Wörter, das sind 800 Worte a zehn Zeichen, die allesamt witzig und dennoch jugendfrei und somit stilvoll sind. Wenige Bauteile, viele Wörter. Das konzentrierte Böse.

### Kann ich eigene Worte hinzufügen oder ganz neue verwenden?

Ja, das geht und wird im Kapitel [EEPROM](https://github.com/NikolaiRadke/Schimpfolino/wiki/EEPROM) beschrieben. Vorweg: Alles passt in einen 64 KBit-Chip (8 KB). Unterstützt werden bis zu 512 KBit (64 KB). Soviel passt in einen C64 und entspricht einer Kapazität von 6553 Wörtern. Eine ganze Menge, da ist Kreativität gefragt...

### Und die Batterie?
  
Im Schimpfolino verrichtet eine CR2032-Batterie (ca. 230 mAh) den Dienst. Im Standby braucht Schimpfolino laut Datenblatt und eigener (ungenauer) Messung ca. 200 nA. Da hält die Batterie alleine schon ca. 131 Jahre. Im Betrieb braucht er 1,7 mA. Knopfzellen sind für kleine Ströme ausgelegt. Bei einer CR2032 sind es 0,2 mA. Mit stärkerer Belasting sinkt die Kapiztät. Bei 1,7 mA sind es noch etwa 140 mAh. Im letzten Viertel der Kapazität sinkt die Spannung unter 2,7 V, wo ATtiny und Display laut deren Datenblättern gemeinsam beginnen, die Arbeit zu verweigern. Allerdings läuft Schimpfolino selbst bei 1,6 V noch mit funzeligem Display. Eine CR2032 ist bei unter 2 V definitiv leer. Er kann also über 3 1/2 Tage pausenlos schimpfen. Notiz am Rande: Lithium-Knopfzellen können nicht auslaufen, da sie nur feste Stoffe enthalten.  
  
Ja, die Batterie. Sie würde lange halten, wenn da nicht die Selbstentladung wäre. Etwas teurere Modelle haben eine Selbstenladungsrate von weniger als 1 % pro Jahr, günstige Batterien vom Discounter geben deutlich früher auf. Diese Wahl wird gerne weitergereicht.  
  
## Weiter geht's
  
Genau. Weiter geht es mit der Beschreibung des [Bauteile](Bauteile).
