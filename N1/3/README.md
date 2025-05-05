# Netzwerk mit vier gleich grossen Subnetzen im letzten Oktett

## Aufgabenstellung 1.3

### Hands-on mit Filius

### Anforderungen:
- Dokumentieren Sie ihr Vorgehen simpel, aber möglichst sinnvoll und nachvollziehbar gemäss den unten aufgeführten Anforderungen. 
- Bauen Sie mit Filius ein funktionierendes Netzwerk. Halten Sie sich dabei an folgende Vorgaben und den Netzwerkplan und halten Sie die Namenskonvention ein.
    - 8 Computer
    - 4 Switches
    - 1 Router

**Netzwerkplan**

![Netzwerkplan](P1_3_Filius_800.jpg)


## Vorgaben:

Folgende Bedingungen sind vorgegeben und **müssen** eingehalten werden:

- Vom ISP erhalten sie den IP-Range: **25.30.120.0 /26**
- Erstellen Sie **vier gleichgrosse Subnetze** - für jede Abteilung eines.
- Die erste IP-Adresse jedes Subnets ist für den Router reserviert.
- Die Endgeräte erhalten die nächsthöheren IP-Adressen
- Namenskonvention (gemäss Netzwerkplan)


# Lösungen
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Subnetting-Berechnung

### Anzahl und Größe der Subnetze

*Benötigt:* 4 Subnetze  
*Berechnung:*  
$2^n \geq 4 \Rightarrow n = 2$  
(zusätzliche Bits für die Subnetzmaske)

*Neue Subnetzmaske:*  
Ursprünglich: /26 (255.255.255.192)  
Neu: /28 (255.255.255.240)

*Adressumfang pro Subnetz:*  
$2^{32-28} = 16$  
IP-Adressen, davon 14 nutzbare Hostadressen.

### Subnetz-Übersicht

| Subnetz | Netzadresse      | Subnetzmaske        | Nutzbare IPs                  | Broadcastadresse      |
|---------|------------------|---------------------|-------------------------------|----------------------|
| 1       | 25.30.120.0      | 255.255.255.240 (/28) | 25.30.120.1 – 25.30.120.14   | 25.30.120.15         |
| 2       | 25.30.120.16     | 255.255.255.240 (/28) | 25.30.120.17 – 25.30.120.30  | 25.30.120.31         |
| 3       | 25.30.120.32     | 255.255.255.240 (/28) | 25.30.120.33 – 25.30.120.46  | 25.30.120.47         |
| 4       | 25.30.120.48     | 255.255.255.240 (/28) | 25.30.120.49 – 25.30.120.62  | 25.30.120.63         |

Diese Tabelle zeigt nur, wie die Subnetzmasken aufgeteilt sind in Netzadresse und Broadcastadresse. Die eigentliche Lösung steht in dieser Excel-Lösungs-File: 

[Excel-Sheet mit Lösungen](/N1/3/P1_3_Netzwerk-Einteilung_Loesung.xlsx)

Hier sind ein paar Screenshots, die als Beweis der Lösung dienen sollen, falls die Excel-Datei nicht geöffnet werden kann. 

Hier der Beweis auf Filius, dass die Netzwerke und die PCs korrekt konfiguriert wurden: 
![Excel Screenshot 1 von 2](/N1/3/P1_3_Netzwerk-Einteilung_Loesung-1-2.png)
![Excel Screenshot 2 von 2](/N1/3/P1_3_Netzwerk-Einteilung_Loesung-2-2.png)

## 2. Umsetzung in Filius

### Umgesetzte Schritte im Überblick

1. **Vorlage und Netzwerkplan öffnen:**  
   Filius-Vorlage herunterladen und öffnen.  
   Netzwerkplan beachten, Namenskonvention einhalten.

2. **Subnetze zuweisen:**  
   Jedem Switch/Abteilung wird ein eigenes Subnetz zugeordnet (siehe Tabelle oben).

3. **IP-Adressen vergeben:**  
   - Die **erste IP-Adresse jedes Subnetzes** (z.B. 25.30.120.1, 25.30.120.33) ist für das Routerinterface reserviert.  
   - Die PCs erhalten zulässige IP-Adressen aus dem jeweiligen Hostbereich (z.B. PC-10 → 25.30.120.10/28).

4. **Geräte konfigurieren:**  
   - Allen Endgeräten und Switches die passenden IP-Adressen und Subnetzmasken zuweisen.  
   - Router-Interfaces entsprechend konfiguriert, damit die Geräte ausserhalb von ihrem Subnetz mit den anderen Geräten kommunizieren können.
  
Screenshot der aktuellen Konfiguration: 
![Aktuelle Konfiguration des Netzwerks](/N1/3/P1_3_Filius_Aktuelle-Konfiguration.png)

#### Erklärung:
In dieser Filius-Konfiguration wurden die IP-Adressen für die PCs in den jeweiligen Subnetzen festgelegt. Beispielsweise hat PC-3 im Subnetz "Buchhaltung" die IP 25.50.120.3 mit einem Gateway von 25.50.120.1.

### Routingtabelle: 
![Aktuelle Routingtabelle](/N1/3/P1_3_Filius_Aktuelle-Routingtabelle.png)

#### Erklärung:
Damit man auch ausserhalb pingen kann, muss die Routingtabelle konfiguriert werden. Geräte in verschiedenen Abteilungen wie GL, Verkauf, Buchhaltung, Einkauf usw. können nur dann miteinander kommunizieren, wenn sie in einem Subnetz sind. 

## 3. Test und Nachweise

Um die Funktionalität und die korrekte Konfiguration des Netzwerks zu belegen, wurden folgende Tests durchgeführt und mit Screenshots dokumentiert:

#### Ping-Tests innerhalb eines Subnetzes

Es wurde sichergestellt, dass Computer im gleichen Subnetz sich gegenseitig erreichen können.

![Ping-Test innerhalb Subnetz GL von PC-2 zu PC-3 und umgekehrt](/N1/3/P1_3_Filius-Ping-Test-PC2-zu-PC3.png)

PC-2 pingt PC-3: Antwort erhalten und umgekehrt

---

### Ping-Tests zwischen Subnetzen

Es wurde geprüft, dass Computer aus unterschiedlichen Subnetzen sich nur über den Router erreichen können.

![Ping-Test ausserhalb von Subnetz Verkauf nach Subnetz Buchhaltung](/N1/3/P1_3_Filius-Ping-Test-PC34-zu-PC19.png.png)

PC-34 pingt PC-19: Antwort erhalten und umgekehrt

![Ping-Test ausserhalb von Subnetz GL nach Subnetz Einkauf](/N1/3/P1_3_Filius-Ping-Test-PC2-zu-PC51.png.png)

PC-2 pingt PC-51: Antwort erhalten und umgekehrt

Somit funktioniert dieses Netzwerk einwandfrei.

---

## 4. Formative Fragen zur Doku

### Netzwerk mit vier gleich großen Subnetzen im letzten Oktett – Meine Antworten auf formative Fragen

#### Wieviele freie IP-Adressen gibt es in der Abteilung Buchhaltung?

In der Abteilung Buchhaltung verwende ich das Subnetz 25.30.120.32/28. Dieses Subnetz bietet insgesamt 16 IP-Adressen (berechnet als 
2<sup>32</sup> − 2<sup>28</sup> = 16). Da ich eine Adresse für den Router reserviere (25.30.120.32), bleiben 14 freie IP-Adressen für Endgeräte übrig.

#### Ist ein mögliches Wachstum der Firma berücksichtigt?

Nein, ich habe im aktuellen Netzwerkdesign kein zukünftiges Wachstum eingeplant. Mit vier Subnetzen und jeweils 14 nutzbaren Adressen pro Subnetz stoße ich schnell an Grenzen. Sollte die Firma wachsen und mehr Abteilungen oder Geräte benötigen, müsste ich das Netzwerkdesign überarbeiten.

#### Ist das Netzwerk-Design sinnvoll?

Ich finde, das Netzwerkdesign erfüllt die aktuellen Anforderungen: Es gibt vier gleich große Subnetze, die erste IP-Adresse jedes Subnetzes ist für den Router reserviert, und die Endgeräte bekommen die nächsten Adressen. Allerdings ist das Design nicht zukunftssicher (siehe vorherige Antwort). Die Wahl von /28-Subnetzen ist nur dann sinnvoll, wenn ich sicher bin, dass nicht mehr Geräte benötigt werden.

#### Gibt es Verbesserungsvorschläge bzgl. Netzwerk-Design?

Ja, ich habe mehrere Verbesserungsvorschläge:

*   **Größere Subnetze:** Wenn ich mit Wachstum rechne, sollte ich größere Subnetze wählen (zum Beispiel /27 oder /26). So habe ich mehr freie IP-Adressen pro Abteilung und muss das Netzwerk seltener anpassen.
*   **VLANs:** Mit VLANs (Virtual LANs) kann ich Abteilungen logisch trennen, ohne die Subnetzstruktur zu verändern. So kann ich mehr Geräte in einem Subnetz unterbringen und sie trotzdem voneinander isolieren.
*   **Dynamische IP-Adressvergabe (DHCP):** Ein DHCP-Server würde die IP-Adressvergabe automatisieren, die Konfiguration vereinfachen und Fehler vermeiden.

#### Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?

Um mein Netzwerkdesign gezielt zu optimieren, wären für mich folgende Informationen hilfreich:

*   **Aktuelle und geplante Anzahl der Geräte pro Abteilung:** Damit kann ich die Subnetzgröße besser planen.
*   **Wachstumspläne des Unternehmens:** Wie viele neue Abteilungen oder Mitarbeiter werden in den nächsten Jahren erwartet?
*   **Sicherheitsanforderungen:** Gibt es spezielle Sicherheitsrichtlinien, die ich bei der Netzwerkgestaltung beachten muss (zum Beispiel Abteilungsisolation)?
*   **Budgetbeschränkungen:** Wie viel Geld steht für die Modernisierung des Netzwerks zur Verfügung?
*   **Vorhandene Infrastruktur:** Welche Hardware und Software ist schon vorhanden und kann weiter genutzt werden?

---

## 5. Fazit

Das Netzwerk wurde gemäß den Vorgaben in acht gleich große Subnetze aufgeteilt, alle Geräte wurden korrekt konfiguriert und getestet. Die Dokumentation und Screenshots belegen die erfolgreiche Umsetzung.

---

## 6. Anhang

* Ausgefülltes Excel-Sheet ([Excel-Sheet mit Lösungen](/N1/3/P1_3_Netzwerk-Einteilung_Loesung.xlsx))  
* Filius-Projektdatei ([Filius-Lösungsdatei](/N1/3/P1_3_Loesung.fls))

---
> [⇧ **Zurück zu N1** (Basic)](N1/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---
<br>

