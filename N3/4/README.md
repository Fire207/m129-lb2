# Subnetting und Routing mit unterschiedlich grossen Netzwerken im letzten Oktett

## Aufgabenstellung 3.4

**Theorie und Praxis kombiniert**

Zuerst wird das Netzwerk-Design erstellt, danach wird die Umgebung mit CISCO Packet Tracer umgesetzt.

---

## Ausgangslage

Die **IT-Grow Holding** hat ihren Hauptsitz in Glattbrugg (Management und Verwaltung) und verwaltet zwei Tochterunternehmen:
- **Global** (im gleichen Gebäude wie das Management)
- **Local** (auf der anderen Straßenseite)

| Produkt:   | Site **Global** | Site **Local** | 
|:-----------|:---------------:|:--------------:|
| PCs        | 30              | 8              | 
| Laptops    | 60              | 7              |
| Drucker    | 7               | 2              |
| **Total**  | **97**          | **17**         |

Die beiden Teilfirmen sind über eine Standleitung miteinander verbunden. Die beiden Häuser haben getrennte Netze. Der Hauptsitz ist über einen DSL-Router mit dem Internet verbunden.

---

## Vorgaben 

- Vom ISP erhalten sie den IP-Range: **178.19.22.0 /24**
- Es müssen unterschiedlich grosse Subnetze erstellt werden – für jede Abteilung eines, plus die Transfernetze.

---

## Situations- und Netzwerkplan

![Netzwerkplan](P3_4_netzwerk_800.jpg)

---

# Meine Lösung
## 1. Teilauftrag (Theorie-Teil)

### 1.1 Netzgrössen
Dieser Abschnitt befasst sich mit der Netzwerkgrösse. Hier wird gezeigt, wie viele Geräte pro Netzwerke sind, um dann die Subnetze entsprechend anzuordnen.

| Netz   | Benötigte Adressen | Gewählte Netzgrösse | CIDR | Bemerkung                  |
|--------|--------------------|---------------------|------|----------------------------|
| Netz A | 97 + 1 (Router)    | 128                 | /25  | Global (Hauptsitz)         |
| Netz B | 17 + 1 (Router)    | 32                  | /27  | Local (Tochter)            |
| Netz T | 2 (Router-Router)  | 4                   | /30  | Transfernetz               |
| Netz I | 2 (Router-Internet)| 4                   | /30  | Internetanbindung          |

### 1.2 Netzadressen
Da die Grösse der Subnetze nun klar ist, werden hier die entsprechenden Subnetzmasken und die jeweiligen Broadcasts der Netzwerke angezeigt.

| Netz   | Grösse | Netzadresse/Netzmaske (Bit) | Dezimale Netzmaske | Broadcastadresse    |
|--------|--------|-----------------------------|--------------------|---------------------|
| Netz A | 128    | 178.19.22.0 /25             | 255.255.255.128    | 178.19.22.127       |
| Netz B | 32     | 178.19.22.128 /27           | 255.255.255.224    | 178.19.22.159       |
| Netz T | 4      | 178.19.22.248 /30           | 255.255.255.252    | 178.19.22.251       |
| Netz I | 4      | 178.19.22.252 /30           | 255.255.255.252    | 178.19.22.255       |

**Warum diese Aufteilung optimal ist:**
1. **Maximale Erweiterbarkeit**: Die Adressen 178.19.22.160-247 (88 Adressen) bleiben für zukünftige Subnetze frei. Somit ist die Konfiguration flexibler und schneller umsetzbar in Zukunft. 
2. **Keine Verschwendung**: Alle kleinen Transfernetze sind am Ende gruppiert. 
3. **Logische Struktur**: Grosse Netze vorne und die kleine Transfernetze hinten. 
4. **Einfache Verwaltung**: Klare Trennung zwischen Benutzernetzen und Infrastruktur. 
---

### 1.3 Grafische Darstellung (Kreis)
Ich habe mich für die Variante "Ganz hinten vom Kuchen" entschieden, da ich es für sinnvoll erachte, dass im Falle eines Wachstums des Unternehmens die Subnetze entsprechend angepasst werden. 

So sieht das Kreisdiagramm aus, welches für dieses Netzwerk verwendet wird:
![Kreisdiagramm zur Aufgabe](/N3/4/P3_4_Kreisdiagramm.png)

---

### 1.4 Router-Interfaces

| **Router**      | **Interfaceadresse** | **Interface** |
|-----------------|----------------------|---------------|
| Router A Netz I | 178.19.22.249 /30    | s1            |
| Router A Netz A | 178.19.22.1 /25      | e0            |
| Router A Netz T | 178.19.22.253 /30    | s0            |
| Router B Netz B | 178.19.22.129 /27    | e0            |
| Router B Netz T | 178.19.22.254 /30    | s0            |

---

### 1.5 Routingtabellen

#### Router A

| Zielnetz (CIDR)            | Next Hop           | Metric | Interface |
|----------------------------|--------------------|--------|-----------|
| 178.19.22.0 /25 (Netz A)   | --                 | 0      | e0        |
| 178.19.22.128 /27 (Netz B) | 178.19.22.254      | 1      | s0        |
| 178.19.22.252 /30 (Netz T) | --                 | 0      | s0        |
| 178.19.22.248 /30 (Netz I) | --                 | 0      | s1        |
| 0.0.0.0 /0 (Default)       | 178.19.22.249      | --     | s1        |

#### Router B

| Zielnetz (CIDR)            | Next Hop           | Metric | Interface |
|----------------------------|--------------------|--------|-----------|
| 178.19.22.128 /27 (Netz B) | --                 | 0      | e0        |
| 178.19.22.0 /25 (Netz A)   | 178.19.22.253      | 1      | s0        |
| 178.19.22.252 /30 (Netz T) | --                 | 0      | s0        |
| 0.0.0.0 /0 (Default)       | 178.19.22.253      | --     | s0        |

---

### 1.6 Endgeräte-Konfiguration

| Gerät        | IP-Adresse | Subnetzmaske       | Gateway      | Subnetz     |
|--------------|------------|--------------------|--------------|-------------|
| Router (Netz A)  | 178.19.22.1 | 255.255.255.128   | -            | Netz A  |
| PC0  | 178.19.22.10 | 255.255.255.128   | 178.19.22.1            | Netz A  |
| Laptop0  | 178.19.22.20 | 255.255.255.128   | 178.19.22.1            | Netz A  |
| Router (Netz B)  | 178.19.22.129 | 255.255.255.224   | -            | Netz B  |
| PC1  | 178.19.22.130 | 255.255.255.224   | 178.19.22.129            | Netz B  |  
| Laptop1  | 178.19.22.140 | 255.255.255.224   | 178.19.22.129            | Netz B  |  
| Router A zu B (Transfer) | 178.19.22.249     | 255.255.255.252 | -        | Netz T  |
| Router B zu A (Transfer)   | 178.19.22.250     | 255.255.255.252 | -     | Netz T  |
| Router A zu ISP (Transfer)   | 178.19.22.253     | 255.255.255.252 | -     | Netz I  |
| Router ISP (Transfer)   | 178.19.22.254     | 255.255.255.252 | -     | Netz I  |

---

### 1.7 Excel-Sheet

Ich löste die Excel-Aufgabe so gut es ging und packe hier die [Excel-Sheet mit Lösungen](/N3/4/P3_4_Netzwerk-Einteilung_Loesung.xlsx) und ein paar Screenshots als Beweise, im Fall wenn die Excel-Datei nicht funktionieren sollte: 
![Excel Screenshot von den ersten beiden Subnetzen](/N3/4/P3_4_Die%20ersten%20beiden%20Subnetze.png)
![Excel Screenshot von den beiden Transfernetzen gleich anschliessend](/N3/4/P3_4_Die%20beiden%20Transfernetze%20gleich.png)
![Excel Screenshot von den beiden Transfernetzen ganz zuhinterst beim Netzwerk](/N3/4/P3_4_Die%20beiden%20Transfernetze%20ganz%20hinten.png)
Kurzgesagt: Die Transfernetze verbinden mehrere Router über eine Routingtabelle. So werden mehrere Netzwerke verbunden und alle miteinander verbunden. 

---

### 1.8 Vorlage-Datei
Bei der Bearbeitung der Aufgabe wurde die Datei **[VORLAGE_m129_subneting_uebung_B_v1.0_loes.pdf](/N3/4/VORLAGE_m129_subneting_uebung_B_v1.0_loes.pdf)** zur Kenntnis genommen. Obwohl es sich bei diesem Blatt um ein Lösungsblatt handelte, nutzte ich es dennoch, um die Funktionsweise der Routingtabelle zu ergründen. Nach einer oberflächlichen Analyse des Dokuments wurde der Versuch unternommen, die evidentesten Schritte zu identifizieren, um eine fundierte Interpretation des Themas zu ermöglichen. Dieser Ansatz führte schließlich zum gewünschten Erfolg. 

## 2. Teilauftrag (Praxis-Teil mit Cisco Packet Tracer)

### 2.1 Geräte und Gateways und konfigurieren
Zuerst habe ich im Cisco Packet Tracer gemäss dem Netzwerkplan platziert und verbunden. 

Anschliessend habe ich für jedes Gerät die passende IP-Adresse, Subnetzmaske und das Gateway eingetragen. 

Die genaue Zuordnung ist in Abschnitt 1.6 als Tabelle dokumentiert.

**Hinweis**:
Da die Konfigurationen im Cisco Packet Tracer direkt im Konfigurationsfenster der jeweiligen Geräte vorgenommen wurden, habe ich an dieser Stelle keine Einzel-Screenshots der Einstellungen gemacht. Stattdessen dokumentiere ich die wichtigsten Werte in der Tabelle und beschreibe mein Vorgehen.

Nach der Grundkonfiguration sah das Netzwerk im Packet Tracer wie folgt aus: 

![Netzwerk ohne Konfiguration der Transfernetze I und T](/N3/4/P3_4_01_Transfernetz_Konfiguration_fehlt.png)

#### 2.1.1 Warum funktioniert das Netzwerk noch nicht:
Das Netzwerk funktioniert noch nicht, weil die IPs zu den Transfernetzen noch nicht konfiguriert wurden. 

#### 2.1.2 Was ist ein Transfernetz?: 
Ein Transfernetz ist ein kleines subnettiertes Netzwerksegment, meist als /30 subnettiert, das ausschliesslich zur Verbindung und Kommunikation zwischen zwei Routern dient, um Routing zwischen verschiedenen Netzwerken zu ermöglichen. 

### 2.2 Transfernetze IP-Adressen vergeben
Da die Transfernetze meistens auf einem /30-subnettierten Netzwerksegment basieren, habe ich diese entsprechend konfiguriert, sodass die Router miteinander kommunizieren können. 

Ich gab den Routern bei diesen Schnittstellen diese IP-Adressen: 

**Transfernetz zwischen Router A und B**:
- Router A: 178.19.22.249 /30
- Router B: 178.19.22.250 /30

**Transfernetz zwischen Router A und ISP**:
- Router A: 178.19.22.253 /30
- ISP: 178.19.22.254 /30

### 2.3 Routingtabellen konfigurieren
Nachdem alle IP-Adressen vergeben wurden, habe ich auf jedem Router die statischen Routen eingetragen. 

Ich habe mich dabei an meinem Plan gehalten, sodass jeder Router weiss, wie er Pakete zu den anderen Netzen weiterleiten muss. 

Hier ist ein Screenshot von der Konfiguration: 

![Routingtabelle Konfiguration von allen 3 Routern](/N3/4/P3_4_03_Routingtabellen_konfiguriert.png)

#### 2.3.1 Erklärung Konfiguration Router A:
Auf **Router A** habe ich zwei statische Routen eingetragen:

- **Default-Route:**  
  `0.0.0.0/0 via 178.19.22.254`  
  Diese Route sorgt dafür, dass alle Pakete, deren Zielnetz nicht explizit in der Routingtabelle steht, automatisch an den ISP-Router (178.19.22.254) weitergeleitet werden. Das ist der sogenannte „Gateway of last resort“. So erreichen alle unbekannten oder externen Ziele das Internet bzw. den nächsten Router.

- **Statische Route zu Netz B:**  
  `178.19.22.128/27 via 178.19.22.250`  
  Diese Route stellt sicher, dass alle Pakete, die für das Netz B bestimmt sind, direkt an Router B (178.19.22.250) geschickt werden. So wird der Weg ins interne Netz B nicht unnötig über den ISP-Router geleitet, sondern effizient über das Transfernetz zwischen A und B.

**Warum funktioniert das?**  
Router A kennt damit alle Wege:
- Zu Netz A (direkt angeschlossen)
- Zu Netz B (über Router B)
- Zu allen anderen Zielen (über den ISP)

---


#### 2.3.2 Erklärung Konfiguration Router B:
Auf **Router B** gibt es eine Default-Route:

- **Default-Route:**  
  `0.0.0.0/0 via 178.19.22.249`  
  Damit leitet Router B alle Pakete, die nicht für das lokale Netz B bestimmt sind, an Router A weiter. Router A entscheidet dann, ob das Ziel im Netz A liegt (direkt zustellbar) oder ins Internet muss (weiter zum ISP).  
  Das ist in kleinen Netzwerken üblich und sorgt für eine einfache und übersichtliche Konfiguration.


#### 2.3.3 Erklärung Konfiguration Router ISP:
Auch auf dem **ISP-Router** ist eine Default-Route eingetragen:

- **Default-Route:**  
  `0.0.0.0/0 via 178.19.22.253`  
  Das bedeutet, dass alle Pakete, die nicht für das direkt angeschlossene Netz bestimmt sind, an Router A weitergeleitet werden. In einer echten Providerumgebung würde der ISP-Router als Gateway ins Internet dienen; in dieser Simulation zeigt die Default-Route zurück ins interne Netz, damit Rückantworten und interne Kommunikation funktionieren. Da dies nur eine Simulation ist, stellt dies keine Probleme dar, aber realsitisch gesehen könnte diese Konfiguration eigentlich problematisch werden. 


### 2.4 Ping-Tests
Zum Abschluss habe ich Ping-Tests zwischen verschiedenen Geräten durchgeführt, um zu überprüfen, ob die Kommunikation zwischen den Netzen funktioniert. 

![Ping-Test zu diesem Netzwerk](/N3/4/P3_4_04_Erfolgrecher_Ping.png)

Die erfolgreichen Ping-Antworten zeigen, dass das Routing korrekt eingerichtet wurde und das Netzwerk somit funktioniert. 

---

## 3. Aufgetretene Fehler
### 1. Routingtabelle richtig konfigurieren
Wenn ich ganz ehrlich bin, es lief nicht alles perfekt. Ich hatte Probleme zu verstehen, wie die Routingtabelle an sich funktioniert und konnte diese Aufgabe somit nicht richtig lösen. Ich hatte am Anfang folgendes probiert: 

![Falsche Routingtabelle Konfiguration für statisches Routing](/N3/4/P3_4_05_Routing_Fehler.png)

Mein erster Ansatz war, auf allen Routern eine statische Route mit dem Zielnetzwerk 0.0.0.0/0 einzutragen, also eine Standardroute. Ich ging davon aus, dass die Router so automatisch alle Datenpakete weiterleiten, da sie noch keine spezifischen Informationen über die Zielnetze haben.

Allerdings führte diese Konfiguration dazu, dass die Router nicht wussten, wie sie Pakete an die tatsächlich vorhandenen Zielnetzwerke weiterleiten sollen. Statt gezielter Einträge für die jeweils erreichbaren Netzwerke fehlte die notwendige Information, über welchen nächsten Hop (nächste Router-Adresse) die Pakete zu den jeweiligen Zielnetzen gelangen sollen. Dadurch funktionierte die Verbindung zwischen den Netzwerken nicht wie erwartet.

Nachdem ich mich erneut mit der Funktionsweise von Routingtabellen beschäftigt habe, wurde mir klar, dass für jedes entfernte Zielnetzwerk eine eigene statische Route mit dem entsprechenden nächsten Hop eingetragen werden muss. Erst dadurch können die Router die Pakete korrekt weiterleiten. Inzwischen verstehe ich die Logik hinter statischem Routing deutlich besser und konnte die Routingtabellen entsprechend korrekt konfigurieren.

---

## 3. Fazit
Die Dokumentation zeigt anschaulich, wie durch gezieltes Subnetting und den Einsatz von Transfernetzen eine flexible, effiziente und zukunftssichere Netzwerkstruktur für verschiedene Unternehmensbereiche realisiert und erfolgreich in der Praxis mit Cisco Packet Tracer umgesetzt werden kann.

---

## 4. Abgabe

- Dokumentation mit allen Angaben zum Netzwerk
- Live-Demo bei der LP – Doku und CISCO PT (10’)
- [Excel-Sheet](/N3/4/P3_4_Netzwerk-Einteilung_Loesung.xlsx)
- [Fertige Cisco Datei](/N3/4/Loesung.pkt)

---

## Ressourcen
- [Excel-Sheet-Lösung](/N3/4/P3_4_Netzwerk-Einteilung_Loesung.xlsx)
- [CISCO Packet Tracer Lösung](/N3/4/Loesung.pkt)
- [Tutorial "Routing Teil 2 (Statisches Routing)](https://tbzedu-my.sharepoint.com/:v:/g/personal/marcello_calisto_tbz_ch/ESfr6AaiCt9CuAcLbQ5Nx2oBcs1AZQJmm-E5RJ2z10lIXw?e=09mSUB) (Statisches Routing auf CISCO Packet Tracer erklärt) – 8:55

---

> [⇧ **Zurück zu N3** (Expert)](N3/)
>
> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)
