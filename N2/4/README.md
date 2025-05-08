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


### Tasks:

Führen Sie folgende Tasks durch:


1. Dokumentieren Sie Ihr Vorgehen nachvollziehbar. Achten Sie darauf, dass **wichtige und nutzvolle Informationen** (wie z.B. die **Netzwerk-IDs** etc...) festgehalten werden und halten Sie sich an die allgemeinen Vorgaben des Coaches (z.B. Form der Dokumentation, Demos etc...).

2. Unten ist ein Kreisdiagramm dargestellt. Für das Transfernetz gibt es da **zwei Varianten**. Entscheiden Sie sich diesmal für die (zweite) Variante, die im Berufsfeld öfters umgesetzt wird (am hintersten Ende des Kuchens). Falls Sie für Ihre Dokumentation bei dieser oder anderen Aufgaben selber ein solches Kreisdiagramm erstellen möchten, können Sie dafür [**DIESE Visio-Vorlage**](../3/P2_3_subnetz-kreis_BEISPIEL_VORLAGE.vsdx) (aus der letzten Übung) downloaden und bearbeiten. Das erleichter das Verständnis und gibt natürlich wieder Extra-mile Punkte.

Hier ein Beispiel, wie das aussehen könnte.
    ![Kreisdiagramm](P2_4_subnetz-kreis_800.jpg)

3. Laden Sie [**DIESES Excel-Sheet**](P2_4_Netzwerk-Einteilung.xlsx) runter und...
    - Füllen Sie es gemäss den Vorgaben elektronisch aus.
    - Schiessen Sie einen Screenshot der Subnetze von **Verkauf** und **GL**. Ergänzen Sie diesen in Ihrer Dokumentation mit entsprechendem Text.


4.  Laden Sie [**DIESE Packet Tracer Vorlage**](P2_4_Vorlage.pkt) runter und...
    - Bauen Sie das oben definierte Netzwerk darin auf (Geräte korrekt mit Ethernetkabeln verbinden).
    - Achten Sie auf die **Reihenfolge** der Subnetze (Oben links ist die Abteilung GL, oben rechts die Abteilung Verkauf, unten links der Betrieb und unten rechts die Abteilung Einkauf)
    - Berücksichtigen Sie die Namenskonvention (gemäss Netzwerkplan)
    - Die **erste IP-Adresse** jedes Subnets ist für den **Router** reserviert.
    - Die Endgeräte erhalten eine IP-Adressen innerhalb ihres Subnetzes.
    - Wenn Sie das Netzwerk-Design **sauber aufgezeichnet** haben, ist es einfacher, die acht PCs und die beiden Router korrekt zu konfigurieren. Printer und weitere PCs müssen sie **nicht** hinzufügen. Die Geräte, die in der Packet Tracer Vorlage bereits vorhanden sind, reichen aus.
    - Konfigurieren Sie sämtliche Geräte so, dass alles nachvollziehbar ist und einwandfrei funktioniert.
    - Testen Sie vor der Abgabe sämtliche Komponenten.
    - Demonstrieren Sie die laufende Umgebung und die Doku Ihrem Coach/Lehrer. Überlegen Sie sich vorher, wie sie das kurz und nachvollziehbar vorzeigen können. 

# Lösungen
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 
(Lösung folgt)


---

> [⇧ **Zurück zu N2** (Basic)](N2/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

<br>