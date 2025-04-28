# Fehlersuche im Netzwerk (mit Filius)

## Aufgabenstellung 1.4

## Situation

Sie erhalten ein virtuelles Netzwerk als Filiusdatei. Auf den ersten Blick kommt ihnen die Aufgabe bekannt vor. **Aber vorsicht.** Bei einer genaueren Betrachtung ist zu erkennen, dass hier einiges anders ist und auch vieles nicht stimmt. Beim Re-Design haben sich mindestens **10 Fehler** eingeschlichen. ...Vielleicht sogar noch mehr.

**Netzwerkplan**

![Netzwerkplan](P1_4_Filius_800.jpg)

## Auftrag

-   Sie gehen strukturiert vor, um die **Fehler zu finden** und zu **korrigieren**.
-   Ihre ausgeführten Schritte für die **Fehlersuche** halten Sie in Ihrer **Dokumentation** fest.
-   Zusätzlich halten Sie die **gefundenen Fehler und deren Behebung** in der separaten Tabelle fest.
- Nachdem Sie sämtliche Fehler gefunden haben, testen Sie Ihr Lösungsfile mit dem Coach/Lehrer (Live-Demo)


### Tasks:

Führen Sie folgende Tasks durch:


1. Laden Sie [**DIESES Excel-Sheet**](P1_4_Netzwerk-Einteilung.xlsx) runter und...
    - Füllen Sie es gemäss den Vorgaben elektronisch aus.
    - Schiessen Sie einen Screenshot der **letzten zwei Subnetze** (7. und 8. Netzwerk) und ergänzen Sie diesen in Ihrer Dokumentation mit entsprechendem Text.

2.  Laden Sie [**DIESES Filius-File mit Fehlern**](P1_4_FEHLRER.fls) runter 
    - Analysieren und testen Sie die Netzwerkumgebung.
    - Überprüfen Sie die Konfiguration mit den Vorgaben des Netzwerkplans.
    - Korrigieren und dokumentieren Sie sämtliche Fehler (folgendes Beispiel wäre denkbar).

# Lösungen
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Excel-Sheet
Ich löste die Excel-Aufgabe so gut es ging und packe hier die [Excel-Sheet mit Lösungen](/N1/4/P1_4_Netzwerk-Einteilung_Loesung.xlsx) und ein paar Screenshots als Beweise, im Fall wenn die Excel-Datei nicht funktionieren sollte: 

![Excel Screenshot 1 von 4](/N1/4/P1_4_Netzwerk-Einteilung_Loesung-1-4.png)
![Excel Screenshot 2 von 4](/N1/4/P1_4_Netzwerk-Einteilung_Loesung-2-4.png)
![Excel Screenshot 3 von 4](/N1/4/P1_4_Netzwerk-Einteilung_Loesung-3-4.png)
![Excel Screenshot 4 von 4](/N1/4/P1_4_Netzwerk-Einteilung_Loesung-4-4.png)


## 2. Fehlersuche bei der Filius-Aufgabe
Bei der Filius-Aufgabe geht es daurm, dass ich Fehler vom Netzwerk suchen muss und alle Computer und Netzwerkgeräte richtig konfigurieren muss. Ich habe dafür

### 1. Auflistung gefundene Fehler (und Korrekturen) für die einzelnen Aufgaben

| **Gerät / Bereich**        | **Gefundener Fehler, ausgeführte Korrektur**                                                                 |
|----------------------------|--------------------------------------------------------------------------------------------------------------|
| PC-3                       | Gateway im dritten Oktett ist 82 statt 83. Korrigiert auf 83, damit die Gateway-IP stimmt.                  |
| PC-10                      | IP-Adresse im vierten Oktett ist 11 statt 10. Korrigiert auf 10.                                            |
| PC-10                      | Gateway im letzten Oktett ist 8 statt 9. Korrigiert auf 9, da 8 die Netzadresse ist.                        |
| PC-26                      | Subnetzmaske im zweiten Oktett ist 252 statt 255. Korrigiert auf 255.                                       |
| PC-27                      | Gateway im ersten Oktett ist 107 statt 170. Korrigiert auf 170.                                             |
| PC-43                      | Gateway-IP fehlt. Korrigiert und auf 170.11.83.41 gesetzt.                                                  |
| PC-50                      | Letztes Oktett der IP ist 250 statt 50. Korrigiert auf 50.                                                  |
| PC-51                      | Subnetzmaske ist 255.255.248.0 statt 255.255.255.248. Korrigiert auf 255.255.255.248.                       |                  |
| PC-59                      | Gateway ist 170.11.83.59 statt 170.11.83.57. Korrigiert auf 170.11.83.57.                                   |
| Routingtabelle Subnetz 4   | Gateway ist 170.11.83.27 statt 170.11.83.25. Korrigiert auf 170.11.83.
| Routingtabelle Subnetz 7   | Gateway Subnetzmaske ist auf 225.255.252.248, welches falsch ist. Korrigiert auf 255.255.255.248.    |25.                                   |

---

### 2. Fehlersuche Journal

| **Ausgeführter Test**          | **Beobachtetes Resultat / (Ausgeführte Korrektur)**                                                      |
|-------------------------------|-----------------------------------------------------------------------------------------------------------|
| Ping-Test innerhalb der Subnetze | Kommunikation funktioniert nur teilweise, einige Hosts nicht erreichbar. Fehlerhafte IPs und Gateways identifiziert und korrigiert. |
| Ping-Test zwischen Subnetzen     | Kommunikation teilweise nicht möglich. Fehlerhafte Gateway-Adressen und Routingeinträge gefunden und angepasst. |
| Überprüfung Subnetzmasken        | Falsche Subnetzmasken bei PC-26 und PC-51 entdeckt und auf korrekte Werte geändert.                     |
| Überprüfung Routingtabelle       | Fehlerhaften Gateway-Eintrag im vierten Subnetz gefunden und korrigiert.                                |
| Kontrolle auf fehlende Gateways  | Fehlende Gateway-IP bei PC-43 ergänzt.                                                                  |
| Kontrolle IP-Adressbereiche      | Falsche IPs bei PC-10 und PC-50 identifiziert und korrigiert.                                           |
| Kontrolle auf Netzadressen       | Gateway von PC-10 auf gültige Hostadresse angepasst.                                                    |
| Kontrolle Oktettwerte            | Falsche Werte im ersten und zweiten Oktett bei PC-27 und PC-26 korrigiert.                              |

---

### 3. Screenshots als Beweis, dass es funktioniert
#### Innerhalb des Subnetzes: 
![Ping innerhalb vom Subnetz](/N1/4/P1_4_Filius-Ping-Test-PC2-zu-PC3.png)
Erklärung: Der Ping-Test zwischen PC02 und PC03 im ersten Subnetz war erfolgreich. 

#### Ausserhalb von Subnetzen: 
![Ping zwischen Subnetzen 1](/N1/4/P1_4_Filius-Ping-Test-PC2-zu-PC10.png)
Erklärung: Der Ping-Test zwischen PC02 (Subbnetz 1) und PC10 (Subnetz 2) war erfolgreich.

![Ping zwischen Subnetzen 2](/N1/4/P1_4_Filius-Ping-Test-PC18-zu-PC42.png)
Erklärung: Der Ping-Test zwischen PC18 (Subbnetz 3) und PC42 (Subnetz 6) war erfolgreich.

![Ping vom ersten Subnetzen zum letzen](/N1/4/P1_4_Filius-Ping-Test-PC2-zu-PC59.png)
Erklärung: Der Ping-Test zwischen PC02 (Subbnetz 1) und PC59 (Subnetz 8) war erfolgreich.

---

## 3. Fazit

Das waren alle Fehler, die ich in dieser Aufgabe finden konnte und somit ist auch Niveau 1 (N1) beendet. 

---

## 4. Anhang

- Ausgefülltes Excel-Sheet ([Excel-Sheet mit Lösungen](/N1/4/P1_4_Netzwerk-Einteilung_Loesung.xlsx))  
- Filius-Projektdatei ([Filius-Lösungsdatei](/N1/4/P1_4_Loesung.fls))

---

> [⇧ **Zurück zu N1** (Basic)](N1/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---


<br>