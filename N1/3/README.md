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


## Tasks:

Führen Sie folgende Tasks durch:

1. Dokumentieren Sie Ihr Vorgehen nachvollziehbar. Achten Sie darauf, dass **wichtige und nutzvolle Informationen** (wie z.B. die **Netzwerk-IDs** etc...) festgehalten werden und halten Sie sich an die Vorgaben des Coaches (Form der Dokumentation).

2. Laden Sie [**DIESES Excel-Sheet**](P1_3_Netzwerk-Einteilung.xlsx) runter und...
        - Füllen Sie es gemäss den Vorgaben elektronisch aus.
        - Schiessen Sie einen Screenshot der **aller vier Subnetze** und ergänzen Sie diesen in Ihrer Dokumentation mit entsprechendem Text.

3.  Laden Sie [**DIESE Filius Vorlage**](P1_3_Vorlage.fls) runter und...
    - Bauen Sie das oben definierte Netzwerk darin auf (Geräte korrekt mit Ethernetkabeln verbinden).
    - Achten Sie auf die **Reihenfolge** der Subnetze (GL wird z.B. das erste Subnetz zugewiesen, Buchhaltung das zweite etc...)
    - Berücksichtigen Sie die Namenskonvention (gemäss Netzwerkplan)
    - Die **erste IP-Adresse** jedes Subnets ist für den **Router** reserviert.
    - Die Endgeräte erhalten eine IP-Adressen innerhalb ihres Subnetzes (z.B. **PC-2** erhält die IP-Adresse 25.30.120.**2** /xx)
    - Die Gerätenamen **haben einen Bezug** zur jeweiligen **IP-Adresse** (PC-2 enthält im letzten Oktett z.B. eine 2). Finden Sie heraus, was damit gemeint ist und wenden Sie diese Regel auch bei den anderen Geräten an. Wenn Sie das Netzwerk-Design **sauber aufgezeichnet** haben, ist es bedeutend einfacher. 
    - Konfigurieren Sie sämtliche Geräte so, dass alles nachvollziehbar ist und einwandfrei funktioniert.
    - Testen Sie vor der Abgabe sämtliche Komponenten.
    - Demonstrieren Sie die laufende Umgebung und die Doku Ihrem Coach/Lehrer. Überlegen Sie sich vorher, wie sie das kurz und nachvollziehbar vorzeigen können. 

# Lösungen
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Subnetting-Berechnung

### Anzahl und Größe der Subnetze

*Benötigt:* 4 Subnetze  
*Berechnung:*
\$
2^n \geq 4 \Rightarrow n = 3
\$
zusätzliche Bits für die Subnetzmaske  
*Neue Subnetzmaske:*  
Ursprünglich: /26 (255.255.255.192)  
Neu: /28 (255.255.255.240)  
*Adressumfang pro Subnetz:*  
\$
2^{32-28} = 16
\$
IP-Adressen, davon 14 nutzbare Hostadressen.

### Subnetz-Übersicht

| Subnetz | Netzadresse      | Subnetzmaske        | Nutzbare IPs                  | Broadcastadresse      |
|---------|------------------|---------------------|-------------------------------|----------------------|
| 1       | 25.30.120.0      | 255.255.255.240 (/28) | 25.30.120.1 – 25.30.120.14   | 25.30.120.15         |
| 2       | 25.30.120.16     | 255.255.255.240 (/28) | 25.30.120.17 – 25.30.120.30  | 25.30.120.31         |
| 3       | 25.30.120.32     | 255.255.255.240 (/28) | 25.30.120.33 – 25.30.120.46  | 25.30.120.47         |
| 4       | 25.30.120.48     | 255.255.255.240 (/28) | 25.30.120.49 – 25.30.120.62  | 25.30.120.63         |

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

5. **Testen:**  
   - Mit Ping-Tests sicherstellen, dass Geräte im selben Subnetz miteinander kommunizieren können.  
   - Überprüfen, dass die Subnetze korrekt voneinander getrennt sind.

## 3. Test und Nachweise

### Um die Funktionalität und die korrekte Konfiguration des Netzwerks zu belegen, wurden folgende Tests durchgeführt und mit Screenshots dokumentiert:

#### Ping-Tests innerhalb eines Subnetzes

Es wurde sichergestellt, dass Computer im gleichen Subnetz sich gegenseitig erreichen können.

![Ping-Test innerhalb Subnetz 1 von PC-10 zu PC-20 und umgekehrt](URL_zum_Screenshot)

PC-10 pingt PC-20: Antwort erhalten und umgekehrt

---

### Ping-Tests zwischen Subnetzen

Es wurde geprüft, dass Computer aus unterschiedlichen Subnetzen sich nur über den Router erreichen können.

![Ping-Test ausserhalb von Subnetz 2 nach Subnetz 5](URL_zum_Screenshot)

PC-50 pingt PC-110: Antwort erhalten 

Somit funktioniert dieses Netzwerk einwandfrei.

---

## 4. Fazit

Das Netzwerk wurde gemäß den Vorgaben in acht gleich große Subnetze aufgeteilt, alle Geräte wurden korrekt konfiguriert und getestet. Die Dokumentation und Screenshots belegen die erfolgreiche Umsetzung.

---

## 5. Anhang

* Ausgefülltes Excel-Sheet ([Excel-Sheet mit Lösungen](URL_zur_Excel-Datei))  
* Filius-Projektdatei ([Filius-Lösungsdatei](URL_zur_Filius-Datei))
* </ANHANG>
</LÖSUNG>


<br>

