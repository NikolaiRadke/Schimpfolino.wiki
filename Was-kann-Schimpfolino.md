# Wer oder was ist überhaupt Schimpfolino?

Ein Schimpfwortgenerator in einer beliebigen Hülle. Ein ATtiny, der auf Knopfdruck zufallsbasiert Wörter aus dem EEPROM liest, diese zusammensetzt und auf dem Display ausgibt, um anschließend nach zehn Sekunden in den Tiefschlaf zu gehen.Das ist aber profan. Also: Schimpfolino ist also ein dauerschimpfendes Monster in einer [Nokolino](https://github.com/NikolaiRadke/Nokolino)-Hülle zum selber bauen.    
  
### Was ist daran so besonders?
  
Berechtigte Frage. Display, ATtiny, EEPROM und ein Knopf - das ist in der Tat nichts besonderes. Aaaaaber: Die Idee macht es. Ein witziges, bei zig Probanden getestetes und als toll befundenes Gerät, das leicht zu bauen ist. Der wahre Schatz aber liegt im EEPROM: 8kb seltsame Wörter, das sind 800 Worte a zehn Zeichen, die allesamt witzig und dennoch jugendfrei und somit stilvoll sind. Wenige Bauteile, viele Wörter. Das konzentrierte Böse.

### Kann ich eigene Worte hinzufügen oder ganz neue verwenden?

Ja, das geht und wird im Kapitel [EEPROM](https://github.com/NikolaiRadke/Schimpfolino/wiki/EEPROM) beschrieben. Vorweg: Momentant passt alles in einen 64kBit-Chip (8kb). Unterstützt werden bis zu 512kBit (64kb). Soviel passt in einen C64 und entspricht einer Kapazität von 6553 Wörtern. Da ist Kreativität gefragt...

### Und die Batterie?
  
Im Schimpfolino verrichtet eine CR2032-Batterie (ca. 300mAh) den Dienst. Im Standby braucht Schimpfolino ca. 9uA. Da hält die Batterie alleine schon ca. 4 Jahre. Im Betrieb braucht er 5mA, er kann also 2,5 Tage pausenlos schimpfen.


## Weiter geht's
  
Genau. Weiter geht es mit der Beschreibung des [Bauteile](Bauteile).
