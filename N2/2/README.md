# Netzwerk mit acht gleich grossen Subnetzen über zwei Oktette

## Aufgabenstellung 2.2

### Hands-on mit Cisco Packet Tracer

### Anforderungen:
- Dokumentieren Sie ihr Vorgehen simpel, aber möglichst sinnvoll und nachvollziehbar gemäss den unten aufgeführten Anforderungen. 
- Bauen Sie mit Cisco Packet Tracer ein funktionierendes Netzwerk. Halten Sie sich dabei an folgende Vorgaben und den Netzwerkplan und halten Sie die Namenskonvention ein.
    - 16 Computer
    - 8 Switches
    - 1 Router

**Netzwerkplan**

![Netzwerkplan](P2_2_netzwerkplan_800.jpg)


**Vorgaben:**

Folgende Bedingungen sind vorgegeben und **müssen** eingehalten werden:

- Vom ISP erhalten sie den IP-Range: **37.105.96.0 /22**
- Erstellen Sie **acht gleichgrosse Subnetze** - für jede Abteilung eines.


# Meine Lösung
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Subnetting-Berechnung

- **Adressbereich:** 37.105.96.0/22 (1024 IP-Adressen)
- **Benötigt:** 8 Subnetze
- **Berechnung:**  
  $2^n \geq 8 \Rightarrow n = 3$ zusätzliche Bits für die Subnetzmaske  
- **Neue Subnetzmaske:**  
  Ursprünglich: /22 (255.255.252.0)  
  Neu: /25 (255.255.255.128)
- **Adressumfang pro Subnetz:**  
  $2^{32-25} = 128$ IP-Adressen, davon 126 nutzbare Hostadressen.

---

## 2. Subnetzaufteilung und Gerätezuordnung

| Subnetz | Network-ID        | Subnetzmaske           | Erste Host-IP      | Letzte Host-IP      | Broadcast           |
|---------|-------------------|------------------------|--------------------|---------------------|---------------------|
| 1       | 37.105.96.0       | 255.255.255.128 (/25)  | 37.105.96.1        | 37.105.96.126       | 37.105.96.127       |
| 2       | 37.105.96.128     | 255.255.255.128 (/25)  | 37.105.96.129      | 37.105.96.254       | 37.105.96.255       |
| 3       | 37.105.97.0       | 255.255.255.128 (/25)  | 37.105.97.1        | 37.105.97.126       | 37.105.97.127       |
| 4       | 37.105.97.128     | 255.255.255.128 (/25)  | 37.105.97.129      | 37.105.97.254       | 37.105.97.255       |
| 5       | 37.105.98.0       | 255.255.255.128 (/25)  | 37.105.98.1        | 37.105.98.126       | 37.105.98.127       |
| 6       | 37.105.98.128     | 255.255.255.128 (/25)  | 37.105.98.129      | 37.105.98.254       | 37.105.98.255       |
| 7       | 37.105.99.0       | 255.255.255.128 (/25)  | 37.105.99.1        | 37.105.99.126       | 37.105.99.127       |
| 8       | 37.105.99.128     | 255.255.255.128 (/25)  | 37.105.99.129      | 37.105.99.254       | 37.105.99.255       |

---

## 3. Excel-Sheet

Ich löste die Excel-Aufgabe so gut es ging und packe hier die [Excel-Sheet mit Lösungen](/N2/2/P2_2_Netzwerk-Einteilung_Loesung.xlsx) und ein paar Screenshots als Beweise, im Fall wenn die Excel-Datei nicht funktionieren sollte: 
![Excel Screenshot der ersten beiden Subnetze](/N2/2/P2_2_Die%20ersten%20beiden%20Subnetze.png)
![Excel Screenshot der letzten beiden Subnetze](/N2/2/P2_2_Die%20letzten%20beiden%20Subnetze.png)

---

## 4. Geräte- und IP-Konfiguration
Nun kann ich das Netwzerk konfigurieren. Ich habe bis jetzt nur das Netzwerk angeschlossen, aber noch keine Konfiguration gemacht. Das würde nämlich so aussehen:
![CISCO Paket Tracer Konfiguration noch nicht konfiguriert](/N2/2/P2_2_Netzwerk%20verbunden,%20ohne%20Konf.png)

Nun vergebe ich dem Netzwerk eine Konfiguration. 

| Subnetz      | Gerät         | IP-Adresse        | Gateway           | Subnetzmaske         |
|--------------|---------------|-------------------|-------------------|----------------------|
| Verkauf           | Router       | 37.105.96.1   | -                 | 255.255.255.128      |
| Verkauf           | PC-6002      | 37.105.96.2   | 37.105.96.1       | 255.255.255.128      |
| Verkauf           | PC-6003      | 37.105.96.3   | 37.105.96.1       | 255.255.255.128      |
| Einkauf           | Router       | 37.105.96.129 | -                 | 255.255.255.128      |
| Einkauf           | PC-6130      | 37.105.96.130 | 37.105.96.129     | 255.255.255.128      |
| Einkauf           | PC-6131      | 37.105.96.131 | 37.105.96.129     | 255.255.255.128      |
| Logistik          | Router       | 37.105.97.1   | -                 | 255.255.255.128      |
| Logistik          | PC-7001      | 37.105.97.12  | 37.105.97.1       | 255.255.255.128      |
| Logistik          | PC-7002      | 37.105.97.3   | 37.105.97.1       | 255.255.255.128      |
| Marketing         | Router       | 37.105.97.129 | -                 | 255.255.255.128      |
| Marketing         | PC-7130      | 37.105.97.130 | 37.105.97.129     | 255.255.255.128      |
| Marketing         | PC-7131      | 37.105.97.131 | 37.105.97.129     | 255.255.255.128      |
| Administration    | Router       | 37.105.98.1   | -                 | 255.255.255.128      |
| Administration    | PC-8002      | 37.105.98.2   | 37.105.98.1       | 255.255.255.128      |
| Administration    | PC-8003      | 37.105.98.3   | 37.105.98.1       | 255.255.255.128      |
| Transport         | Router       | 37.105.98.129 | -                 | 255.255.255.128      |
| Transport         | PC-8130      | 37.105.98.130 | 37.105.98.129     | 255.255.255.128      |
| Transport         | PC-8131      | 37.105.98.131 | 37.105.98.129     | 255.255.255.128      |
| Support           | Router       | 37.105.99.1   | -                 | 255.255.255.128      |
| Support           | PC-9002      | 37.105.99.2   | 37.105.99.1       | 255.255.255.128      |
| Support           | PC-9003      | 37.105.99.3   | 37.105.99.1       | 255.255.255.128      |
| Management        | Router       | 37.105.99.129 | -                 | 255.255.255.128      |
| Management        | PC-9130      | 37.105.99.130 | 37.105.99.129     | 255.255.255.128      |
| Management        | PC-9131      | 37.105.99.131 | 37.105.96.129     | 255.255.255.128      |


So soll die Konfiguration aussehen, wenn alles konfiguriert ist und funktioniert: 
![Das Netzwerk zeigt keine Fehler auf](/N2/1/P2_1_Fertiges%20Netzwerk.png)

**Hinweis:**  
Die Gerätenamen enthalten einen Bezug zur IP-Adresse (z.B. PC-8130 → 130 im letzten Oktett).

---

## 5. Umsetzung und Test

1. Ich habe alle Geräte im Cisco Packet Tracer wie im Netzwerkplan verbunden.
2. Ich habe allen PCs und dem Router die oben zugeordneten IP-Adressen und Subnetzmasken zugewiesen.
3. Ich habe alle Netzwerkkarten aktiviert.
4. Ich habe mit Ping-Tests geprüft, ob die Kommunikation innerhalb und zwischen den Abteilungen funktioniert.
5. Ich habe Screenshots der Konfiguration und der erfolgreichen Ping-Tests gemacht (z.B. für Subnetz 7 und 8).

---

## 6. Beweis der Funktionalität

- Alle Kabel sind zu den richtigen Schnittstellen verbunden.
- An jedem Interface wurde die IP und die richtige Subnetzmaske eingetragen und alle Netzwerkkarten wurden aktiviert.
- Das Netzwerk funktioniert in allen Abteilungen.
- Ping-Tests zwischen den PCs in allen Subnetzen waren erfolgreich.

![Screenshot als Beweis](/N2/2/P2_2_Netzwerk-funktioniert.png)
Der Ping-Test funktioniert in allen Abteilungen. Innerhalb und zwischen Subnetzen funktionieren ebenfalls. 

---

## 7. Formative Fragen
### 1. Wieviele freie IP-Adressen gibt es in der Abteilung Marketing?

In der Abteilung Marketing habe ich das Subnetz `37.105.97.128/25` konfiguriert. Dieses Subnetz bietet insgesamt 128 IP-Adressen, wovon 126 nutzbare Host-Adressen zur Verfügung stehen (Network-ID und Broadcast-Adresse fallen weg). Aktuell habe ich drei IP-Adressen vergeben: eine für das Router-Interface (`37.105.97.129`) und zwei für die PCs (`37.105.97.130` und `37.105.97.131`). Somit bleiben **123 freie IP-Adressen** in der Abteilung Marketing.

---

### 2. Eine neue Mitarbeiterin wird in der Abteilung Marketing eingestellt. Welche Netzwerkkonfiguration erhält sie?

Die neue Mitarbeiterin in der Marketing-Abteilung würde folgende Netzwerkkonfiguration erhalten:

- **IP-Adresse:** `37.105.97.132` (fortlaufende Nummerierung nach den bestehenden PCs)
- **Subnetzmaske:** `255.255.255.128` (/25)
- **Gateway:** `37.105.97.129` (Router-Interface für Marketing)
- **Rechnername:** `PC-7132` (gemäß der Namenskonvention, die sich auf das letzte Oktett der IP-Adresse bezieht)

---

### 3. Ist das Netzwerk-Design sinnvoll?

Ja, ich finde das Netzwerk-Design sinnvoll. Die Aufteilung des IP-Bereichs `37.105.96.0/22` in acht gleich große Subnetze mit je 126 nutzbaren Host-Adressen ermöglicht eine klare Trennung zwischen den Abteilungen und bietet gleichzeitig ausreichend Adressen für jede Abteilung. Die zentrale Router-Topologie ist für ein mittelgrosses Unternehmen angemessen und die gewählte Subnetzmaske (/25) bietet einen guten Kompromiss zwischen Netzwerkgröße und Management-Overhead. Die konsistente Namenskonvention erleichtert zudem die Administration des Netzwerks, falls Änderungen durchgeführt werden müssen.

---

### 4. Gibt es Verbesserungsvorschläge bzgl. Netzwerk-Design?

Für eine Optimierung meines Netzwerk-Designs würde ich folgende Verbesserungen vorschlagen:

- **Implementierung von VLANs:** Statt rein physischer Trennung könnte ich VLANs einrichten, um Broadcast-Verkehr zu reduzieren und die Netzwerksicherheit zu erhöhen.
- **DHCP-Server:** Für jedes Subnetz könnte ein DHCP-Server die manuelle IP-Vergabe ersetzen und so die Administration vereinfachen.
- **Redundante Pfade:** Für kritische Verbindungen könnte ich redundante Netzwerkpfade einrichten, um die Ausfallsicherheit zu erhöhen.
- **Hierarchisches Design:** Bei zukünftigem Wachstum könnte ein Drei-Schicht-Modell (Core, Distribution, Access) die Skalierbarkeit verbessern.
- **Sicherheitsmaßnahmen:** Firewalls oder Access Control Lists zwischen den Abteilungen könnten die Sicherheit und Datentrennung verbessern.

---

### 5. Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?

Für einen fundierteren Optimierungsvorschlag bräuchte ich folgende zusätzliche Informationen:

- **Genaue Mitarbeiterzahl pro Abteilung:** Detailliertere Informationen zur aktuellen und prognostizierten Mitarbeiterzahl pro Abteilung.
- **Anwendungsanforderungen:** Welche spezifischen Anwendungen werden in jeder Abteilung genutzt und welche Bandbreitenanforderungen haben sie?
- **Sicherheitsanforderungen:** Welche Abteilungen arbeiten mit besonders sensiblen Daten und benötigen erhöhte Sicherheitsmaßnahmen?
- **Standorte und Gebäude:** Sind alle Abteilungen im selben Gebäude oder verteilen sie sich auf mehrere Standorte?
- **Vorhandene Hardware:** Welche genaueren Netzwerkgeräte sind bereits vorhanden und könnten weiterverwendet werden?
- **Budget:** Welche finanziellen Mittel stehen für mögliche Netzwerk-Optimierungen zur Verfügung?
- **Verfügbarkeitsanforderungen:** Wie kritisch ist die ständige Netzwerkverfügbarkeit für das Unternehmen?

Mit diesen Informationen würde ich bessere Optimierungsvorschläge für dieses Netzwerk vorschlagen. 

---

## 8. Anhang

- [Excel-Sheet mit Netzwerkaufteilung](/N2/2/P2_2_Netzwerk-Einteilung_Loesung.xlsx)
- [Cisco Packet Tracer Lösungsdatei](/N2/2/Loesung.pkt)
- Screenshots der Konfiguration und Ping-Tests (siehe oben)

---

> [⇧ **Zurück zu N2** (Advanced)](N2/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---



<br>