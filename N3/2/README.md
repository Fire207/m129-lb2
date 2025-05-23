# Fehlersuche im Netzwerk (mit Filius)

## Aufgabenstellung 3.2

## Situation

Sie erhalten mehrere virtuelle Netzwerke als Filiusdateien. In den Netzwerken sind jeweils Fehler vorhanden.  
Das Netzwerklayout ist für alle Aufgaben identisch:

![Netzwerkplan](netzwerk.png)

---

## Auftrag

- Sie gehen strukturiert vor, um die **Fehler zu finden** und zu **korrigieren**.
- Ihre ausgeführten Schritte für die **Fehlersuche** halten Sie in Ihrer **Dokumentation** fest.
- Zusätzlich halten Sie die **gefundenen Fehler und deren Behebung** in der separaten Tabelle fest.
- Nachdem Sie sämtliche Fehler gefunden haben, testen Sie Ihr Lösungsfile mit dem Coach/Lehrer (Live-Demo).

---

## Files für das Troubleshooting

1. [Netzwerk-Fehler-1](/N3/2/Vorlagen/netzwerk-fehler-1.fls)
2. [Netzwerk-Fehler-2](/N3/2/Vorlagen/netzwerk-fehler-2.fls)
3. [Netzwerk-Fehler-3](/N3/2/Vorlagen/netzwerk-fehler-3.fls)
4. [Netzwerk-Fehler-4](/N3/2/Vorlagen/netzwerk-fehler-4.fls)

---

# Meine Lösung

Dieser Abschnitt der Dokumentation beschreibt die identifizierten Fehler in den 5 kommenden Filius-Aufträgen, sowie die durchgeführten Korrekturen, um die Funktionalität wiederherzustellen. 
Die Lösungsdateien befinden sich im Lösungsordner und haben das "Loesung" am Ende jeder Datei. 

Die Darstellung der Screenshots in den Tabellen könnte etwas grösser sein. Wenn man auf diese Bilder klickt, werden sie in einem neuen Tab geöffnet. Die Bilder werden im neuen Tab dann einzeln grösser erscheinen. 

---

## 1. Übersicht: Fehler, Korrekturen & Screenshots


| **Auftrag**              | **Fehlerbeschreibung**                                                                                                    | **Korrektur**                                                                                     | **Screenshot Fehler** | **Screenshot Korrektur / Test** |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|----------------------|----------------------------------|
| Netzwerk-Fehler-1.fls    | NB-4-1 und NB-4-2: Gateway fehlt (192.168.4.1)                                                                           | Gateways auf 192.168.4.1 gesetzt. Routingtabellen geprüft, keine weiteren Fehler.                 | ![Gateway falsch konfiguriert](/N3/2/P3_2_Nr1_Fehler-gefunden.png)                        | ![Korrigierter Gateway](/N3/2/P3_2_Nr1_Fehler-korrigiert.png)                            |
| Netzwerk-Fehler-2.fls    | RT-02: Schnittstelle falsch konfiguriert, Verbindung zum Gateway 192.168.3.1 fehlt (war auf 192.168.0.10)                | Schnittstelle auf 192.168.3.1 konfiguriert.                                                       | ![Router Schnittstelle falsch konfiguriert](/N3/2/P3_2_Nr2_Fehler-gefunden.png)           | ![Router Schnittstelle korrigiert](/N3/2/P3_2_Nr2_Fehler-korrigiert.png)                            |
| Netzwerk-Fehler-3.fls    | Routingtabelle und IP von RT-3 waren falsch konfiguriert.                                                                | Routingtabelle und IP von RT-3 korrigiert.                                                        | ![Routingtabelle falsch konfiguriert](/N3/2/P3_2_Nr3-1_Fehler-gefunden.png)                 | ![Routingtabelle richtig konfiguriert](/N3/2/P3_2_Nr3-1_Fehler-korrigiert.png)                            |
| Netzwerk-Fehler-3.fls    | RT-3 Gateway-IP falsch konfiguriert mit "192.168.2.1", obwohl diese IP schon vergeben ist.                               | Gateway IP korrigiert auf "10.1.0.2".                                                             | ![Gateway IP falsch konfiguriert](/N3/2/P3_2_Nr3-2_Fehler-gefunden.png)                     | ![Gateway IP richtig konfiguriert](/N3/2/P3_2_Nr3-2_Fehler-korrigiert.png)                            |
| Netzwerk-Fehler-4.fls    | Bei RT-3 ist ein Switch statt eines Routers angeschlossen, daher keine Verbindung für die ersten beiden Subnetze möglich. | Switch entfernt, Router korrekt angeschlossen und konfiguriert.                                  | ![Switch statt ein Router, welches falsch ist](/N3/2/P3_2_Nr4_Fehler-gefunden.png)        | ![Router statt Switch, welches richtig ist](/N3/2/P3_2_Nr4_Fehler-korrigiert.png)                            |

---

## 2. Fehlersuche Journal

| **Auftrag**            | **Test / Schritt**                          | **Beobachtung / Korrektur**                                                 | **Screenshot** |
|------------------------|---------------------------------------------|------------------------------------------------------------------------------|----------------|
| Netzwerk-Fehler-1.fls  | Gateway-Konfiguration überprüft             | Gateway fehlte, auf 192.168.4.1 gesetzt.                                     | ![Gateway falsch konfiguriert](/N3/2/P3_2_Nr1_Fehler-gefunden.png) |
|                        | Ping-Test nach Korrektur            | Verbindung erfolgreich.                                                      | ![Ping-Test erfolgreich](/N3/2/P3_2_Nr1_Ping-Tests-zwischen-PCs.png)       |
| Netzwerk-Fehler-2.fls  | Schnittstellenkonfiguration überprüft       | Schnittstelle war auf 192.168.0.10 statt 192.168.3.1. Korrigiert.            | ![Router Schnittstelle falsch](/N3/2/P3_2_Nr2_Fehler-gefunden.png) |
|                        | Ping-Test nach Korrektur            | Verbindung erfolgreich.                                                      | ![Ping-Test erfolgreich](/N3/2/P3_2_Nr2_Ping-Tests-zwischen-PCs.png)       |
| Netzwerk-Fehler-3.fls  | Routingtabelle und IP von RT-3 überprüft    | Fehlerhafte Einträge gefunden und korrigiert.                                | ![Routingtabelle falsch](/N3/2/P3_2_Nr3-1_Fehler-gefunden.png)     |
|                        | Gateway-IP von RT-3 überprüft               | Gateway-IP war doppelt vergeben (192.168.2.1), auf 10.1.0.2 geändert.        | ![Gateway-IP falsch](/N3/2/P3_2_Nr3-2_Fehler-gefunden.png)         |
|                        | Ping-Test nach Korrektur            | Verbindung erfolgreich.                                                      | ![Ping-Test erfolgreich](/N3/2/P3_2_Nr3_Ping-Tests-zwischen-PCs.png)       |
| Netzwerk-Fehler-4.fls  | Hardwarekonfiguration überprüft             | Switch statt Router verwendet. Router korrekt angeschlossen.                 | ![Switch statt Router](/N3/2/P3_2_Nr4_Fehler-gefunden.png)         |
|                        | Ping-Test nach Korrektur            | Verbindung erfolgreich.                                                      | ![Ping-Test erfolgreich](/N3/2/P3_2_Nr4_Ping-Tests-zwischen-PCs.png)       |

---

## 3. Gerätekonfiguration
Um die Netzwerkkonfigurationen von den Geräten in diesem Netzwerk genauer zu verstehen, gibt es diese übersichtliche Liste: 

| Netzwerk   | Gerät      | Port      | IP-Adresse     | Subnetzmaske        | Gateway        | Hinweise                    |
|------------|------------|-----------|----------------|---------------------|---------------|-----------------------------|
| Netzwerk 1 | NB-1-1     | -         | 192.168.1.11   | 255.255.255.0       | 192.168.1.1   |                             |
| Netzwerk 1 | NB-1-2     | -         | 192.168.1.12   | 255.255.255.0       | 192.168.1.1   |                             |
| Netzwerk 1 | RT-03      | Port3     | 192.168.1.1    | 255.255.255.0       | -             | Gateway für NW 1            |
| Netzwerk 2 | NB-2-1     | -         | 192.168.2.11   | 255.255.255.0       | 192.168.2.1   |                             |
| Netzwerk 2 | NB-2-2     | -         | 192.168.2.12   | 255.255.255.0       | 192.168.2.1   |                             |
| Netzwerk 2 | RT-03      | Port4     | 192.168.2.1    | 255.255.255.0       | -             | Gateway für NW 2            |
| Router     | RT-03      | Allgemein | 10.1.0.2       | -                   | -             | Verbindung zu RT-02         |
| Router     | RT-03      | Port2     | 10.1.0.1       | 255.255.255.0       | -             | Verbindung zu RT-02         |
| Netzwerk 3 | NB-3-1     | -         | 192.168.3.11   | 255.255.255.0       | 192.168.3.1   |                             |
| Netzwerk 3 | NB-3-2     | -         | 192.168.3.12   | 255.255.255.0       | 192.168.3.1   |                             |
| Netzwerk 3 | RT-02      | Port3     | 192.168.3.1    | 255.255.255.0       | -             | Gateway für NW 3            |
| Netzwerk 4 | NB-4-1     | -         | 192.168.4.11   | 255.255.255.0       | 192.168.4.1   |                             |
| Netzwerk 4 | NB-4-2     | -         | 192.168.4.12   | 255.255.255.0       | 192.168.4.1   |                             |
| Netzwerk 4 | RT-02      | Port4     | 192.168.4.1    | 255.255.255.0       | -             | Gateway für NW 4            |
| Router     | RT-02      | Allgemein | 10.2.0.2       | -                   | -             | Verbindung zu RT-01 & RT-03 |
| Router     | RT-02      | Port2     | 10.1.0.2       | 255.255.255.0       | -             | Verbindung zu RT-03         |
| Router     | RT-02      | Port5     | 10.2.0.1       | 255.255.255.0       | -             | Verbindung zu RT-01         |
| Router     | RT-01      | Allgemein | 15.2.1.10      | -                   | -             | Verbindung ins Internet     |
| Router     | RT-01      | Port2     | 10.2.0.2       | 255.255.255.0       | -             | Verbindung zu RT-02         |
| Router     | RT-01      | Port3     | 15.2.1.9       | 255.255.255.0       | -             | Internetanbindung           |

**Warum funktioniert dieses Netzwerk?**: Das Netzwerk funktioniert, weil die Adressierung, die Gateway-Einstellungen und die Router-Verbindungen logisch und korrekt eingerichtet sind. Dadurch ist die Kommunikation sowohl innerhalb der einzelnen Netzwerke als auch zwischen den Netzwerken ohne Probleme möglich.

Somit sollte nun die Konfiguration der Geräte auf dieser Tabelle übersichtlicher sein.

## 4. Erklärung Routingtabelle

### 4.1 Was ist eine Routingtabelle?
Routingtabellen werden dazu verwendet, um zu bestimmen, wohin die Datenpakete im Netzwerk weitergeleitet werden, die über ein IP-Netzwerk übertragen werden. Die Routingtabelle dient als Adresszuordnung für Netzwerke. Sie speichert, woher (Quelle) die Datenpakete versendet werden und an wo (Ziel) diese versendet werden. 

### 4.2 Wie funktioniert eine Routingtabelle?
Die Routingtabelle funktionert so: Jedes Mal, wennn ein Paket über den Router an einen Host in einem anderen Netzwerk weitergeleitet wird, konsultiert der Router die Routing-Tabelle, um die IP-Adresse des Zielrechners und den besten Weg dorthin zu finden. Das Paket wird dann an einen benachbarten Router oder den nächsten in der entsprechenden Tabelle aufgeführten **Hop** weitergeleitet, bis es seine finale Endstation. 

### 4.3. Arten von Routingtabellen
Es gibt 2 Hauptarten von Routingtabellen, die sich in ihrer Funktionsweise unterscheiden: 
- **Statische Routen**: Die Einträge werden manuell konfiguriet und bleiben undverändert. Es sei denn, ein Systemadiministrator passt diese an. Diese Methode wird häufig in kleineren Netzwerken oder in Umgebungen mit vorhersehbarem verkehr eingesetzt. 
- **Dynamische Routingtabelle**: Hier nutzen Router Routing-Protokolle (wie RIP, OSPF oder BGP), um Routen automatisch zu berechnen und bei Änderungen im Netzwerk zu aktualisieren. Diese Methode wird oft in grossen und komplexen Netzwerken verwendet, da diese Technologien flexibler bei der Umsetzung sind. 

---

## 5. Fazit

Alle Aufgaben zu N3/2 wurden erfolgreich gelöst. Die Netzwerke funktionieren nach der Korrektur einwandfrei.  
Die Fehlersuche wurde strukturiert dokumentiert und mit Screenshots belegt (Siehe oben).

---

## 6. Anhang

- Filius-Lösungsdateien:  
  1. [Filius-Lösung_1](/N3/2/Lösungen/netzwerk-fehler-1_Loesung.fls)  
  2. [Filius-Lösung_2](/N3/2/Lösungen/netzwerk-fehler-2_Loesung.fls)  
  3. [Filius-Lösung_3](/N3/2/Lösungen/netzwerk-fehler-3_Loesung.fls)  
  4. [Filius-Lösung_4](/N3/2/Lösungen/netzwerk-fehler-4_Loesung.fls)

- Screenshots der Konfiguration und Ping-Tests (siehe oben)

---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---
