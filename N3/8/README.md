# VLAN für ein KMU einrichten (ohne Inter-VLAN Routing)

## Aufgabenstellung 3.8

**Ohne Inter-VLAN Routing** bedeutet, dass **nur** innerhalb der jeweiligen VLANs Datenpackete gesendet und empfangen werden können. Ein Datentransfer (z.B. Ping) von einem VLAN in ein anderes VLAN ist mit dieser Konfiguration **noch nicht** möglich.

## Fokus:
Sie kennen und verstehen die wesentlichen Funktionen von VLAN und können eine kleines Firmennetzwerk entsprechend einrichten und optimieren.


## Use Case:

Sie haben festgestellt, dass Ihr lokales Netzwerk zu bestimmten Tageszeiten eine hohe Last aufweist. Damit verbunden sind lästige Performance-Probleme. Sie haben sich für eine VLAN-Lösung entschieden, um den Netzwerk-Traffic der Abteilungen besser aufzuteilen (Broadcast-Domänen pro Abteilung). Sie haben bereits ein Design erstellt, welches diesen Anforderungen gerecht werden soll (auf der nächsten Seite abgebildet). Bei dieser ersten Übung geht es darum, dass die VLANs so aufgebaut werden, dass nur die Mitarbeiter derselben Abteilungen miteinander kommunizieren können. VLAN 10 und VLAN 20 können sich also **noch nicht** gegenseitig pingen.<br>

![VLAN Netzwerk 1](01_VLAN_netzwerk.jpeg)

## Vorgehen:
-   Halten Sie die wichtigsten Infos schriftlich fest (Quick-Step-Doc).
-   CISCO Packet-Tracer öffnen.
-   [DIESES .pkg-File](VLAN_Uebung_CAL_v1.pkt) downloaden und darin öffnen.
-   Netzwerk gemäss Vorgaben einrichten (Siehe unten Ressourcen).
-   Funktionalität überprüfen / allenfalls Troubleshooting.
-   Ablauf in der oben erstellten Doku festhalten (Beweis mit eigenen Screenshots erbringen).
-   Allenfalls Troubleshooting (Falls es nicht funktioniert, sind Umfang und Tiefe relevant).

## Ressourcen:
- [Textdokument mit sämtlichen Kommandos](CISCO_PKT_Kommandos.txt)
- [Tutorial von Luis Lüscher, Kurzfassung](https://bit.ly/3DWf5PT) (ehemaliger Lernender) - 6:37
- [Live-Demo - Calisto 1. Teil](https://bit.ly/4hbO5di) (Ausführlich, während einer Demo-Lektion aufgenommen) - 38:57


## Abgabe:
-  Live-Demo bei der LP (5-10’)
<br>

---

> [!NOTE]
> **WICHTIGER HINWEIS:**  
> Dies ist nicht die finale Version der Dokumentation. Ich bin derzeit noch mit den Vorbereitungen beschäftigt.

---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/ser-cal/m129-lb2)



---

> [⇧ **Zurück zu N3** (Advanced)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/ser-cal/m129-lb2)

---
