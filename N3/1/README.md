# Fehlersuche im Netzwerk (mit Filius)

## Aufgabenstellung 3.1

## Situation

Sie erhalten mehrere virtuelle Netzwerke als Filiusdateien. In den Netzwerken ist jeweils ein Fehler vorhanden.  
Das Netzwerklayout ist für alle Aufgaben identisch:

![Netzwerkplan](netzwerk_800.png)

## Auftrag

-   Sie gehen strukturiert vor um die **Fehler zu finden** und zu
    **korrigieren**.
-   Ihre ausgeführten Schritte für die **Fehlersuche** halten Sie in Ihrer **Dokumentation** fest.
-   Zusätzlich halten Sie die **gefundenen Fehler und deren Behebung** in der separaten Tabelle fest.
- Nachdem Sie sämtliche Fehler gefunden haben, testen Sie Ihr Lösungsfile mit dem Coach/Lehrer (Live-Demo)

<br>

## Files für das Troubleshooting

1. [Netzwerk-Fehler-1](/N3/1/Vorlagen/Netzwerk-Fehler-1.fls)
2. [Netzwerk-Fehler-2](/N3/1/Vorlagen/Netzwerk-Fehler-2.fls)
3. [Netzwerk-Fehler-3](/N3/1/Vorlagen/Netzwerk-Fehler-3.fls)
4. [Netzwerk-Fehler-4](/N3/1/Vorlagen/Netzwerk-Fehler-4.fls)
5. [Netzwerk-Fehler-5](/N3/1/Vorlagen/Netzwerk-Fehler-5.fls)

# Meine Lösung
Dieser Abschnitt der Dokumentation beschreibt die identifizierten Fehler in den 5 kommenden Filius-Aufträgen, sowie die durchgeführten Korrekturen, um die Funktionalität wiederherzustellen. 
Die Lösungsdateien befinden sich im Lösungsordner und haben das "Loesung" am Ende jeder Datei. 

Die Darstellung der Screenshots in den Tabellen könnte etwas grösser sein. Wenn man auf diese Bilder klickt, werden sie in einem neuen Tab geöffnet. Die Bilder werden im neuen Tab dann einzeln grösser erscheinen. 

## 1. Übersicht: Fehler, Korrekturen & Screenshots

| **Auftrag**                | **Fehlerbeschreibung**                                                                                       | **Korrektur**                                                        | **Screenshot Fehler**                                   | **Screenshot Korrektur / Test**                        |
|----------------------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------|--------------------------------------------------------|
| Netzwerk-Fehler-1.fls      | PC_NW1-4: Falsche Subnetzmaske (255.255.255.0 statt 255.255.255.192)                                       | Subnetzmaske auf 255.255.255.192 geändert                            | ![Falsche Subnetzmaske](/N3/1/P3_1_Nr1_Fehler-gefunden.png)     | ![Ping-Test](/N3/1/P3_1_Nr1_Ping-Tests-zwischen-PCs.png)   |
| Netzwerk-Fehler-2.fls      | PC_NW1-4: Falscher Gateway (192.168.1.2 statt 192.168.1.1)                                                 | Gateway auf 192.168.1.1 geändert                                     | ![Falsches Gateway](/N3/1/P3_1_Nr2_Fehler-gefunden.png)| ![Ping-Test](/N3/1/P3_1_Nr2_Ping-Tests-zwischen-PCs.png)|
| Netzwerk-Fehler-3.fls      | PC_NW1_1: APIPA-Adresse (169.254.1.1) statt gültiger IP                                                     | IP-Adresse auf 192.168.1.11 gesetzt                                  | ![APIPA-Adresse](/N3/1/P3_1_Nr3_Fehler-gefunden.png)   | ![Ping-Test](/N3/1/P3_1_Nr3_Ping-Tests-zwischen-PCs.png)|
| Netzwerk-Fehler-4.fls      | Router_NW2: Falsche Subnetzmaske in Routingtabelle (255.255.255.252 statt 255.255.255.192)                  | Subnetzmaske in Routingtabelle korrigiert                            | ![Routing-Fehler](/N3/1/P3_1_Nr4_Fehler-gefunden.png)  | ![Ping-Test](/N3/1/P3_1_Nr4_Ping-Tests-zwischen-PCs.png)|
| Netzwerk-Fehler-5.fls      | Router_NW2: Fehlerhafte Schnittstellen, Netzwerk funktioniert nicht                                         | Schnittstellen entfernt und korrekt neu hinzugefügt                  | ![Router-Fehler](/N3/1/P3_1_Nr5_Fehler-gefunden.png)<br>![Schnittstellen-Fehler](/N3/1/P3_1_Nr5_Schnittstellen-Fehler.png) | ![Ping-Test](/N3/1/P3_1_Nr5_Ping-Tests-zwischen-PCs.png)|

---

## 2. Fehlersuche Journal

| **Auftrag**            | **Test / Schritt**                             | **Beobachtung / Korrektur**                                                                 | **Screenshot**                                      |
|------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Netzwerk-Fehler-1.fls  | Ping von PC_NW1-4 zu PC_NW3-2                  | Ping fehlgeschlagen.                                                                        | (Kein Screenshot vorhanden)                                                    |
|                        | IP-Konfiguration PC_NW1-4 überprüft            | Subnetzmaske war 255.255.255.0 statt 255.255.255.192. Korrigiert.                           | ![Falsche Subnetzmaske](/N3/1/P3_1_Nr1_Fehler-gefunden.png)  |
|                        | Ping erneut                                    | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr1_Ping-Tests-zwischen-PCs.png)     |
| Netzwerk-Fehler-2.fls  | Ping von PC_NW1-4 zum Gateway                  | Ping fehlgeschlagen.                                                                        | (Kein Screenshot vorhanden)                                                    |
|                        | Gateway-Konfiguration PC_NW1-4 überprüft       | Gateway war 192.168.1.2 statt 192.168.1.1. Korrigiert.                                      | ![Falsches Gateway](/N3/1/P3_1_Nr2_Fehler-gefunden.png)      |
|                        | Ping erneut                                    | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr2_Ping-Tests-zwischen-PCs.png)     |
| Netzwerk-Fehler-3.fls  | IP-Adresse von PC_NW1_1 überprüft              | APIPA-Adresse (169.254.1.1) entdeckt.                                                       | ![APIPA-Adresse](/N3/1/P3_1_Nr3_Fehler-gefunden.png)         |
|                        | IP-Adresse geändert                            | Neue IP: 192.168.1.11 gesetzt.                                                             |                                                     |
|                        | Ping-Test                                      | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr3_Ping-Tests-zwischen-PCs.png)     |
| Netzwerk-Fehler-4.fls  | Routingtabelle Router_NW2 überprüft            | Subnetzmaske war 255.255.255.252 statt 255.255.255.192. Korrigiert.                         | ![Routing-Fehler](/N3/1/P3_1_Nr4_Fehler-gefunden.png)        |
|                        | Ping-Test zwischen Subnetzen                   | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr4_Ping-Tests-zwischen-PCs.png)     |
| Netzwerk-Fehler-5.fls  | Schnittstellen Router_NW2 überprüft            | Fehlerhafte Schnittstellen entdeckt.                                                        | ![Router-Fehler](/N3/1/P3_1_Nr5_Fehler-gefunden.png)<br>![Schnittstellen-Fehler](/N3/1/P3_1_Nr5_Schnittstellen-Fehler.png) |
|                        | Schnittstellen entfernt und neu hinzugefügt    | Korrekte Konfiguration hergestellt.                                                         |                                                     |
|                        | Ping-Test                                      | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr5_Ping-Tests-zwischen-PCs.png)     |


---

## 3. Gerätekonfiguration
Um die Netzwerkkonfigurationen von den Geräten in diesem Netzwerk genauer zu verstehen, gibt es diese übersichtliche Liste: 

| Netzwerk   | Gerät           | Port         | IP-Adresse      | Subnetzmaske         | Gateway          | Hinweise                 |
|------------|-----------------|--------------|-----------------|----------------------|------------------|--------------------------|
| Netzwerk 1 | PC_NW1_1        | -            | 192.168.1.11    | 255.255.255.192      | 192.168.1.1      |                          |
| Netzwerk 1 | PC_NW1_2        | -            | 192.168.1.12    | 255.255.255.192      | 192.168.1.1      |                          |
| Netzwerk 1 | PC_NW1_3        | -            | 192.168.1.13    | 255.255.255.192      | 192.168.1.1      |                          |
| Netzwerk 1 | PC_NW1_4        | -            | 192.168.1.14    | 255.255.255.192      | 192.168.1.1      |                          |
| Netzwerk 1 | Router_NW1      | Allgemein    | 192.168.1.194   | -                    | -                |                          |
| Netzwerk 1 | Router_NW1      | Port2        | 192.168.1.1     | 255.255.255.192      | -                | Zu PCs NW1               |
| Netzwerk 4 | Router_NW1      | Port3        | 192.168.1.193   | 255.255.255.252      | -                | Verbindung zu NW4        |
| Netzwerk 2 | PC_NW2_1        | -            | 192.168.1.71    | 255.255.255.192      | 192.168.1.65     |                          |
| Netzwerk 2 | PC_NW2_2        | -            | 192.168.1.71    | 255.255.255.192      | 192.168.1.65     | (vermutlich Tippfehler, evtl. 72?) |
| Netzwerk 2 | Router_NW2      | Allgemein    | 192.168.1.194   | -                    | -                |                          |
| Netzwerk 2 | Router_NW2      | Port2        | 192.168.1.65    | 255.255.255.252      | -                | Verbindung zu NW4        |
| Netzwerk 5 | Router_NW2      | Port3        | 192.168.1.197   | -                    | -                | Verbindung zu NW5        |
| Netzwerk 3 | PC_NW3_1        | -            | 192.168.1.141   | 255.255.255.192      | 192.168.1.129    |                          |
| Netzwerk 3 | PC_NW3_2        | -            | 192.168.1.142   | 255.255.255.192      | 192.168.1.129    |                          |
| Netzwerk 3 | Router_NW3      | Allgemein    | 192.168.1.197   | -                    | -                |                          |
| Netzwerk 3 | Router_NW3      | Port2        | 192.168.1.198   | 255.255.255.252      | -                | Verbindung zu NW5        |
| Netzwerk 3 | Router_NW3      | Port3        | 192.168.1.129   | 255.255.255.192      | -                | Zu PCs NW3               |

Somit sollte nun die Konfiguration der Geräte zu diesen Aufgaben übersichtlicher sein. 

---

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

Alle Aufgaben zu N3/1 wurden erfolgreich gelöst. Die Netzwerke funktionieren nach der Korrektur einwandfrei. Die Fehlersuche wurde strukturiert dokumentiert und mit Screenshots belegt. Obwohl das Netzwerklayout bei allen 5 Aufgaben gleich aussah, unterschieden sich die Probleme nur pro Gerät. Mir machte es Spass den Problemen auf den Grund zu gehen und diese zu

---

<br>


## 6. Anhang

- Filius-Lösungsdateien: 
  1. [Filius-Lösung_1](/N3/1/Lösungen/Netzwerk-Fehler-1_Loesung.fls)
  2. [Filius-Lösung_2](/N3/1/Lösungen/Netzwerk-Fehler-2_Loesung.fls)
  3. [Filius-Lösung_3](/N3/1/Lösungen/Netzwerk-Fehler-3_Loesung.fls)
  4. [Filius-Lösung_4](/N3/1/Lösungen/Netzwerk-Fehler-4_Loesung.fls)
  5. [Filius-Lösung_5](/N3/1/Lösungen/Netzwerk-Fehler-5_Loesung.fls)

- Screenshots der Konfiguration und Ping-Tests (siehe oben)

---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---
