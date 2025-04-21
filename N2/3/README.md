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


### Tasks:

Führen Sie folgende Tasks durch:


1. Dokumentieren Sie Ihr Vorgehen nachvollziehbar. Achten Sie darauf, dass **wichtige und nutzvolle Informationen** (wie z.B. die **Netzwerk-IDs** etc...) festgehalten werden und halten Sie sich an die allgemeinen Vorgaben des Coaches (z.B. Form der Dokumentation, Demos etc...).

2. Unten ist ein Kreisdiagramm dargestellt. Für das Transfernetz gibt es da **zwei Varianten**. Für welche dieser beiden entscheiden Sie sich? Begründen Sie Ihre Entscheidung. Falls Sie für Ihre Dokumentation bei dieser oder anderen Aufgaben selber ein solches Kreisdiagramm erstellen möchten, können Sie dafür [**DIESE Visio-Vorlage**](P2_3_subnetz-kreis_BEISPIEL_VORLAGE.vsdx) downloaden und bearbeiten. Das erleichter das Verständnis und gibt Extra-mile Punkte. ;-) 

    ![Kreisdiagramm](P2_3_subnetz-kreis_800.jpg)

3. Laden Sie [**DIESES Excel-Sheet**](P2_3_Netzwerk-Einteilung.xlsx) runter und...
    - Füllen Sie es gemäss den Vorgaben elektronisch aus.
    - Schiessen Sie einen Screenshot der **ersten zwei Subnetze** (1. und 2. Netzwerk) und ergänzen Sie diesen in Ihrer Dokumentation mit entsprechendem Text.


4.  Laden Sie [**DIESE Packet Tracer Vorlage**](P2_3_Vorlage.pkt) runter und...
    - Bauen Sie das oben definierte Netzwerk darin auf (Geräte korrekt mit Ethernetkabeln verbinden).
    - Achten Sie auf die **Reihenfolge** der Subnetze (Links ist die Abteilung Produktion, rechts die Abteilung Verkauf)
    - Berücksichtigen Sie die Namenskonvention (gemäss Netzwerkplan)
    - Die **erste IP-Adresse** jedes Subnets ist für den **Router** reserviert.
    - Die Endgeräte erhalten eine IP-Adressen innerhalb ihres Subnetzes.
    - Wenn Sie das Netzwerk-Design **sauber aufgezeichnet** haben, ist es einfacher, die vier PCs und die beiden Router korrekt zu konfigurieren. Printer und weitere PCs müssen sie **nicht** hinzufügen. Die Geräte, die in der Packet Tracer Vorlage bereits vorhanden sind reichen aus.
    - Konfigurieren Sie sämtliche Geräte so, dass alles nachvollziehbar ist und einwandfrei funktioniert.
    - Testen Sie vor der Abgabe sämtliche Komponenten.
    - Demonstrieren Sie die laufende Umgebung und die Doku Ihrem Coach/Lehrer. Überlegen Sie sich vorher, wie sie das kurz und nachvollziehbar vorzeigen können. 

# Lösungen
Hier folgen meine Beweise in Form von Screenshots und Erklärungen: 
(Lösung folgt)


<br>