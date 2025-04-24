# Netzwerk mit acht gleich grossen Subnetzen im letzten Oktett

## Aufgabenstellung 1.2

### Hands-on mit Filius

### Anforderungen:
- Dokumentieren Sie ihr Vorgehen simpel, aber möglichst sinnvoll und nachvollziehbar gemäss den unten aufgeführten Anforderungen. 
- Bauen Sie mit Filius ein funktionierendes Netzwerk. Halten Sie sich dabei an folgende Vorgaben und den Netzwerkplan und halten Sie die Namenskonvention ein.
    - 16 Computer
    -  8 Switches
    -  1 Router

**Netzwerkplan**

![Netzwerkplan](P1_2_Filius_800.jpg)


### Vorgaben:

Folgende Bedingungen sind vorgegeben und **müssen** eingehalten werden:

- Vom ISP erhalten sie den IP-Range: **59.136.34.0 /24**
- Erstellen Sie **acht gleichgrosse Subnetze** - für jede Abteilung eines.


### Tasks:

**Führen Sie folgende Tasks durch:**

1. Dokumentieren Sie Ihr Vorgehen nachvollziehbar. Achten Sie darauf, dass **wichtige und nutzvolle Informationen** (wie z.B. die **Netzwerk-IDs** etc...) festgehalten werden und halten Sie sich an die allgemeinen Vorgaben des Coaches (z.B. Form der Dokumentation, Demos etc...).

2. Laden Sie [**DIESES Excel-Sheet**](P1_2_Netzwerk-Einteilung.xlsx) runter und...
    - Füllen Sie es gemäss den Vorgaben elektronisch aus.
    - Schiessen Sie einen Screenshot der **letzten zwei Subnetze** (7. und 8. Netzwerk) und ergänzen Sie diesen in Ihrer Dokumentation mit entsprechendem Text.

3.  Laden Sie [**DIESE Filius-Vorlage**](P1_2_Vorlage.fls) runter und...
    - Das definierte Netzwerk ist auf Layer 1 bereits fertig aufgebaut.
    - Konfigurieren Sie sämtliche Geräte gemäss dem vorher erstellten Excel-Sheet.
    - Achten Sie auf die **Reihenfolge** der Subnetze (diese sind von 1 bis 8 nummeriert). 
    - Berücksichtigen Sie die Namenskonvention (gemäss Netzwerkplan)
    - Die **erste IP-Adresse** jedes Subnets ist für den **Router** reserviert.


    - Die Endgeräte erhalten eine zulässige IP-Adressen in ihrem Subnetzbereich. Achten Sie dabei auch auf die Namenskonvention im Netzwerkplan (z.B. PC-**10** erhält die IP-Adresse 59.136.34.**10** /xx). Aber **nur**, wenn diese Nummer in den gültigen Bereich fällt. Andernfalls ändern Sie entweder die **IP-Adresse** oder den **Namen** des Geräts.
    Wenn Sie das Netzwerk-Design **sauber aufgezeichnet** haben, ist es einfacher, hier **keine** Fehler zu machen. 
    - Konfigurieren Sie sämtliche Geräte so, dass alles nachvollziehbar ist und einwandfrei funktioniert.
    - Testen Sie vor der Abgabe sämtliche Komponenten.
    - Demonstrieren Sie die laufende Umgebung und die Doku Ihrem Coach/Lehrer. Überlegen Sie sich vorher, wie sie das kurz und nachvollziehbar vorzeigen können.

# Lösung
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Subnetting-Berechnung

### Anzahl und Größe der Subnetze

- **Benötigt:** 8 Subnetze  
- **Berechnung:**  
  $2^n \geq 8 \Rightarrow n = 3$  
  (zusätzliche Bits für die Subnetzmaske)  

- **Neue Subnetzmaske:**  
  Ursprünglich: /24 (255.255.255.0)  
  Neu: /27 (255.255.255.224)  

- **Adressumfang pro Subnetz:**  
  $2^{32-27} = 32$  
  IP-Adressen, davon 30 nutzbare Hostadressen.

### Subnetz-Übersicht

| Subnetz | Netzadresse      | Subnetzmaske        | Nutzbare IPs                  | Broadcastadresse      |
|---------|------------------|---------------------|-----------------------------|----------------------|
| 1       | 59.136.34.0      | 255.255.255.224 (/27) | 59.136.34.1 – 59.136.34.30   | 59.136.34.31         |
| 2       | 59.136.34.32     | 255.255.255.224 (/27) | 59.136.34.33 – 59.136.34.62  | 59.136.34.63         |
| 3       | 59.136.34.64     | 255.255.255.224 (/27) | 59.136.34.65 – 59.136.34.94  | 59.136.34.95         |
| 4       | 59.136.34.96     | 255.255.255.224 (/27) | 59.136.34.97 – 59.136.34.126 | 59.136.34.127        |
| 5       | 59.136.34.128    | 255.255.255.224 (/27) | 59.136.34.129 – 59.136.34.158| 59.136.34.159        |
| 6       | 59.136.34.160    | 255.255.255.224 (/27) | 59.136.34.161 – 59.136.34.190| 59.136.34.191        |
| 7       | 59.136.34.192    | 255.255.255.224 (/27) | 59.136.34.193 – 59.136.34.222| 59.136.34.223        |
| 8       | 59.136.34.224    | 255.255.255.224 (/27) | 59.136.34.225 – 59.136.34.254| 59.136.34.255        |

Diese Tabelle zeigt nur, wie die Subnetzmasken aufgeteilt sind in Netzadresse und Broadcastadresse. Die eigentliche Lösung steht in dieser Excel-Lösungs-File: 

[Excel-Sheet mit Lösungen](/N1/2/P1_2_Netzwerk-Einteilung_Loesung.xlsx)

Hier sind ein paar Screenshots, die als Beweis der Lösung dienen sollen, falls die Excel-Datei nicht geöffnet werden kann. 

Hier der Beweis auf Filius, dass die Netzwerke und die PCs korrekt konfiguriert wurden: 
![Excel Screenshot 1 von 4](/N1/2/P1_2_Netzwerk-Einteilung_Loesung-1-4.png)
![Excel Screenshot 2 von 4](/N1/2/P1_2_Netzwerk-Einteilung_Loesung-2-4.png)
![Excel Screenshot 3 von 4](/N1/2/P1_2_Netzwerk-Einteilung_Loesung-3-4.png)
![Excel Screenshot 4 von 4](/N1/2/P1_2_Netzwerk-Einteilung_Loesung-4-4.png)

---

## 2. Umsetzung in Filius

### Umgesetzte Schritte im Überblick

1. **Vorlage und Netzwerkplan öffnen:**  
   Filius-Vorlage herunterladen und öffnen.  
   Netzwerkplan beachten, Namenskonvention einhalten.

2. **Subnetze zuweisen:**  
   Jedem Switch/Abteilung wird ein eigenes Subnetz zugeordnet (siehe Tabelle oben).

3. **IP-Adressen vergeben:**  
   - Die **erste IP-Adresse jedes Subnetzes** (z.B. 59.136.34.1, 59.136.34.33, (Sehe obige Tabelle oder Excel-Datei für die vollständige Konfiguration)) ist für das Routerinterface reserviert.  
   - Die PCs erhalten zulässige IP-Adressen aus dem jeweiligen Hostbereich (z.B. PC-10 → 59.136.34.10/27, sofern im Bereich).

4. **Geräte konfigurieren:**  
   - Allen Endgeräten und Switches die passenden IP-Adressen und Subnetzmasken zuweisen.  
   - Router-Interfaces entsprechend konfiguriert, damit die Geräte ausserhalb von ihrem Subnetz mit den anderen Geräten kommunizieren können. 

5. **Testen:**  
   - Mit Ping-Tests sicherstellen, dass Geräte im selben Subnetz miteinander kommunizieren können.  
   - Überprüfen, dass die Subnetze korrekt voneinander getrennt sind.
  
  ## 3. Test und Nachweise

Um die Funktionalität und die korrekte Konfiguration des Netzwerks zu belegen, wurden folgende Tests durchgeführt und mit Screenshots dokumentiert:

### 3.1 Funktionstest (Testing)

#### Ping-Tests innerhalb eines Subnetzes

Es wurde sichergestellt, dass Computer im gleichen Subnetz sich gegenseitig erreichen können.

![Ping-Test innerhalb Subnetz 1 von PC-10 zu PC-20 und umgekehrt](/N1/2/P1_2_Filius-Ping-Test-PC10-zwischen-PC20.png)
PC-10 pingt PC-20: Antwort erhalten und umgekehrt

---

### 3.2 Ping-Tests zwischen Subnetzen

Es wurde geprüft, dass Computer aus unterschiedlichen Subnetzen sich nur über den Router erreichen können. 

![Ping-Test ausserhalb von Subnetz 2 nach Subnetz 5](/N1/2/P1_2_Filius-Ping-ausserhalb-von-Subnetzen-2-zu-5.png)
PC-50 pingt PC-140: Antwort erhalten 

Somit funktioniert dieses Netzwerk einwandfrei. 

---

## 4. Fragen und Antworten zum Netzwerkdesign

### 1. Wieviele freie IP-Adressen gibt es in der Abteilung Einkauf?
In dem gezeigten Subnetzplan gibt es für die Abteilung Einkauf das Subnetz 6 (59.136.34.160 /27). Innerhalb dieses Subnetzes können 30 IP-Adressen verwendet werden, wobei 2 Adressen (die Netzwerk- und Broadcastadresse) reserviert sind, somit stehen 28 freie IP-Adressen für die Endgeräte der Abteilung Einkauf zur Verfügung.

### 2. Wo liegt die Grenze bzgl. Zuweisung der IPs an Mitarbeiter? (Pro Abteilung)
Die Grenze hängt von der Größe des Subnetzes ab, welches für eine bestimmte Abteilung reserviert wurde. In diesem Fall haben wir 8 gleich große Subnetze mit je 30 IP-Adressen erstellt, wobei jede Abteilung eines dieser Subnetze erhält. Die Grenze liegt somit bei maximal 30 IP-Adressen pro Abteilung.

### 3. Ist dieses Netzwerk-Design realistisch? (Kritische Begründung)
Das gezeigte Netzwerkdesign ist grundsätzlich realistisch, da es sich um ein typisches Subnetzieren eines CIDR-Bereichs handelt. Jedoch sollte berücksichtigt werden, dass /27 für größere Organisationen möglicherweise nicht ausreichend sein könnte, abhängig von der Anzahl der Endgeräte und zukünftigen Bedarf. Für den gegebenen Kontext ist es jedoch angemessen.

### 4. Gibt es Verbesserungsvorschläge bzgl. Netzwerk-Design?
Einige mögliche Verbesserungen könnten sein:
* Verwendung von kleineren Subnetzen (/28, /29) für kleinere Abteilungen, um Platz zu schaffen für zukünftigen Wachstum.
* Einführung von Standardisierung und Konsistenz in der Namenskonvention für Geräte und Subnetze.
* Überprüfung der Notwendigkeit von Routern zwischen Subnetzen, um Kosten zu sparen oder Leistung zu verbessern.

### 5. Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?
Nützliche Informationen wären:
* Die tatsächliche Anzahl der Endgeräte pro Abteilung.
* Zukünftige Wachstumspläne und Projektionen für zukünftigen IP-Bedarf.
* Verwendete Dienste (wie VoIP, Videoüberwachung usw.), die spezifische Netzwerk-Anforderungen haben könnten.
Durch Berücksichtigung dieser Punkte wäre es möglich ein besser auf die spezifischen Bedürfnisse abgestimmtes Netzwerkdesign zu erstellen.

## 5. Fazit

Das Netzwerk wurde gemäß den Vorgaben in acht gleich große Subnetze aufgeteilt, alle Geräte wurden korrekt konfiguriert und getestet.  
Die Dokumentation und Screenshots belegen die erfolgreiche Umsetzung.

---

## 6. Anhang

- Ausgefülltes Excel-Sheet ([Excel-Sheet mit Lösungen](/N1/2/P1_2_Netzwerk-Einteilung_Loesung.xlsx))  
- Filius-Projektdatei ([Filius-Lösungsdatei](/N1/2/P1_2_Loesung.fls))

---
> [⇧ **Zurück zu N1** (Basic)](N1/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---

<br>

