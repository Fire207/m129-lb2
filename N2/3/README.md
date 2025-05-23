# Netzwerk mit drei unterschiedlich grossen Subnetzen im letzten Oktett

## Aufgabenstellung 2.3

### Hands-on mit Cisco Packet Tracer

### Anforderungen:
- Dokumentieren Sie ihr Vorgehen simpel, aber möglichst sinnvoll und nachvollziehbar gemäss den unten aufgeführten Anforderungen.
- Berücksichtigen Sie, dass die Firma zwei Abteilungen (Produktion und Verkauf) mit unterschiedlich vielen Netzwerkgeräten besitzt. 
- Erstellen Sie zuerst eine passende Netzwerkeinteilung. Berücksichtigen Sie dabei auch das Transfernetz.
- Bauen Sie mit Cisco Packet Tracer ein funktionierendes Netzwerk. 
- Halten Sie sich an die Namenskonvention.

| Produkt:   | Produktion|  Verkauf
|:-----------|:---------:|:------------:|
| PCs        | 15        | 5            |
| Laptops    | 10        | 6            |
| Drucker    | 10        | 2            |



**Netzwerkplan**

![Netzwerkplan](P2_3_netzwerkplan_800.jpg)


**Vorgaben:**

Folgende Bedingungen sind vorgegeben und **müssen** eingehalten werden:

- Vom ISP erhalten sie den IP-Range: **34.112.98.0 /24**
- Erstellen Sie **unterschiedlich grosse Subnetze** - für jede Abteilung eines, plus noch das **Transfernetz**.

# Meine Lösung
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Analyse der Anforderungen und Vorgehen

Für diese Aufgabe muss ich den Bereich **34.112.98.0/24** in drei unterschiedlich große Subnetze unterteilen:  
- **Produktion**: 15 PCs + 10 Laptops + 10 Drucker = **35 Geräte**  
- **Verkauf**: 5 PCs + 6 Laptops + 2 Drucker = **13 Geräte**  
- **Transfernetz**: 2 Router-Interfaces

Ich nutze **VLSM** (Variable Length Subnet Masking), um den Adressraum effizient zu nutzen. Dafür ermittle ich für jedes Teilnetz die minimale Netzgröße, die alle Geräte + Gateway aufnehmen kann.

---

## 2. Subnetting-Berechnung

### 2.1 Bedarfsanalyse und Netzgrößen

| Abteilung    | Gerätebedarf | +Gateway | Benötigte nutzbare IPs | Kleinste Netzgröße (2^n) | Subnetzmaske      | CIDR |
|--------------|-------------|----------|------------------------|--------------------------|-------------------|------|
| Produktion   | 35          | +1       | 36                     | 64 (2^6)                 | 255.255.255.192   | /26  |
| Verkauf      | 13          | +1       | 14                     | 16 (2^4)                 | 255.255.255.240   | /28  |
| Transfernetz | 2           | -        | 2                      | 4 (2^2)                  | 255.255.255.252   | /30  |

---

### 2.2 Subnetzvergabe (vom größten zum kleinsten, "gleich anschliessend")

| Netzwerk     | Netzwerk-ID (CIDR)   | Subnetzmaske        | Gesamtadressen | Nutzbare IPs | Erste nutzbare IP (Gateway) | Letzte nutzbare IP | Broadcast-Adresse   |
|--------------|----------------------|---------------------|----------------|--------------|----------------------------|--------------------|---------------------|
| Produktion   | 34.112.98.0/26       | 255.255.255.192     | 64             | 62           | 34.112.98.1                | 34.112.98.62       | 34.112.98.63        |
| Verkauf      | 34.112.98.64/28      | 255.255.255.240     | 16             | 14           | 34.112.98.65               | 34.112.98.78       | 34.112.98.79        |
| Transfernetz | 34.112.98.80/30      | 255.255.255.252     | 4              | 2            | 34.112.98.81 (R1)          | 34.112.98.82 (R2)  | 34.112.98.83        |
| **Unbenutzt**| 34.112.98.84-255     | -                   | 172            | -            | -                          | -                  | -                   |

Ich habe mich für die direkte Integration des Transfernetzes entschieden, da es unmittelbar an das nächste Netzwerk angrenzt und aktuell keine weiteren Netzwerke geplant sind. Eine weit hintere Unterteilung hätte potenziell Konflikte verursachen können, wenn sich die IP-Adressen bereits in Verwendung befänden. Ebenfalls würde es dann nur zu IP-Verschwendung gekommen, was unprofitabel und nicht zielführend für den Arbeitsworkflow ist. Aus diesem Grund entschloss ich mich für "gleich anschliessend". 

---

## 3. Begründung des Vorgehens

- **VLSM** ist die effizienteste Methode, wenn unterschiedlich große Subnetze benötigt werden.  
- Ich beginne mit dem größten Netz, um Fragmentierung zu vermeiden und sicherzustellen, dass alle Netze ausreichend Platz finden.  
- Das Transfernetz erhält ein /30-Subnetz, da nur zwei IPs für die Router benötigt werden – das spart Adressen.

---

## 4. Kuchenmodell-Erklärung

Ich würde nun in diesem Abschnitt meiner Dokumentation zeigen, wie nun das aktuelle Netzwerk in kleinere Kuchenstücke aufgeteilt ist, um diese Konzipierung besser verstehen zu können: 

![Bild des Kuchendiagramms](/N2/3/P2_3_Kreisdiagramm.png)

**Erklärung**: Für die Subnetzaufteilung von 34.112.98.0/24 wurde die erste Transfernetz-Variante ausgewählt. Die Vorgehensweise sieht wie folgt aus: Zunächst wird das größte Subnetz (Produktion) mithilfe von VLSM analysiert, anschließend das kleinere Verkaufsnetz. Das sehr kleine Transfernetz (/30) wird direkt anschließend platziert, um den Adressraum optimal zu nutzen und Fragmentierung zu vermeiden. Die alternative Variante hätte zu einer unnötigen Blockierung von Adressraum geführt. Die Struktur des Kuchendiagramms zeichnet sich durch eine effiziente und nachvollziehbare Anordnung der Netze aus.

---

## 5. Geräte- und IP-Konfiguration

### 5.1 Router Konfiguration:
*   **Router-Produktion:**
    *   Interface Produktion: 34.112.98.1/26
    *   Interface Transfernetz: 34.112.98.65/30
*   **Router-Verkauf:**
    *   Interface Verkauf: 34.112.98.69/27
    *   Interface Transfernetz: 34.112.98.66/30

### 5.2 Endgeräte Konfiguration:

| Gerät        | IP-Adresse | Subnetzmaske       | Gateway      | Subnetz     |
|--------------|------------|--------------------|--------------|-------------|
| Router-Produktion  | 34.112.98.1 | 255.255.255.192   | -            | Produktion  |
| PC-P01  | 34.112.98.2 | 255.255.255.192   | -            | Produktion  |
| PC-P02  | 34.112.98.3 | 255.255.255.192   | -            | Produktion  |  
| Router-Verkauf  | 34.112.98.65 | 255.255.255.240   | -            | Verkauf  |
| PC-V01  | 34.112.98.66 | 255.255.255.240   | -            | Verkauf  |
| PC-V02  | 34.112.98.67 | 255.255.255.240   | -            | Verkauf  |
| Router-Produktion (Transfer)| 34.112.98.81     | 255.255.255.252 | Router-Verkauf        |
| Router-Verkauf (Transfer)   | 34.112.98.82     | 255.255.255.252 | Router-Produktion     |

### 5.3 Routingtabelle RT-01

| Ziel-Netzwerk      | Subnetzmaske        | Gateway (Next Hop) | Typ      |
|--------------------|---------------------|--------------------|----------|
| 34.112.98.0        | 255.255.255.192     | -                  | C        |
| 34.112.98.64       | 255.255.255.240     | -                  | C        |
| 34.112.98.80       | 255.255.255.252     | -                  | C        |
| 0.0.0.0            | 0.0.0.0             | 34.112.98.82       | S*       |

**Erklärung**: Die Zeile zum Ziel-Netzwerk 0.0.0.0 mit Subnetzmaske 0.0.0.0 via 34.112.98.82 ist die sogenannte **Default-Route**. Alles, was nicht zu einem der lokalen Netze gehört, wird an den ISP-Router (34.112.98.82) weitergeleitet. 

---

### 5.4 Routingtabelle ISP-Router

| Ziel-Netzwerk      | Subnetzmaske        | Gateway (Next Hop) | Typ      |
|--------------------|---------------------|--------------------|----------|
| 34.112.98.80       | 255.255.255.252     | -                  | C        |
| 34.112.98.0        | 255.255.255.192     | 34.112.98.81       | S        |
| 34.112.98.64       | 255.255.255.240     | 34.112.98.81       | S        |

**Erklärung:** Die beiden internen Netze werden über die Adresse von RT-01 (34.112.98.81) als statische Routen erreicht. 

Die Zeile 0.0.0.0/0 via 34.112.98.81 ist die Default-Route: Alles, was nicht zu einem der bekannten Netze gehört, wird zurück an RT-01 geschickt.

---

**Weitere Hinweise zum Routing:**  
- Die Routingtabelle zeigt, wie RT-01 und der ISP-Router die verschiedenen Netzwerke erreichen.
- Die Default-Route (0.0.0.0/0) auf RT-01 sorgt dafür, dass alle nicht explizit bekannten Netze an den ISP weitergeleitet werden.
- Die statischen Routen auf dem ISP-Router zeigen zurück auf das Transfernetz-Interface von RT-01.
- C steht für "Connected" (direkt verbundenes Netzwerk). 
- S steht für "Static" (statische Route).
- S mit Sternchen (S*) steht für die Standardroute. 

So kann man in der Routingtabelle ganz übersichtlich sehen, wie der Router das jeweilige Zielnetz erreichen kann.

---

**So sehen die beiden Routingtabellen aus, die ich für dieses Netzwerk nun umsetzen werde.**

---

## 6. Excel-Sheet

TextIch löste die Excel-Aufgabe so gut es ging und packe hier die [Excel-Sheet mit Lösungen](/N2/3/P2_3_Netzwerk-Einteilung_Loesung.xlsx) und ein paar Screenshots als Beweise, im Fall wenn die Excel-Datei nicht funktionieren sollte: 
![Excel Screenshot der ersten beiden Subnetze](/N2/3/P2_3_Die%20ersten%20beiden%20Subnetze.png)
![Excel Screenshot der letzten beiden Subnetze](/N2/3/P2_3_Die%20Transfernetze.png)
Kurzgesagt: Die Transfernetze verbinden mehrere Router über eine Routingtabelle. So werden mehrere Netzwerke verbunden und alle miteinander verbunden.

---

## 7. Umsetzung in Cisco Packet Tracer

**Schritte:**
1. **Alle PCs eingerichtet**: Ich gab jedem PC die passende IP-Adresse, welches im Bild bei "Netzwerkplan" oben ist ihre IP-Adresse gegeben. Diese sind sonst unter "Endgeräte Konfiguration" zu sehen. Mit allen Infos mit deren Subnetzen und Gateways. Jedoch funktioniert noch nicht alles (Siehe Bild): 
![PCs sind zwar eingerichtet, das Netzwerk funktioniert aber immer noch nicht](/N2/3/P2_3_Netz-eingerichtet,%20geht%20noch%20nicht.png)

2. **Alle Gateways angegeben**: Damit die PCs überhaupt miteinander kommunizieren können, unabhängig in welchem Subnetz sie sind, konfigurierite ich die IPs der Router in den Interfaces und aktivierte alle Schnittstellen. 

3. **Routing konfiguriert**: Nun kam der schwierige Teil, das Routing zu definieren. Ich öffnete die GUI-Einstellungen zum Punkt "Routing" und konfigurierte die Routingtabellen Statisch (Static) ein. Diese habe ich beim "RT-01"-Router, sowie beim ISP-Router durchgeführt (Siehe Bild): 

![Routing für Router RT-01 konfiguriert](/N2/3/P2_3_RT-01_Routing-Konf.png)

**Erklärung**: In dieser Abbildung sieht man die Konfiguration für das Routing für den Router RT-01. Man sieht unterhalb von "Network Address" die Konfiguration, welches auf **"0.0.0.0/0 via 34.112.98.82"** konfiguriert wurde. Diese sogenannte **"Default-Route"** sorgt dafür, dass alle Datenpakete, für die es keine spezifische Route in der Routingtabelle gibt, automatisch an die angegebene Next-Hop-Adresse (hier 34.112.98.82, also den ISP-Router) weitergeleitet werden.
So erreichen alle Anfragen an unbekannte oder externe Netzwerke das Internet bzw. den nächsten Router. In diesem Fall würde es nur zum nächsten Router anpingen. Realistisch wäre diese Art einer Sturktur für eine Internetleitung natürlich nicht. Aber da das nur eine Simulation ist, passt es doch für jetzt. 

![Routing für ISP-Router konfiguriert](/N2/3/P2_3_ISP_Routing-Konf.png)

**Erklärung**: Hier konfigurierte ich das Routing für den ISP-Router, damit die Geräte, unabhängig vom Subnetz, ins Internet gehen können. Da habe ich genauso wie beim RT-01-Router es so konfiguriert, dass die sogenannten **"Default-Route"** alle Datenpakete, automatisch an die angegebene Next-Hop-Adresse weitergeleitet werden. 
So erreichen alle Anfragen an unbekannte oder externe Netzwerke das Internet bzw. den nächsten Router. In diesem Fall wäre es nur zum nächste Router (Also den RT-01) anpingen. 

1. **Ping-Test**: Ich führte Ping-Tests durch, ob die Verbindungen nun funktionieren und zu meiner Überraschung, diese Methode, so wie ich es jetzt konfigurierte, funktioniert (Siehe Bild):

![Ping-Test funktioniert einwandfrei!](/N2/3/P2_3_Netz-eingerichtet,%20funktioniert.png)

---

## 8. Formative Fragen

### 1. Wieviele freie IP-Adressen gibt es in der Abteilung Verkauf?  
→ In der Abteilung **Verkauf** gibt es **keine freien nutzbaren IP-Adressen** mehr. Das Subnetz umfasst 14 nutzbare IPs (von 34.112.98.65 bis 34.112.98.78), von denen **eine für den Gateway** und **13 für Geräte** vergeben wurden. Das Subnetz ist somit voll ausgelastet. 

### 2. Ist ein mögliches Wachstum der Firma berücksichtigt?
→ Ja, das Netzwerkdesign berücksichtigt begrenzendes Wachstum: 
   - **Produktion**: 27 freie IPs
   - **Verkauf**: 0 freie IPs
   - **Gesamtnetz**: 172 unbenutzte IPs ab 34.112.98.84.
  
  Für grössere Erweiterungen müssen jedoch neue Subnetze im freien Adressbereich angelegt werden. 

### 3. Ist das Netzwerk-Design sinnvoll?  
→ Ja, VLSM (Variable Length Subnet Masking) ist effizient, die Trennung erhöht Sicherheit und Übersichtlichkeit. **/30-Subnetz für Transfernetz** spart Adressen und ist praxistauglich. 

### 4. Gibt es Verbesserungsvorschläge bezg. Netzwerk-Design?  
- Für größere Netzwerke: dynamisches Routing (OSPF = Open Shortest Path First), DHCP-Server, wären gegebenenfalls Optionen größere Subnetze für Wachstum.
- VLANs könnten die logische Trennung erweitern. 

### 5. Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?  
- **Wachstumsprognosen**: Wie viele neue Geräte pro Abteilung sind in den nächsten 3-5 Jahren geplant?
- **Sicherheitsrichtlinien**: Gibt es spezielle Daten oder Compliance-Vorgaben, die isoliert werden müssen?
- **Budgetrahmen**: Welche finanziellen Mittel stehen für Hardware-Upgrades zur Verfügung?
- **Redundanzanforderungen**: Wie kritisch ist die Verfügbarkeit? (Ebenfalls wichtig)
- **Anwendungsprofile**: Werden bandbreitenintensive Dienste (Wie z.B. Video-Streaming oder VoIP) genutzt?

---

## 9. Fazit

Das Netzwerk wurde erfolgreich konfiguriert und getestet, um die Anforderungen zu erfüllen.  Die Dokumentation beschreibt den Planungsprozess, die Konfiguration und die Testergebnisse.  Verbesserungsvorschläge für zukünftige Erweiterungen wurden ebenfalls aufgeführt.

## 10. Anhang

- [Excel-Sheet mit Netzwerkaufteilung](/N2/3/P2_3_Netzwerk-Einteilung_Loesung.xlsx)
- [Cisco Packet Tracer Lösungsdatei](/N2/3/P2_3_Loesung.pkt)
- Screenshots der Konfiguration und Ping-Tests (siehe oben)
---

> [⇧ **Zurück zu N2** (Basic)](N2/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

<br>