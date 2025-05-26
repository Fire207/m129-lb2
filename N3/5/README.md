# Subnetting und Routing mit unterschiedlich grossen Netzwerken über zwei Oktette

## Aufgabenstellung 3.5

**Theorie und Praxis kombiniert**

Zuerst erstellen Sie das Netzwerk-Design. Danach setzen Sie die Umgebung mit CISCO Packet Tracer um (Vorlage weiter unten)


## Ausgangslage
Die Firma Go-IT AG hat einen **Hauptsitz** im Zentrum von Zürich (Management und Verwaltung) und einen **Branch** in einem Aussenquartier (Betrieb).

**Hauptsitz:**  
- 23 PCs
- 20 Laptops  
- 7 Drucker

**Branch:**  
- 65 PCs
- 55 Laptops  
-  7 Drucker

Beide Firmensitze sind über eine Standleitung verbunden. Die **beiden Häuser haben getrennte Netze**. Der Hauptsitz ist über einen **DSL-Router mit dem Internet** verbunden.

Für die Netzwerke steht das **Netz 192.168.100.0/23**
zur Verfügung. Für die Internetleitung erhalten wir vom ISP die statische IP-Adresse **95.2.50.102/30**, der Router des ISP hat die IP-Adresse **95.2.50.101/30**.


**Situations- und Netzwerkplan**

![Netzwerkplan](P3_5_netzwerk_800.jpg)

# Meine Lösung
## 1. Teilauftrag (Theorie)

### 1.1 Netzgrössen
Als erstes muss die Netzwerkgrösse definiert werden. Wie kann ich wissen, wie ich das Netzwerk umsetzen muss, wenn ich noch gar nicht weiss, wie viele Geräte pro Abteilung bzw. welchem Netzwerk tätig ist? Genau deswegen gibt es diesen Abschnitt. 

| Netz | Benötigte Adressen | Gewählte  Netzgrösse |
|------|-----------|----------------|
| Netz T | 0 PCs + 0 LTs + 0 DR + 2 RT + 2 = 4  |    4  |
| Netz I | vom Provider | -
| Netz A | 23 PCs + 20 LTs + 7 DR + 1 RT | 51 |
| Netz B | 65 PCs + 55 LTs + 7 DR + 1 RT | 128 |

### 1.2 Netzadressen
Da nun die Netzwerkgrösse bestummen wurde, ist es auch nun wichtig zu wissen, welche Subnetzmaske zu welchem Netzwerk passt. Genau aus diesem Grund erstellte ich dazu eine Tabelle, welches die Konfigurationen mit Subnetzmaske, Netzadresse, Broadcastadresse zu jenem Netzwerk zeigt: 

| Netz   | Grösse | Netzadresse/Netzmaske (Bit) | Dezimale Schreibweise der Netzmaske | Broadcastadresse |
|--------|-----|-----|-----|-----|
| Netz I |  4  | 92.2.50.100 /30  | 255.255.255.252 | 92.2.50.103 |
| Netz T |  4  | 192.168.101.64 /30 | 255.255.255.252 | 192.168.101.67 |
| Netz A |  51 | 192.168.101.0 /26 | 255.255.255.192 | 192.168.101.63 |
| Netz B | 128 | 192.168.100.0 /24 | 255.255.255.0 | 192.168.100.255 |

---

### 1.3 Grafische Darstellung (Kreis)
In diesem Abschnitt wird die grafische Darstellung mit einem Kreis dargestellt, wie dieses Netzwerk konfiguriert ist. 

![Kriesdiagramm](/N3/5/P3_5_Kreisdiagramm.png)

Netz A, B und T liegen innerhalb des 192.168.100.0/23-Bereichs. Netz I ist ein externes ISP-Netz (95.2.50.101/30).

---

### 1.4 Router-Interfaces
Die Routing-Interfaces sind dafür da, welche IP-Adresse welche Schnittstelle der Router im jeweiligem Netzwerk hat. Hier wird es einheitlich gezeigt: 

| **Router**      | **Interfaceadresse** | **Interface** |
|-----------------|----------------------|---------------|
| Router A Netz I | 92.2.50.102 /30      | s1            |
| Router I Netz A | 92.2.50.101 /30      | s0            |
| Router A Netz A | 192.168.101.1 /26       | e0            |
| Router A Netz T | 192.168.101.65 /30      | s0            |
| Router B Netz T | 192.168.101.66 /30      | s0            |
| Router B Netz B | 192.168.100.1 /24       | e0            |

### 1.5 Routingtabelle Router A

| Destination Network (Zielnetz + Netzmaske) | Next Hop (Nächster Router auf dem Weg zum Ziel) | Metric (hier Hop Count) | Interface (auf diesem Router)   |
|--------------------------------------------|-------------------------------------------------|------------------------|-------------------------------|
| 192.168.101.0/26 | –  | 0  | e0 (direkt verbunden)  |
| 192.168.101.64/30 | –  | 0  | s0 (direkt verbunden) |
| 92.2.50.100/30 | –  | 0   | s1 (direkt verbunden) |
| 192.168.100.0/24 | 192.168.101.66  | 1  | s0 (Transfernetz) |
| 0.0.0.0/0 | 95.2.50.101  | –   | s1 (Internet) |

---

### 1.6 Routingtabelle Router B

| Destination Network (Zielnetz + Netzmaske) | Next Hop (Nächster Router auf dem Weg zum Ziel) | Metric (hier Hop Count) | Interface (auf diesem Router)   |
|--------------------------------------------|-------------------------------------------------|------------------------|-------------------------------|
| 192.168.101.64/30 | – | 0 | s0 (direkt verbunden) |
| 192.168.100.0/24 | – | 0 | e0 (direkt verbunden) |
| 192.168.101.0/26 | 192.168.101.65 | 1 | s0 (Transfernetz) |
| 0.0.0.0/0 | 192.168.101.65 | – | s0 (zu Router A) | 

---

### 1.7 Routingtabelle Router ISP

| Destination Network (Zielnetz + Netzmaske) | Next Hop (Nächster Router) | Metric (Hop Count) | Interface (auf diesem Router)   |
|--------------------------------------------|---------------------------|--------------------|----------------------------------|
| 92.2.50.100/30                             | –                         | 0                  | s0 (direkt verbunden)            |
| 192.168.101.0/26                           | 92.2.50.102               | 1                  | s0 (zu Router A)                 |
| 192.168.101.64/30                          | 92.2.50.102               | 1                  | s0 (zu Router A)                 |
| 192.168.100.0/24                           | 92.2.50.102               | 1                  | s0 (zu Router A)                 |
| 0.0.0.0/0                                  | 92.2.50.102               | –                  | s0 (Default-Route, zu Router A)  |

### 1.8 Endgeräte-Konfiguration
Diese Konfiguration zeigt, welches Gerät im Netzwerk welche IP-Adresse besitzt und ist relevant für die Umsetzung in der Simulation mit dem Programm **"Cisco Packet Tracer"**. 

| Gerät                        | IP-Adresse        | Subnetzmaske       | Gateway           | Subnetz  |
|------------------------------|-------------------|--------------------|-------------------|----------|
| Router A (Netz A)            | 192.168.101.1     | 255.255.255.192    | –                 | Netz A   |
| PC0 (Netz A)                 | 192.168.101.10    | 255.255.255.192    | 192.168.101.1     | Netz A   |
| Laptop0 (Netz A)             | 192.168.101.20    | 255.255.255.192    | 192.168.101.1     | Netz A   |
| Router B (Netz B)            | 192.168.100.1     | 255.255.255.0      | –                 | Netz B   |
| PC1 (Netz B)                 | 192.168.100.10    | 255.255.255.0      | 192.168.100.1     | Netz B   |
| Laptop1 (Netz B)             | 192.168.100.20    | 255.255.255.0      | 192.168.100.1     | Netz B   |
| Router A (Transfer T, s0)    | 192.168.101.65    | 255.255.255.252    | –                 | Netz T   |
| Router B (Transfer T, s0)    | 192.168.101.66    | 255.255.255.252    | –                 | Netz T   |
| Router A (Netz I, s1)        | 95.2.50.101       | 255.255.255.252    | –                 | Netz I   |
| ISP-Router (Netz I, s0)      | 95.2.50.102       | 255.255.255.252    | –                 | Netz I   |

---

### 1.9 Übungs PDF
Bei der Bearbeitung der Aufgabe wurde die Datei **[P3_5_uebung_a.pdf](/N3/5/P3_5_uebung_a.pdf)** zur Kenntnis genommen. Obwohl es sich bei diesem Blatt um ein Lösungsblatt handelte, nutzte ich es dennoch, um die Funktionsweise der Routingtabelle zu ergründen. Nach einer oberflächlichen Analyse des Dokuments wurde der Versuch unternommen, die evidentesten Schritte zu identifizieren, um eine fundierte Interpretation des Themas zu ermöglichen. Dieser Ansatz führte schließlich zum gewünschten Erfolg. Nun kann ich besser mit Routingtabelle umgehen. 

---

## 2. Teilauftrag (Praxis)
Dieser Abschnitt befasst sich mit dem praktischem Teil von Aufgabe N3/5. Genauer gesagt handelt es sich darum, welche Konfigurationen im Netzwerk vorgenommen werden, wie es gemacht wird, damit dieses Netzwerk einwandfrei funktionieren kann. 

### 2.1 Geräte und Gateways kofnigurieren
Als erstes würde ich schon Mal die Geräte mit ihren IP-Adressen konfigurieren. Die Konfiguration der Geräte findet man in der Tabelle in Abschnitt 1.7. 

![Das Konfiguriert ohne Transfernetze T und I](/N3/5/P3_5_01_Transfernetz_Konfiguration_fehlt.png)

Nachdem alle Geräte in der Simulation ihre IP-Adressen erhielten und ihren Gateway konfiguriert haben, konfiguriere ich nun noch die Schnittstellen der Router, damit der Gateway übers Netzwerk übereinstimmt. 

#### 2.1.1 Warum funktioniert das Netzwerk noch nicht:
Das Netzwerk funktioniert noch nicht, weil die IPs zu den Transfernetzen noch nicht konfiguriert wurden. 

### 2.2 Transfernetze konfigurieren
Damit jedes Netzwerk von jedem Gerät erreichbar ist, konfigurieren wir die Transfernetze. Ein Transfernetz (in Bezug auf Routing) ist ein kleines, subnettiertes Netzwerksegment, meist in /30 subnettiert, welches ausschliesslich zzur Verbindung zwischen zwei Routern dient. Das führt dann dazu, dass das Routing zwischen verschiedenen Netzwerken ermöglicht wird. 

Da die Transfernetze meistens auf einem /30-subnettierten Netzwerksegment basieren, habe ich diese entsprechend konfiguriert, sodass die Router miteinander kommunizieren können. 

Ich gab den Routern bei diesen Schnittstellen diese IP-Adressen: 

**Transfernetz zwischen Router A und B**:
- Router A: 192.168.101.65 /30
- Router B: 192.168.101.66 /30

**Transfernetz zwischen Router A und ISP**:
- Router A: 95.2.50.101 /30
- ISP: 95.2.50.102 /30

### 2.3 Routingtabelle konfigurieren
Damit eine Verbindung zwischen verschiedenen Netzwerken möglich ist, müssen die Routingtabellen noch konfiguriert werden. 

Hier ist ein Screenshot von allen 3 Routern: 

![Routingtabelle Konfiguration von den 3 Routern](/N3/5/P3_5_03_Routingtabellen_konfiguriert.png)

#### 2.3.1 Erklärung Konfiguration Router A:
Auf **Router A** habe ich zwei statische Routen eingetragen:

- **Default-Route:**  
  `0.0.0.0/0 via 92.2.50.102`  
    Alle Pakete, die nicht in der Routingtabelle stehen, werden automatisch an den ISP-Router (92.2.50.102) weitergeleitet. So erreichen alle unbekannten oder externen Ziele das Internet bzw. den nächsten Router. 

- **Statische Route zu Netz B:**  
  `192.168.100.0/24 via 192.168.101.66`  
  Alle Pakete, die für das Netz B bestimmt sind, werden direkt an Router B geschickt. So wird der Weg ins interne Netz B nicht über den Router des Internetdienstanbieters (ISP) geleitet, sondern über das Transfernetz zwischen A und B.

**Warum funktioniert das?**  
Router A kennt damit alle Wege:
- Zu Netz A (direkt angeschlossen)
- Zu Netz B (über Router B)
- Zu allen anderen Zielen (über den ISP)

---


#### 2.3.2 Erklärung Konfiguration Router B:
Auf **Router B** gibt es eine Default-Route:

- **Default-Route:**  
  `0.0.0.0/0 via 192.168.101.65`  
   Router B leitet alle Pakete, die nicht für das Netz B bestimmt sind, an Router A weiter. Router A entscheidet, ob das Ziel im Netz A liegt oder ins Internet muss.
  Das ist in kleinen Netzwerken üblich und sorgt für eine einfache und übersichtliche Einrichtung.


#### 2.3.3 Erklärung Konfiguration Router ISP:
Auch auf dem **ISP-Router** ist eine Default-Route eingetragen:

- **Default-Route:**  
  `0.0.0.0/0 via 92.2.50.101`  
  Alle Pakete, die nicht für das direkt angeschlossene Netz bestimmt sind, werden an Router A weitergeleitet. In einer echten Providerumgebung wäre der ISP-Router das Internet-Gateway. In dieser Simulation zeigt die Standard-Route zurück ins interne Netz, damit Rückantworten und interne Kommunikation funktionieren. Das ist nur eine Simulation, also kein Problem. Aber in der Realität könnte es damit Probleme geben. 


Somit wäre der letzte Schritt der Konfiguration durchgeführt worden, bevor es dann zum Ping-Test geht. 

---

### 2.4 Ping-Tests
Zum Abschluss habe ich Ping-Tests zwischen verschiedenen Geräten durchgeführt, um zu überprüfen, ob die Kommunikation zwischen den Netzen funktioniert:

![Ping-Test zu diesem Netzwerk](/N3/5/P3_5_04_Erfolgrecher_Ping.png)

Die erfolgreichen Ping-Antworten zeigen, dass das Routing korrekt eingerichtet wurde und das Netzwerk somit funktioniert. 

---

## 3. Aufgetretene Fehler
Es gab keine Fehler, die aufgetreten sind. Alles lief super! 👍👍

---

## Abgabe:
- Dokumentation mit allen Angaben zum Netzwerk
- Live-Demo bei der LP - Doku und CISCO PT (10’)
- [Cisco Lösungsdatei](/N3/5/Loesung.pkt)


## Ressourcen:
- [Lösungen zu einer ählichen Aufgabe, die im Unterricht durchgeführt wurde](P3_5_uebung_a.pdf)
- [Tutorial "Routing Teil 2 (Statisches Routing)](https://tbzedu-my.sharepoint.com/:v:/g/personal/marcello_calisto_tbz_ch/ESfr6AaiCt9CuAcLbQ5Nx2oBcs1AZQJmm-E5RJ2z10lIXw?e=09mSUB) (Statisches Routing auf CISCO Packet Tracer erklärt) - 8:55


---

> [!NOTE]
> **WICHTIGER HINWEIS:**  
> Dies ist nicht die finale Version der Dokumentation. Ich bin derzeit noch mit den Vorbereitungen beschäftigt. 

---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)


<br>