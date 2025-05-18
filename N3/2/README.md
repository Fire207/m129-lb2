# Fehlersuche im Netzwerk (mit Filius)

## Aufgabenstellung 3.2

## Situation

Sie erhalten mehrere virtuelle Netzwerke als Filiusdateien. In den Netzwerken sind jeweils Fehler vorhanden.  
Das Netzwerklayout ist für alle Aufgaben identisch:

![Netzwerkplan](netzwerk_800.png)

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

## 3. Fazit

Alle Aufgaben zu N3/2 wurden erfolgreich gelöst. Die Netzwerke funktionieren nach der Korrektur einwandfrei.  
Die Fehlersuche wurde strukturiert dokumentiert und mit Screenshots belegt (Siehe oben).

---

## 4. Anhang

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
