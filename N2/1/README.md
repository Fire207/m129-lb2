# Netzwerk mit vier gleich grossen Subnetzen über zwei Oktette

## Aufgabenstellung 2.1

### Hands-on mit Cisco Packet Tracer

### Anforderungen:
- Dokumentieren Sie ihr Vorgehen simpel, aber möglichst sinnvoll und nachvollziehbar gemäss den unten aufgeführten Anforderungen. 
- Bauen Sie mit Cisco Packet Tracer ein funktionierendes Netzwerk. Halten Sie sich dabei an folgende Vorgaben und den Netzwerkplan und halten Sie die Namenskonvention ein.
    - 8 Computer
    - 4 Switches
    - 1 Router

**Netzwerkplan**

![Netzwerkplan](P2_1_netzwerkplan_800.jpg)


**Vorgaben:**

Folgende Bedingungen sind vorgegeben und **müssen** eingehalten werden:

- Vom ISP erhalten sie den IP-Range: **133.95.48.0 /23**
- Erstellen Sie **vier gleichgrosse Subnetze** - für jede Abteilung eines.

# Meine Lösung
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Subnetting-Berechnung

Der Bereich 133.95.48.0/23 umfasst 512 Adressen (zwei /24-Netze zusammengefasst).

Um vier gleich große Subnetze zu erhalten:

- **Benötigt:** 4 Subnetze
- **Berechnung:**  
  $2^n \geq 4 \Rightarrow n = 2$ zusätzliche Bits für die Subnetzmaske
- **Neue Subnetzmaske:**  
  Ursprünglich: /23 (255.255.254.0)  
  Neu: /25 (255.255.255.128)
- **Adressumfang pro Subnetz:**  
  $2^{32-25} = 128$ IP-Adressen, davon 126 nutzbare Hostadressen.

---

## 2. Subnetzaufteilung und Gerätezuordnung

| Subnetz | Abteilung     | Network-ID        | Subnetzmaske           | Erste Host-IP      | Letzte Host-IP      | Broadcast           | Beispiel-PCs         |
|---------|--------------|-------------------|------------------------|--------------------|---------------------|---------------------|----------------------|
| 1       | GL           | 133.95.48.0       | 255.255.255.128 (/25)  | 133.95.48.1        | 133.95.48.126       | 133.95.48.127       | PC-8050, PC-8080     |
| 2       | Buchhaltung  | 133.95.48.128     | 255.255.255.128 (/25)  | 133.95.48.129      | 133.95.48.254       | 133.95.48.255       | PC-8130, PC-8140     |
| 3       | Verkauf      | 133.95.49.0       | 255.255.255.128 (/25)  | 133.95.49.1        | 133.95.49.126       | 133.95.49.127       | PC-9050, PC-9080     |
| 4       | Einkauf      | 133.95.49.128     | 255.255.255.128 (/25)  | 133.95.49.129      | 133.95.49.254       | 133.95.49.255       | PC-9130, PC-9140     |

---

## 3. Excel-Sheet

Ich löste die Excel-Aufgabe so gut es ging und packe hier die [Excel-Sheet mit Lösungen](/N2/1/P2_1_Netzwerk-Einteilung_Loesung.xlsx) und ein paar Screenshots als Beweise, im Fall wenn die Excel-Datei nicht funktionieren sollte: 
![Excel Screenshot 1 von 2](/N2/1/P2_1_Netzwerk-Einteilung_Loesung-1-2.png)
![Excel Screenshot 2 von 2](/N2/1/P2_1_Netzwerk-Einteilung_Loesung-2-2.png)


---

## 4. Geräte- und IP-Konfiguration
Nun kann ich das Netwzerk konfigurieren. Ich habe bis jetzt nur das Netzwerk angeschlossen, aber noch keine Konfiguration gemacht. Das würde nämlich so aussehen:
![CISCO Paket Tracer Konfiguration noch nicht konfiguriert](/N2/1/P2_1_Netzwerk%20verbunden,%20ohne%20Konf.png)

Nun vergebe ich dem Netzwerk eine Konfiguration. 

| Subnetz      | Gerät         | IP-Adresse        | Gateway           | Subnetzmaske         |
|--------------|--------------|-------------------|-------------------|----------------------|
| GL           | Router       | 133.95.48.1       | -                 | 255.255.255.128      |
| GL           | PC-8050      | 133.95.48.50      | 133.95.48.1       | 255.255.255.128      |
| GL           | PC-8080      | 133.95.48.80      | 133.95.48.1       | 255.255.255.128      |
| Buchhaltung  | Router       | 133.95.48.129     | -                 | 255.255.255.128      |
| Buchhaltung  | PC-8130      | 133.95.48.130     | 133.95.48.129     | 255.255.255.128      |
| Buchhaltung  | PC-8140      | 133.95.48.140     | 133.95.48.129     | 255.255.255.128      |
| Verkauf      | Router       | 133.95.49.1       | -                 | 255.255.255.128      |
| Verkauf      | PC-9050      | 133.95.49.50      | 133.95.49.1       | 255.255.255.128      |
| Verkauf      | PC-9080      | 133.95.49.80      | 133.95.49.1       | 255.255.255.128      |
| Einkauf      | Router       | 133.95.49.129     | -                 | 255.255.255.128      |
| Einkauf      | PC-9130      | 133.95.49.130     | 133.95.49.129     | 255.255.255.128      |
| Einkauf      | PC-9140      | 133.95.49.140     | 133.95.49.129     | 255.255.255.128      |

So soll die Konfiguration aussehen, wenn alles konfiguriert ist und funktioniert: 
![Das Netzwerk zeigt keine Fehler auf](/N2/1/P2_1_Fertiges%20Netzwerk.png)

**Hinweis:**  
Die Gerätenamen enthalten einen Bezug zur IP-Adresse (z.B. PC-8130 → 130 im letzten Oktett).

---

## 5. Vorgehen und Umsetzung

1. Ich habe alle Geräte im Cisco Packet Tracer wie im Netzwerkplan verbunden.
2. Ich habe allen PCs und dem Router die oben zugeordneten IP-Adressen und Subnetzmasken zugewiesen.
3. Ich habe alle Netzwerkkarten aktiviert.
4. Ich habe mit Ping-Tests geprüft, ob die Kommunikation innerhalb und zwischen den Abteilungen funktioniert.
5. Ich habe Screenshots der Konfiguration und der erfolgreichen Ping-Tests gemacht (z.B. für Subnetz 3 und 4).

---

## 6. Beweis der Funktionalität

- Alle Kabel sind zu den richtigen Schnittstellen verbunden.
- An jedem Interface wurde die IP und die richtige Subnetzmaske eingetragen und alle Netzwerkkarten wurden aktiviert.
- Das Netzwerk funktioniert in allen Abteilungen.
- Ping-Tests zwischen den PCs in allen Subnetzen waren erfolgreich.

![Screenshot als Beweis](/N2/1/P2_1_Netzwerk-funktioniert.png)
Der Ping-Test funktioniert in allen Abteilungen. Innerhalb und zwischen Subnetzen funktionieren ebenfalls. 

---

## 7. Aufgetretene Fehler
### 1. Port einschalten: 
Bei einem Fehler wunderte ich mich, warum das Netzwerk nicht richtig funktioniert. Es stellt sich heraus, dass ich die Ports beim Router noch nicht einschaltete. Als mir das bewusst wurde, war mir klar, wo der Übeltäter war. 
![Der aufgetretener Fehler zeigte war, dass ich die Ports nicht einschaltete](/N2/1/Port%20einschalten.png)

## 8. Formative Fragen

### 1. Wieviele freie IP-Adressen gibt es in der Abteilung Einkauf?

In der Abteilung Einkauf habe ich das Subnetz `133.95.49.128/25` konfiguriert. Dieses Subnetz umfasst insgesamt 128 IP-Adressen, wovon 126 nutzbar sind (Network-ID und Broadcast-Adresse fallen weg). Ich habe drei IPs vergeben: eine für das Router-Interface (`133.95.49.129`) und zwei für die PCs (`133.95.49.130` und `133.95.49.140`). Somit verbleiben **123 freie IP-Adressen** in der Abteilung Einkauf.

---

### 2. Ist ein mögliches Wachstum der Firma berücksichtigt?

Ja, ich habe bei meinem Design ein deutliches Wachstum der Firma berücksichtigt. Mit jeweils 126 nutzbaren IP-Adressen pro Subnetz und aktuell nur 2-3 genutzten Adressen pro Abteilung biete ich sehr viel Spielraum für zukünftige Erweiterungen. Der Bereich `133.95.48.0/23` wurde zwar in vier gleich große Subnetze aufgeteilt, aber jedes dieser Subnetze kann eine deutliche Vergrößerung der Abteilungen auffangen.

---

### 3. Ist das Netzwerk-Design sinnvoll?

Ich finde das Netzwerk-Design grundsätzlich sinnvoll. Die logische Trennung nach Abteilungen (GL, Buchhaltung, Verkauf, Einkauf) mit je einem eigenen Subnetz ermöglicht eine klare Struktur und vereinfacht die Administration. Die zentralisierte Router-Topologie mit dem RT-001 als Mittelpunkt ist eine zuverlässige und bewährte Lösung für kleine bis mittelgroße Unternehmen. Die gewählte Subnetzmaske (/25) bietet genügend IP-Adressen für jede Abteilung und die Namenskonvention mit Bezug zur IP-Adresse erleichtert das Management.

---

### 4. Gibt es Verbesserungsvorschläge bzgl. Netzwerk-Design?

Für eine optimierte Version meines Netzwerk-Designs würde ich folgende Verbesserungen vorschlagen:

- **Implementierung von VLANs:** Statt nur physischer Trennung könnte ich VLANs einrichten, um Broadcast-Verkehr zu reduzieren und die Sicherheit zu erhöhen.
- **DHCP-Server:** Ich könnte einen DHCP-Server pro Subnetz einrichten, um die IP-Vergabe zu automatisieren.
- **Redundante Verbindungen:** Für erhöhte Ausfallsicherheit könnte ich redundante Verbindungen und Geräte einplanen.
- **Firewall-Integration:** Eine Firewall zwischen WAN und den internen Netzwerken würde die Sicherheit verbessern.
- **QoS-Regeln:** Quality of Service könnte für prioritisierten Verkehr bestimmter Anwendungen eingerichtet werden.

---

### 5. Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?

Für einen detaillierteren Optimierungsvorschlag bräuchte ich folgende zusätzliche Informationen:

- **Genaue Mitarbeiterzahl pro Abteilung:** Um die tatsächlich benötigte Anzahl von IP-Adressen besser einschätzen zu können.
- **Spezielle Anwendungen:** Ob bestimmte Abteilungen spezielle Netzwerkanforderungen haben, z.B. höhere Bandbreite für Grafikdesign oder niedrige Latenz für VoIP.
- **Sicherheitsanforderungen:** Ob bestimmte Daten besonders geschützt werden müssen, z.B. Finanzinformationen in der Buchhaltung.
- **Wachstumsprognose:** Wie schnell das Unternehmen in den nächsten Jahren wachsen wird.
- **Vorhandene Hardware:** Welche Netzwerkgeräte bereits vorhanden sind und wiederverwendet werden können.
- **Budget:** Welche finanziellen Mittel für Netzwerkoptimerungen zur Verfügung stehen.

Damit sollten nun alle formativen Fragen beantwortet haben.


---

## 9. Anhang

- [Excel-Sheet mit Netzwerkaufteilung](/N2/1/P2_1_Netzwerk-Einteilung_Loesung.xlsx)
- [Cisco Packet Tracer Lösungsdatei](/N2/1/Loesung.pkt)
- Screenshots der Konfiguration und Ping-Tests (Siehe oben)

---

> [⇧ **Zurück zu N2** (Advanced)](N2/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---

<br>