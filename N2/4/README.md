# Netzwerk mit fünf unterschiedlich grossen Subnetzen über zwei Oktette

## Aufgabenstellung 2.4

### Hands-on mit Cisco Packet Tracer

### Anforderungen:
- Dokumentieren Sie ihr Vorgehen simpel, aber möglichst sinnvoll und nachvollziehbar gemäss den unten aufgeführten Anforderungen.
- Berücksichtigen Sie, dass die Firma zwei Abteilungen (Produktion und Verkauf) mit unterschiedlich vielen Netzwerkgeräten besitzt. 
- Erstellen Sie zuerst eine passende Netzwerkeinteilung. Berücksichtigen Sie dabei auch das Transfernetz.
- Bauen Sie mit Cisco Packet Tracer ein funktionierendes Netzwerk. 
- Halten Sie sich an die Namenskonvention. 

| Produkt:   | GL        | Betrieb | Verkauf | Einkauf |
|:-----------|:---------:|:-------:|:-------:|:-------:|
| PCs        | 3        | 44       | 6       | 29      | 
| Laptops    | 3        | 36       | 10      | 30      |
| Drucker    | 2        | 5        | 4       | 6       |
| **Total**  | 8        | 85       | 20      | 65      |



**Netzwerkplan**

![Netzwerkplan](P2_4_netzwerkplan_800.jpg)


**Vorgaben:**

Folgende Bedingungen sind vorgegeben und **müssen** eingehalten werden:

- Vom ISP erhalten sie den IP-Range: **219.60.30.0 /23**
- Erstellen Sie **unterschiedlich grosse Subnetze** - für jede Abteilung eines, plus noch das **Transfernetz** (insgesamt 5).


# Meine Lösung
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 

## 1. Analyse der Anforderungen und Vorgehen

Für diese Aufgabe muss ich den Bereich **Füge IP ein** in fünf unterschiedliche Subnetze unterteilen:  
- **Betrieb**: 44 PCs + 36 Laptops + 5 Drucker = **85 Geräte**  
- **Einkauf**: 29 PCs + 30 Laptops + 6 Drucker = **65 Geräte**  
- **Verkauf**: 6 PCs + 10 Laptops + 4 Drucker = **20 Geräte**  
- **GL?**: 3 PCs + 3 Laptops + 2 Drucker = **8 Geräte**  
- **Transfernetz**: 2 Router-Interfaces

**Hinweis**: Die erste IP von jeder Abteilung ist der Gateway. Das heisst, es sind immer eine IP mehr. 

Dazu verwende ich **VLSM** (Variable Length Subnet Masking), um den Adressraum effizient zu nutzen. Dafür ermittle ich für jedes Teilnetz die minimale Netzgröße, die alle Geräte + Gateway aufnehmen kann.

---

## 2. Subnetting-Berechnung

### 2.1 Bedarfsanalyse und Netzgrößen

| Abteilung    | Gerätebedarf | +Gateway | Benötigte nutzbare IPs | Kleinste Netzgröße (2^n) | Subnetzmaske      | CIDR |
|--------------|-------------|----------|------------------------|--------------------------|-------------------|------|
| Betrieb      | 85          | +1       | 86                     | 64 (2^6)                 | 255.255.255.128   | /25  |
| Einkauf      | 65          | +1       | 66                     |                          | 255.255.255.128   | /25  |
| Verkauf      | 20          | +1       | 21                     |                          | 255.255.255.224   | /27  |
| GL           | 8           | +1       | 9                      |                          | 255.255.255.240   | /28  |
| Transfernetz | 2           | -        | 2                      |                          | 255.255.255.252   | /30  |

---

### 2.2 Subnetzvergabe (vom größten zum kleinsten, "gleich anschliessend")

| Netzwerk     | Netzwerk-ID (CIDR)   | Subnetzmaske        | Gesamtadressen | Nutzbare IPs | Erste nutzbare IP (Gateway) | Letzte nutzbare IP | Broadcast-Adresse   |
|--------------|----------------------|---------------------|----------------|--------------|----------------------------|--------------------|---------------------|
| Betrieb      | 219.60.30.0/25       | 255.255.255.128     | 128             | 126           | 34.112.98.1                | 34.112.98.62       | 34.112.98.63        |
| Einkauf      | 219.60.30.128/25     | 255.255.255.128     | 128             | 126           | 34.112.98.65               | 34.112.98.78       | 34.112.98.79        |
| Verkauf      | 219.60.31.0/27     | 255.255.255.224     | 32             | 30           | 34.112.98.65               | 34.112.98.78       | 34.112.98.79        |
| GL           | 219.60.31.32/28     | 255.255.255.240     | 16             | 14           | 34.112.98.65               | 34.112.98.78       | 34.112.98.79        |
| Transfernetz | 219.60.31.253/30      | 255.255.255.252     | 4              | 2            | 34.112.98.81 (R1)          | 34.112.98.82 (R2)  | 34.112.98.83        |
| **Unbenutzt**| 219.60.31.48-251     | -                   | 208            | -            | -                          | -                  | -                   |

Ich finde es sinnvoller, wenn das Netzwerk ganz hinten vom Kuchenstück ist. Der Grund dafür hängt damit zusammen, wenn diese Firma mal grösser werden sollte, es noch ausreichend Platz im Netzwerk geben sollte, statt dass die Transfernetze ständig umgeändert werden sollten. Dies wäre effizienter, flexibler und den Arbeitsworkflow erhöhen. Aus genau diesem Grund entscheide ich mich für "Ganz hinten vom Kuchen". 

---

## 3. Begründung des Vorgehens

- **VLSM** ist die effizienteste Methode, wenn unterschiedlich große Subnetze benötigt werden.  
- Ich beginne mit dem größten Netz, um Fragmentierung zu vermeiden und sicherzustellen, dass alle Netze ausreichend Platz finden.  
- Das Transfernetz erhält ein /30-Subnetz, da nur zwei IPs für die Router benötigt werden – das spart Adressen.

---

## 4. Kuchenmodell-Erklärung

Ich würde nun in diesem Abschnitt meiner Dokumentation zeigen, wie nun das aktuelle Netzwerk in kleinere Kuchenstücke aufgeteilt ist, um diese Konzipierung besser verstehen zu können: 

![Bild des Kuchendiagramms](/N2/4/P2_4_Kreisdiagramm.png)

**Erklärung**: Für die Subnetzaufteilung des 219.60.30.0/23-Netzwerks sind jeweils zwei Kuchen abgebildet. Diese könnten Aufschluss darüber geben, wie gross das jeweilige Subnetz im Netzwerk ist. Die Vorgehensweise gestaltet sich wie folgt: Da die ersten beiden Abteilungen für Betrieb und Einkauf mehr als 64 Hosts im Netzwerk haben müssen, wäre es sinnvoll, diese in ein /25-Netzwerk zu unterteilen. So könnten sie die entsprechenden Adressen erhalten, was den ersten Kreis dann schon einmal abdecken würde. Im zweiten Kreis wird es präziser. Nach meinen Informationen kommt im Verkauf ein /27-Subnetz (30 Hosts) und im GL ein /28-Subnetz (14 Hosts) zum Einsatz. Nach sorgfältiger Prüfung und Abwägung aller relevanten Faktoren haben wir uns dazu entschieden, die Festlegung der Transfernetze anhand der beiden zuvor genannten Netzwerke vorzunehmen. Nach reiflicher Überlegung bin ich zu dem Schluss gelangt, dass die zweite Variante "Ganz hinten vom Kuchen" am sinnvollsten wäre. Sollte das Unternehmen wachsen, wäre es von Vorteil, wenn eine flexible Unterteilung der Netze im späteren Verlauf möglich wäre. 

---

## 5.  Endgeräte-Konfiguration und Routing-Tabellen

### 5.1 Endgeräte Konfiguration:

| Gerät        | IP-Adresse | Subnetzmaske       | Gateway      | Subnetz     |
|--------------|------------|--------------------|--------------|-------------|
| Router-Betrieb  | 219.60.30.1 | 255.255.255.128   | -            | Betrieb  |
| PC-B002  | 219.60.30.2 | 255.255.255.128   | 219.60.30.1            | Betrieb  |
| PC-B003  | 219.60.30.3 | 255.255.255.128   | 219.60.30.1            | Betrieb  |
| Router-Einkauf  | 219.60.30.129 | 255.255.255.128   | -            | Einkauf  |
| PC-E130  | 219.60.30.130 | 255.255.255.128   | 219.60.30.129            | Einkauf  |  
| PC-E131  | 219.60.30.131 | 255.255.255.128   | 219.60.30.129            | Einkauf  |
| Router-Verkauf  | 219.60.31.1 | 255.255.255.224   | -            | Verkauf  |
| PC-V002  | 219.60.31.2 | 255.255.255.224   | 219.60.31.1            | Verkauf  |
| PC-V003  | 219.60.31.3 | 255.255.255.224   | 219.60.31.1            | Verkauf  |
| Router-GL  | 219.60.30.1 | 255.255.255.240   | -            | GL  |
| PC-G034  | 219.60.31.34 | 255.255.255.240   | 219.60.31.33            | GL  |  
| PC-G035  | 219.60.31.35 | 255.255.255.240   | 219.60.31.33            | GL  |  
| RT-01 (Transfer) | 219.60.31.253     | 255.255.255.252 | RT-01        |
| RT-ISP (Transfer)   | 219.60.31.254     | 255.255.255.252 | RT-ISP     |

---

### 5.2 Router RT-01  

| Zielnetzwerk      | Subnetzmaske        | Next Hop          | Typ      |
|--------------------|---------------------|-------------------|----------|
| 219.60.30.0        | 255.255.255.128     | –                 | C        |
| 219.60.30.128      | 255.255.255.128     | –                 | C        |
| 219.60.31.0        | 255.255.255.224     | –                 | C        |
| 219.60.31.32       | 255.255.255.240     | –                 | C        |
| 219.60.31.252      | 255.255.255.252     | –                 | C        |
| 0.0.0.0            | 0.0.0.0             | 219.60.31.254     | S*       |

---

### 5.3 ISP-Router  

| Zielnetzwerk      | Subnetzmaske        | Next Hop          | Typ      |
|--------------------|---------------------|-------------------|----------|
| 219.60.31.252      | 255.255.255.252     | –                 | C        |
| 219.60.30.0        | 255.255.255.128     | 219.60.31.253     | S        |
| 219.60.30.128      | 255.255.255.128     | 219.60.31.253     | S        |
| 219.60.31.0        | 255.255.255.224     | 219.60.31.253     | S        |
| 219.60.31.32       | 255.255.255.240     | 219.60.31.253     | S        |

---

**Hinweis**: C steht für "Connected" (direkt verbundenes Netzwerk), während S für "Static" (statische Route) steht. S mit Sternchen (S*) steht für die Standardroute. Als Beispiel, wenn das Netzwerk nicht weiss, wo unbekannte Pakete versendet werden sollen, werden sie normalerweise zu 0.0.0.0 versendet. So kann man in der Routingtabelle ganz übersichtlich sehen, wie der Router das jeweilige Zielnetz erreichen kann.

## 6. Excel-Sheet

Ich löste die Excel-Aufgabe so gut es ging und packe hier die [Excel-Sheet mit Lösungen](/N2/3/P2_3_Netzwerk-Einteilung_Loesung.xlsx) und ein paar Screenshots als Beweise, im Fall wenn die Excel-Datei nicht funktionieren sollte: 
![Excel Screenshot von Subnetz 1 und 2](/N2/4/P2_4_Subnetz%201%20und%202.png)
![Excel Screenshot von Subnetz 3 und 4](/N2/4/P2_4_Subnetz%203%20und%204.png)
![Excel Screenshot der Transfernetze](/N2/4/P2_4_Die%20Transfernetze.png)
Kurzgesagt: Die Transfernetze verbinden mehrere Router über eine Routingtabelle. So werden mehrere Netzwerke verbunden und alle miteinander verbunden.

---

## 7. Umsetzung in Cisco Packet Tracer

**Schritte:**
1. **Alle PCs eingerichtet**: Ich gab jedem PC die passende IP-Adresse, wobei ich beim obigen Bild (wo alle PCs angezeigt werden) bei deren Nummern im letzten Oktett die IP vergab (Siehe "Endgeräte-Konfiguration bei Abschnitt 5"). Obwohl ich zwar nur die IPs, Gateways und Subnetze der Geräte konfigurierte, funktioniert noch nicht alles (Siehe Bild):
![PCs sind zwar eingerichtet, das Netzwerk funktioniert aber immer noch nicht](/N2/4/P2_4%20Kabel%20verbunden,%20Netz%20geht%20nicht.png)

2. **Gateways einrichten**: Die Gateways wurde noch nicht beim Router konfiguriert. Diese konfigurierte ich noch entsprechend alle bei den entsprechenden Interfaces. Es sieht etwas besser aus, aber noch nicht genug. Die Verbindungen zwischen den Abteilungen schienen grün geworden zu sein, was symbolisiert, dass die Verbindung intern zwischen Abteilungen nun funktioniert, aber die Geräte noch nicht ins Internet gehen können (Siehe Bild):
![PCs und der Router haben den richtigen Gateway, funktionieren aber noch nicht richtig](/N2/4/P2_4_Angeschlossen,%20konfiguriert,%20funktioniert%20nicht.png)

3. **Routingtabelle konfigurieren + Ping-Tests**: Damit es zu einer erfolgreichen Verbindung im Netzwerk kommt, müssen die Routingtabellen eingerichtet werden (Siehe Infos der Routingtabelle bei Abschnitt 5). 
![Konfiguration der beiden Routingtabellen](/N2/4/P2_4_Routingtabelle%20ISP%20und%20RT-01.png)

Sobald ich diese entsprechend konfigurierte, funktionieren die Verbindungen nun (Siehe Bild):
![Alle PCs, Router und Routingtabelle wurden nun entsprechend konfiguriert und das Netzwerk funktioniert einwandfrei](/N2/4/P2_4_Angeschlossen,%20konfiguriert,%20funktioniert.png)

### Aufgetretene Fehler: 
1. **Falscher Kabeltyp**: Bei der Verbindung zwischen "RT-01"-Router und "RT-ISP"-Router fiel mir auf, dass die Verbindung nicht richtig funktionierte. Es stellte sich heraus, dass der Kabeltyp falsch war und deswegen ausgetauscht werden musste. Alle Computer und Switches verwenden "Copper Straight-Through"-Kabel. Wenn man aber nun eine Router-zu-Router-Verbindung herstellen möchte, muss man ein "Copper Cross-Over"-Kabel verwenden. Das löste das Problem, warum die Verbindung zwischen den PCs, "RT-01"-Router und "RT-ISP"-Router nicht richtig funktionierte. 
![Das falsche Kabel zwischen RT-01 und RT-ISP erklärte wohl alles](/N2/4/P2_4_Fehler_Nr1.png)

---

## 8. Formative Fragen

### 1. Wieviele freie IP-Adressen gibt es in der Abteilung Betrieb?

Im Subnetz der Abteilung **Betrieb** (219.60.30.0/25) stehen insgesamt 126 nutzbare IP-Adressen zur Verfügung. Da 85 Geräte + 1 Gateway angeschlossen sind und eine IP-Adresse für das Gateway benötigt wird, sind exakt **40 freie IP-Adressen** in diesem Subnetz noch verfügbar.

---

### 2. Ist ein mögliches Wachstum der Firma berücksichtigt?

Ja, das Netzwerkdesign berücksichtigt Wachstum. Besonders die großen Subnetze (Betrieb und Einkauf) bieten mit jeweils über 40 freien IP-Adressen ausreichend Reserve für neue Geräte oder zukünftige Erweiterungen. Auch die anderen Abteilungen haben noch freie Adressen. Sollte das Unternehmen stark wachsen, können im unbenutzten Bereich des /23-Netzes weitere Subnetze hinzugefügt werden.

---

### 3. Ist das Netzwerk-Design sinnvoll?

Ja, das Design ist sinnvoll:
- **VLSM** sorgt für eine effiziente und flexible Nutzung des Adressraums.
- Die größten Abteilungen erhalten die größten Subnetze, sodass Wachstum möglich bleibt.
- Das Transfernetz ist am Ende des Adressbereichs platziert, was Fragmentierung verhindert und der Best Practice in Unternehmensnetzwerken entspricht.
- Die logische Trennung der Abteilungen erhöht Übersichtlichkeit und Sicherheit.

---

### 4. Gibt es Verbesserungsvorschläge bzgl. Netzwerk-Design?

- **DHCP-Server** könnten die Verwaltung der IP-Adressen vereinfachen. Es kommt aber auf die Entscheidung der Firma drauf an, ob sie die IPs statisch vergeben oder einen DHCP-Server brauchen würden. 
- **VLANs** für zusätzliche logische Trennung und Sicherheit. Wäre vielleicht in der Zukunft eine sinnvollere Methode, falls die Firma wachsen würde und Abtrennungen im Netzwerk benötigt werden. 
- **Redundante Router- oder Switch-Verbindungen** für höhere Ausfallsicherheit.
- **Dynamisches Routing** (z.B. OSPF) für größere, dynamische Netzwerke.
- **Monitoring- und Logging-Systeme** für bessere Fehlerdiagnose und Netzwerksicherheit.

---

### 5. Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?

- **Wachstumsprognosen**: Wie viele neue Geräte werden in den nächsten Jahren pro Abteilung erwartet?
- **Sicherheitsanforderungen**: Gibt es spezielle Compliance-Vorgaben oder sensible Daten, die besonders geschützt werden müssen?
- **Budgetrahmen**: Welche finanziellen Mittel stehen für Hardware-Upgrades oder Netzwerkerweiterungen zur Verfügung?
- **Verfügbarkeitsanforderungen**: Wie kritisch ist die Netzwerkverfügbarkeit für das Unternehmen?
- **Geplante Anwendungen**: Werden bandbreitenintensive oder latenzkritische Dienste (z.B. VoIP, Videokonferenzen) genutzt?
- **Standortverteilung**: Sind alle Abteilungen am selben Standort oder gibt es Außenstellen? 

---

## 9. Fazit  

Das Netzwerk wurde erfolgreich mit fünf Subnetzen konfiguriert. Die Dokumentation zeigt eine klare Struktur, effiziente Adressnutzung und praxisnahe Implementierung. 

## 10. Anhang

- [Excel-Sheet mit Netzwerkaufteilung](/N2/4/P2_4_Netzwerk-Einteilung_Loesung.xlsx)
- [Cisco Packet Tracer Lösungsdatei](/N2/4/P2_4_Loesung.pkt)
- Screenshots der Konfiguration und Ping-Tests (siehe oben)

---

> [⇧ **Zurück zu N2** (Basic)](N2/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

<br>