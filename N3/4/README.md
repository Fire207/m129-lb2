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
| Netz T | 4      | 178.19.22.160 /30           | 255.255.255.252    | 178.19.22.163       |
| Netz I | 4      | 178.19.22.192 /30           | 255.255.255.252    | 178.19.22.195       |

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

## 1.6 Excel-Sheet

Ich löste die Excel-Aufgabe so gut es ging und packe hier die [Excel-Sheet mit Lösungen](/N3/4/P3_4_Netzwerk-Einteilung_Loesung.xlsx) und ein paar Screenshots als Beweise, im Fall wenn die Excel-Datei nicht funktionieren sollte: 
![Excel Screenshot von den ersten beiden Subnetzen](/N3/4/P3_4_Die%20ersten%20beiden%20Subnetze.png)
![Excel Screenshot von den beiden Transfernetzen gleich anschliessend](/N3/4/P3_4_Die%20beiden%20Transfernetze%20gleich.png)
![Excel Screenshot von den beiden Transfernetzen ganz zuhinterst beim Netzwerk](/N3/4/P3_4_Die%20beiden%20Transfernetze%20ganz%20hinten.png)
Kurzgesagt: Die Transfernetze verbinden mehrere Router über eine Routingtabelle. So werden mehrere Netzwerke verbunden und alle miteinander verbunden. 

---

## 2. Teilauftrag (Praxis-Teil mit Cisco Packet Tracer)

### 2.1 Alle PCs eingerichtet:


### 2.2 Gateways einrichten: 


### 2.3 Routingtabelle konfigurieren: 


### 2.4 Ping-Tests:



---

## Abgabe

- Dokumentation mit allen Angaben zum Netzwerk
- Live-Demo bei der LP – Doku und CISCO PT (10’)

---

## Ressourcen
- [Excel-Sheet-Lösung](/N3/4/P3_4_Netzwerk-Einteilung_Loesung.xlsx)
- [CISCO Packet Tracer Lösung](/N3/4/Loesung.pkt)
- [Tutorial "Routing Teil 2 (Statisches Routing)](https://tbzedu-my.sharepoint.com/:v:/g/personal/marcello_calisto_tbz_ch/ESfr6AaiCt9CuAcLbQ5Nx2oBcs1AZQJmm-E5RJ2z10lIXw?e=09mSUB) (Statisches Routing auf CISCO Packet Tracer erklärt) – 8:55

---

## Wichtiger Hinweis

*Dies ist noch nicht die finale Version der Dokumentation. Ich bin derzeit noch mit den Vorbereitungen beschäftigt.*

---

> [⇧ **Zurück zu N3** (Expert)](N3/)
>
> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/ser-cal/m129-lb2)
