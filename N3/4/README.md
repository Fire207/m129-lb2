# Subnetting und Routing mit unterschiedlich grossen Netzwerken im letzten Oktett

## Aufgabenstellung 3.4

**Theorie und Praxis kombiniert**

Zuerst erstellen Sie das Netzwerk-Design. Danach setzen Sie die Umgebung mit CISCO Packet Tracer um (Vorlage weiter unten)


## Ausgangslage
Die **IT-Grow Holding** hat ihren **Hauptsitz** in Glattbrugg (Management und Verwaltung). Sie verwaltet zwei Tochterunternehmen. Die Tochter **Global** ist im gleichen Gebäude untergebracht, wie das Management. Die Tochter **Local** ist auf der anderen Strassenseite einquartiert. 


| Produkt:   | Site **Global** | Site **Local** | 
|:-----------|:---------------:|:--------------:|
| PCs        | 30              | 8              | 
| Laptops    | 60              | 7              |
| Drucker    | 7               | 2              |
| **Total**  | **97**          | **17**         |


Die beiden Teilfirmen sind über eine Standleitung miteinander verbunden. Die **beiden Häuser haben getrennte Netze**. Der Hauptsitz ist über einen **DSL-Router mit dem Internet** verbunden. Die IT-Verwaltung wird intern geführt. Sie sind verantworlich für das Netzwerkmanagement der gesamten Holding.

### Vorgaben:

Folgende Bedingungen sind vorgegeben und **müssen** eingehalten werden:

- Vom ISP erhalten sie den IP-Range: **178.19.22.0 /24**
- Erstellen Sie **unterschiedlich grosse Subnetze** - für jede Abteilung eines, plus noch die **Transfernetze**.

# Meine Lösung

**Situations- und Netzwerkplan**

![Netzwerkplan](P3_4_netzwerk_800.jpg)

## 1. Teilauftrag (Theorie)

Erstellen Sie für die **IT-Grow Holding** einen IP-Plan mit folgenden Teil-Aufgaben. Bei jeder Tabelle unten ist **die erste Zeile** als Beispiel ausgefüllt. Wenn sie [**DIESE Excel-Tabelle**](P3_4_Netzwerk-Einteilung.xlsx) vorher korrekt ausfüllen, fällt es Ihnen einfacher. Und; Sie haben eine hervorragende Hilfe bei der späteren Umsetzung.  

1.  Teilen Sie das erhaltene Netz in passende **Subnetze** auf.
2.  Bestimmen Sie die **Netzadressen**, **Netzmasken** und **Broadcastadressen**.
3.  Teilen Sie den **Routerinterfaces IP-Adressen** zu.
4.  Erstellen Sie die **Routingtabellen** für **Router Haus A** und **Router
    Haus B**.


Meine Lösung zum Excel-Sheet befindet sich hier: [Excel-Sheet Lösung](/N3/4/P3_4_Netzwerk-Einteilung_Loesung.xlsx)


### Netzgrössen

| Netz | Benötigte Adressen | Gewählte  Netzgrösse |
|------|-----------|----------------|
| Netz I | 0 PCs + 0 LTs + 0 DR + 2 RT + 2 = 4  |    4  |
| Netz T | AUSFÜLLEN | AUSFÜLLEN |
| Netz A | AUSFÜLLEN | AUSFÜLLEN |
| Netz B | AUSFÜLLEN | AUSFÜLLEN |

### Netzadressen

| Netz   | Grösse | Netzadresse/Netzmaske (Bit) | Dezimale Schreibweise der Netzmaske | Broadcastadresse |
|--------|-----|-----|-----|-----|
| Netz I |  4  | 178.19.22.192 /30  | 255.255.255.252 | 178.19.22.195 |
| Netz T | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |
| Netz A | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |
| Netz B | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |


---

### Grafische Darstellung (Kreis)

HIER DEN KREIS MIT UNTERTEILUNG DER SUBNETZE EINFÜGEN (Z.B. ALS SCREENSHOT). 

**ACHTUNG!** Das folgende Beispiel ist von einer **früheren** Übung und kann nicht verwendet werden!

![Subnetting-Kreis-Beispiel](../../N2/3/P2_3_subnetz-kreis_800.jpg)

- [Kreis-Vorlage mit Subnetzen - Visio-Datei](../5/P3_5_subnetz-kreise.vsdx)


---

<br>

### Router-Interfaces

| **Router**      | **Interfaceadresse** | **Interface** |
|-----------------|----------------------|---------------|
| Router A Netz I | 178.19.22.194 /30    | s1            |
| Router A Netz A | AUSFÜLLEN            | e0            |
| Router A Netz T | AUSFÜLLEN            | s0            |
| Router B Netz B | AUSFÜLLEN            | e0            |
| Router B Netz T | AUSFÜLLEN            | s0            |

### Routingtabelle Router A

| **Destination Network** (Zielnetz + Netzmaske) | **Next Hop** (Nächster Router auf dem Weg zum Ziel) | **Metric** (hier Hop Count)  | **Interface** (auf diesem Router) |
|-----|------|----------|------|
| (A) 178.19.22.0 /25   | -- | 0 | e0 |
| (T) AUSFÜLLEN         | -- | 0 | s0 |
| (I) AUSFÜLLEN         | -- | 0 | s1 |
| (B) AUSFÜLLEN         | AUSFÜLLEN | 1 | s0 |
| (Default) 0.0.0.0 / 0 | 178.19.22.193 /30 | -- | s1 |

### Routingtabelle Router B

| **Destination Network**  (Zielnetz + Netzmaske) | **Next Hop** (Nächster Router auf dem Weg zum Ziel) | **Metric** (hier Hop Count)  | **Interface** (auf diesem Router) |
|--------|-------|-------|---------|
| (T) AUSFÜLLEN  | -- | 0 | s0 |
| (B) AUSFÜLLEN  | -- | 0 | e0 |
| (Default) 0.0.0.0 / 0 | AUSFÜLLEN | -- | s0 |


## 2. Teilauftrag (Praxis)
Setzen Sie diese Netzwerkumgebung mit dem CISCO Packet Tracer um. Nutzen Sie dabei DIESE VORLAGE. Sie müssen **keine** weiteren Geräte anschliessend. Die Namen der Geräte sind bereits eingetragen. Sämtliche Konfigurationen fehlen noch. Achten Sie ausserdem darauf, dass diverse Netzwerkkarten noch eingeschaltet werden müssen, damit sie überhaupt funktionieren.
- [CISCO Packet Tracer Vorlage](Vorlage.pkt)



## Abgabe:
- Dokumentation mit allen Angaben zum Netzwerk
- Live-Demo bei der LP - Doku und CISCO PT (10’)


## Ressourcen:
- [Lösungen zu einer ählichen Aufgabe, die im Unterricht durchgeführt wurde](../5/P3_5_uebung_a.pdf)
- [Tutorial "Routing Teil 2 (Statisches Routing)](https://tbzedu-my.sharepoint.com/:v:/g/personal/marcello_calisto_tbz_ch/ESfr6AaiCt9CuAcLbQ5Nx2oBcs1AZQJmm-E5RJ2z10lIXw?e=09mSUB) (Statisches Routing auf CISCO Packet Tracer erklärt) - 8:55


## WICHTIGER HINWEIS
Ich möchte vorsichtig darauf hinweisen, dass es sich hierbei nicht um die finale Version handelt. Ich bin derzeit noch mit den Vorbereitungen beschäftigt.

<br>



---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

