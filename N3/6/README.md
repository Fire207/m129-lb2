# Subnetting und Routing mit mehreren, unterschiedlich grossen, Netzwerken über zwei Oktette

## Aufgabenstellung 3.6

**Theorie und Praxis kombiniert**

Zuerst erstellen Sie das Netzwerk-Design. Danach setzen Sie die Umgebung mit CISCO Packet Tracer um (Vorlage weiter unten)


## Ausgangslage
Die weltweit tätige Firma **Global Tech AG** hat ihren **Hauptsitz** in Zürich (Management und Verwaltung) und betreibt zwei Tochtergesellschaften. Eine mit Sitz in Boston (USA) und eine weitere in Paris (EMEA).

| Produkt:   | HQ       | USA     | EMEA    | 
|:-----------|:--------:|:-------:|:-------:|
| PCs        | 25       | 290     | 120     |
| Laptops    | 50       | 510     | 200     | 
| Drucker    | 5        | 20      | 10      | 
| **Total**  | **80**   | **820** | **330** | 


Die Firma hat ihre IT-Infrastruktur bereits erfolgreich in die Cloud migriert und nutzt die globale Infrastruktur des Providers. Die **Lokationen haben getrennte Netze**. Der Hauptsitz ist über einen **DSL-Router mit dem Internet** verbunden.

Für die Netzwerke steht das **Netz 135.233.176 /21**
zur Verfügung. Die Adressen zum  ISP sind ebenfalls darin enthalten und sollen von Ihnen bestimmt werden. Achten Sie hier darauf, dass sie dafür die **letzten zwei verfügbaren IP-Adressen des obigen Ranges** nutzen.


**Situations- und Netzwerkplan**

![Netzwerkplan](P3_6_netzwerk_1000.jpg)

## 1. Teilauftrag (Theorie)

Erstellen Sie für die Firma **Global Tech AG** zuerst einen klaren und fehlerfreien IP-Plan mit folgenden Teil-Aufgaben. Bei jeder Tabelle weiter unten ist **die erste Zeile** als Beispiel ausgefüllt.

- Laden Sie [**DIESES Excel-Sheet**](P3_6_Netzwerk-Einteilung.xlsx) runter und...
    - Teilen Sie das erhaltene Netz in passende **Subnetze** auf.
    - Füllen Sie es gemäss den Vorgaben elektronisch korrekt aus, indem Sie die **Netzadressen**, **Netzmasken** und **Broadcastadressen** bestimmen (Tabelle unten).
    - Schiessen Sie einen Screenshot der Subnetze von **Netzwerk B** (US) und **Netzwerk C** (EMEA). Ergänzen Sie diesen in Ihrer Dokumentation mit entsprechendem Text.
    - Teilen Sie den **Routerinterfaces IP-Adressen** zu (Tabelle unten).
    - Erstellen Sie die **Routingtabellen** für **Router A**, **Router B**, **Router C** und **Router ISP** (Tabelle unten)


### Netzgrössen

| Netz    | Benötigte Adressen | Gewählte  Netzgrösse |
|---------|--------------------|----------------------|
| Netz I  | 0 PCs + 0 LTs + 0 DR + 2 RT + 2 = 4  |    4  |
| Netz T1 | AUSFÜLLEN | AUSFÜLLEN |
| Netz T2 | AUSFÜLLEN | AUSFÜLLEN |
| Netz A  | AUSFÜLLEN | AUSFÜLLEN |
| Netz B  | AUSFÜLLEN | AUSFÜLLEN |
| Netz C  | AUSFÜLLEN | AUSFÜLLEN |

### Netzadressen

| Netz   | Grösse | Netzadresse/Netzmaske (Bit) | Dezimale Schreibweise der Netzmaske | Broadcastadresse |
|--------|-----|-----|-----|-----|
| Netz I |  4  | 135.233.183.252 /30  | 255.255.255.252 | 135.233.183.255 |
| Netz T1 | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |
| Netz T2 | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |
| Netz A  | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |
| Netz A  | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |
| Netz A  | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN | AUSFÜLLEN |

---

### Grafische Darstellung (Kreis)

HIER DEN KREIS MIT UNTERTEILUNG DER SUBNETZE EINFÜGEN (Z.B. ALS SCREENSHOT)

**Achtung!** Das folgende Beispiel ist von einer früheren Übung. 

![Kreisdiagramm](../../N2/4/P2_4_subnetz-kreis_800.jpg) 

- [Kreis-Vorlage - jpg-Bild](../5/P3_5_kreis.png)
- [Kreis-Vorlage mit Subnetzen - Visio-Datei](../5/P3_5_subnetz-kreise.vsdx)


---

<br>

### Router-Interfaces

| **Router**        | **Interfaceadresse** | **Interface** |
|-------------------|----------------------|---------------|
| Router A Netz I   | 135.233.183.254 /30  | s0            |
| Router A Netz A   | AUSFÜLLEN            | e0            |
| Router A Netz T1  | AUSFÜLLEN            | s0            |
| Router B Netz T1  | AUSFÜLLEN            | s0            |
| Router B Netz T2  | AUSFÜLLEN            | s1            |
| Router B Netz B   | AUSFÜLLEN            | e0            |
| Router C Netz T2  | AUSFÜLLEN            | s0            |
| Router C Netz C   | AUSFÜLLEN            | e0            |


### Routingtabelle Router A

| **Destination Network** (Zielnetz + Netzmaske) | **Next Hop** (Nächster Router auf dem Weg zum Ziel) | **Metric** (hier Hop Count)  | **Interface** (auf diesem Router) |
|-----|------|----------|------|
| (I) 135.233.183.252 /30 | -- | 0 | s0 |
| (A) AUSFÜLLEN  | AUSFÜLLEN | 0 | e0 |
| (T1) AUSFÜLLEN | AUSFÜLLEN | 0 | s1 |
| (T2) AUSFÜLLEN | AUSFÜLLEN | 1 | s1 |
| (B) AUSFÜLLEN  | AUSFÜLLEN | 1 | s1 |
| (C) AUSFÜLLEN  | AUSFÜLLEN | 2 | s1 |
| (Default) 0.0.0.0 / 0 | 135.233.183.253 /30 | -- | s0 |

### Routingtabelle Router B

| **Destination Network**  (Zielnetz + Netzmaske) | **Next Hop** (Nächster Router auf dem Weg zum Ziel) | **Metric** (hier Hop Count)  | **Interface** (auf diesem Router) |
|--------|-------|-------|---------|
| (T1) AUSFÜLLEN  | -- | 0 | s0 |
| (T2) AUSFÜLLEN  | -- | 0 | s1 |
| (B) AUSFÜLLEN   | -- | 0 | e0 |
| (Default) 0.0.0.0 / 0 | 135.233.183.249 /30 | -- | s0 |


### Routingtabelle Router C

| **Destination Network**  (Zielnetz + Netzmaske) | **Next Hop** (Nächster Router auf dem Weg zum Ziel) | **Metric** (hier Hop Count)  | **Interface** (auf diesem Router) |
|--------|-------|-------|---------|
| (T2) AUSFÜLLEN | -- | 0 | s0 |
| (C) AUSFÜLLEN  | -- | 0 | e0 |
| (Default) 0.0.0.0 / 0 | 135.233.183.245 /30 | -- | s0 |


## 2. Teilauftrag (Praxis)
Setzen Sie diese Netzwerkumgebung mit dem CISCO Packet Tracer um. Nutzen Sie dabei die unten verlinkte Vorlage. Sie müssen **keine** weiteren Geräte anschliessend. Die Namen der Geräte sind bereits eingetragen. Sämtliche Konfigurationen fehlen noch. Achten Sie ausserdem darauf, dass diverse Netzwerkkarten noch eingeschaltet werden müssen, damit sie überhaupt funktionieren.
- [CISCO Packet Tracer Vorlage](Vorlage.pkt)



### Abgabe:
- Dokumentation mit allen Angaben zum Netzwerk
- Live-Demo bei der LP - Doku und CISCO PT (10’)


### Ressourcen:
- [Lösungen zu einer ählichen Aufgabe, die im Unterricht durchgeführt wurde](../5/P3_5_uebung_a.pdf)
- [Tutorial "Routing Teil 2 (Statisches Routing)](https://web.microsoftstream.com/video/0d47cf40-6a8a-4539-a7b4-b0cfeeac51ce?list=studio) (Statisches Routing auf CISCO Packet Tracer erklärt) - 8:55


--- 



### Check: Topics, die in der Doku festgehalten sein sollten:

- [x] Das Excel-Sheet ist korrekt ausgefüllt (Beweis gemäss Angaben oben)
- [x] Die IPs inkl. CIDR sämtlicher PCs (z.B. in einer Tabelle)
- [x] Die Netzwerk-ID's aller Subnetze (z.B. in einer Tabelle)
- [x] Anteil oder Anzahl genutzter und freier IP-Adressen pro Subnetz.
- [x] Die Konfigurationen sämtlicher Geräte.
- [x] Beweis der Funktionalität (Ping, Datentransfer).

### Weitere formative Fragen, auf die in der Doku eingegangen werden kann:
- [ ] Wieviele freie IP-Adressen gibt es in der Abteilung **Einkauf**
- [ ] Ist ein mögliches Wachstum der Firma berücksichtigt?
- [ ] Ist das Netzwerk-Design sinnvoll?
- [ ] Gibt es Verbesserungsvorschläge bzgl. Netzwerk-Design?
- [ ] Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?


---

> [!NOTE]
> **WICHTIGER HINWEIS:**  
> Dies ist nicht die finale Version der Dokumentation. Ich bin derzeit noch mit den Vorbereitungen beschäftigt.

---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/ser-cal/m129-lb2)


<br>


---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/ser-cal/m129-lb2)

