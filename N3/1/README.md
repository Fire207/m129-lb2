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
| Netzwerk-Fehler-1.fls  | Ping von PC_NW1-4 zu PC_NW3-2                  | Ping fehlgeschlagen.                                                                        |                                                     |
|                        | IP-Konfiguration PC_NW1-4 überprüft            | Subnetzmaske war 255.255.255.0 statt 255.255.255.192. Korrigiert.                           | ![Falsche Subnetzmaske](/N3/1/P3_1_Nr1_Fehler-gefunden.png)  |
|                        | Ping erneut                                    | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr1_Ping-Tests-zwischen-PCs.png)     |
|------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Netzwerk-Fehler-2.fls  | Ping von PC_NW1-4 zum Gateway                  | Ping fehlgeschlagen.                                                                        |                                                     |
|                        | Gateway-Konfiguration PC_NW1-4 überprüft       | Gateway war 192.168.1.2 statt 192.168.1.1. Korrigiert.                                      | ![Falsches Gateway](/N3/1/P3_1_Nr2_Fehler-gefunden.png)      |
|                        | Ping erneut                                    | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr2_Ping-Tests-zwischen-PCs.png)     |
|------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Netzwerk-Fehler-3.fls  | IP-Adresse von PC_NW1_1 überprüft              | APIPA-Adresse (169.254.1.1) entdeckt.                                                       | ![APIPA-Adresse](/N3/1/P3_1_Nr3_Fehler-gefunden.png)         |
|                        | IP-Adresse geändert                            | Neue IP: 192.168.1.11 gesetzt.                                                             |                                                     |
|                        | Ping-Test                                      | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr3_Ping-Tests-zwischen-PCs.png)     |
|------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Netzwerk-Fehler-4.fls  | Routingtabelle Router_NW2 überprüft            | Subnetzmaske war 255.255.255.252 statt 255.255.255.192. Korrigiert.                         | ![Routing-Fehler](/N3/1/P3_1_Nr4_Fehler-gefunden.png)        |
|                        | Ping-Test zwischen Subnetzen                   | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr4_Ping-Tests-zwischen-PCs.png)     |
|------------------------|------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Netzwerk-Fehler-5.fls  | Schnittstellen Router_NW2 überprüft            | Fehlerhafte Schnittstellen entdeckt.                                                        | ![Router-Fehler](/N3/1/P3_1_Nr5_Fehler-gefunden.png)<br>![Schnittstellen-Fehler](/N3/1/P3_1_Nr5_Schnittstellen-Fehler.png) |
|                        | Schnittstellen entfernt und neu hinzugefügt    | Korrekte Konfiguration hergestellt.                                                         |                                                     |
|                        | Ping-Test                                      | Ping erfolgreich nach Korrektur.                                                            | ![Ping-Test](/N3/1/P3_1_Nr5_Ping-Tests-zwischen-PCs.png)     |


---

## 3. Fazit

Alle Aufgaben zu N3/1 wurden erfolgreich gelöst. Die Netzwerke funktionieren nach der Korrektur einwandfrei. Die Fehlersuche wurde strukturiert dokumentiert und mit Screenshots belegt.

---

<br>


## 4. Anhang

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
