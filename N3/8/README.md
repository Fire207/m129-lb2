# VLAN für ein KMU einrichten (ohne Inter-VLAN Routing)

## Aufgabenstellung 3.8

**Ohne Inter-VLAN Routing** bedeutet, dass **nur** innerhalb der jeweiligen VLANs Datenpackete gesendet und empfangen werden können. Ein Datentransfer (z.B. Ping) von einem VLAN in ein anderes VLAN ist mit dieser Konfiguration **noch nicht** möglich.

## Fokus:
Sie kennen und verstehen die wesentlichen Funktionen von VLAN und können eine kleines Firmennetzwerk entsprechend einrichten und optimieren.


## Use Case:

Sie haben festgestellt, dass Ihr lokales Netzwerk zu bestimmten Tageszeiten eine hohe Last aufweist. Damit verbunden sind lästige Performance-Probleme. Sie haben sich für eine VLAN-Lösung entschieden, um den Netzwerk-Traffic der Abteilungen besser aufzuteilen (Broadcast-Domänen pro Abteilung). Sie haben bereits ein Design erstellt, welches diesen Anforderungen gerecht werden soll (auf der nächsten Seite abgebildet). Bei dieser ersten Übung geht es darum, dass die VLANs so aufgebaut werden, dass nur die Mitarbeiter derselben Abteilungen miteinander kommunizieren können. VLAN 10 und VLAN 20 können sich also **noch nicht** gegenseitig pingen.<br>

![VLAN Netzwerk 1](01_VLAN_netzwerk.jpeg)

# Meine Lösung

## 1. Erklärung VLAN
Ein VLAN (Virtual Local Area Network) ist ein logisches, virtuelles Netzwerk, das es ermöglicht, einen physischen Switch in mehrere getrennte Netzwerke aufzuteilen.

In einem normalen Netzwerk ohne VLANs werden Broadcasts (Rundrufe von einem Gerät an alle anderen) an sämtliche angeschlossenen Geräte gesendet. Das kann bei vielen Geräten zu einer hohen Netzwerklast und Performance-Problemen führen. VLANs lösen dieses Problem, indem sie das Netzwerk in kleinere, isolierte Bereiche aufteilen.

Jedes VLAN bildet eine eigene Broadcast-Domäne. Das bedeutet, ein Broadcast, der in VLAN 10 (GL) gesendet wird, erreicht nur die Geräte in VLAN 10 und stört die anderen Abteilungen wie die Buchhaltung oder den Verkauf nicht.

Man kann sich das so vorstellen, als würde man aus einem einzigen, grossen Switch vier separate, kleinere Switches machen – einen für jede Abteilung (GL, Buchhaltung, Verkauf, Einkauf). Obwohl alle PCs am selben physischen Gerät angeschlossen sind, können sie nur mit Geräten in ihrem eigenen "virtuellen Switch" kommunizieren.

Die Hauptvorteile sind:
- Performance-Steigerung: Weniger unnötiger Broadcast-Verkehr im Netz.
- Sicherheit: Die Abteilungen sind voneinander isoliert. Sensible Daten aus der Buchhaltung können nicht versehentlich im Verkaufs-Netzwerk landen.
- Flexibilität und Organisation: Geräte werden logisch nach Abteilung gruppiert, nicht nur nach ihrem physikalischem Anschluss.

In dieser Aufgabe richten wir genau diese Trennung ein. Da kein Inter-VLAN-Routing konfiguriert wird, ist die Kommunikation zwischen den verschiedenen VLANs absichtlich unterbunden.

## 2. Planungsphase (Theorie) 
Um ein Netzwerk nun in VLANs zu unterteilen und das Netzwerkverkehr zu segmentieren, wird das Netzwerk in 4 separate VLANs unterteilt. Jede Abteilung erhält ihr eigenes VLAN, wodurch Broadcast-Anfragen nur innerhalb der jerweiligen Abteilung bleiben. da in dieser ersten Phase kein Inter-VLAN-Routing konfiguriert wird, können die Abteilungen nicht miteinander kommunizieren, was die Sicherheit und Übersichtlichkeit erhöht. 

### 2.1 IP-Adressplan

Zuerst werden die IP-Adressen für alle Geräte und Schnittstellen im Netzwerk festgelegt. Dies beinhaltet die Endgeräte, die virtuellen Gateways für jedes VLAN auf dem internen Router und das Transfernetz für die Verbindung zum Internet. 

| Gerät                              | Abteilung     | VLAN ID | IP-Adresse        | Subnetzmaske      | Gateway          |
|-------------------------------------|--------------|---------|-------------------|-------------------|------------------|
| **VLAN 10: GL**                    |              |         |                   |                   |                  |
| Gateway RT-Internal (Gi0/0.10)     | -            | 10      | 10.0.0.1          | 255.255.255.0     | -                |
| PC11                               | GL           | 10      | 10.0.0.11         | 255.255.255.0     | 10.0.0.1         |
| PC12                               | GL           | 10      | 10.0.0.12         | 255.255.255.0     | 10.0.0.1         |
| **VLAN 20: Buchhaltung**           |              |         |                   |                   |                  |
| Gateway RT-Internal (Gi0/0.20)     | -            | 20      | 192.168.10.1      | 255.255.255.0     | -                |
| PC21                               | Buchhaltung  | 20      | 192.168.10.21     | 255.255.255.0     | 192.168.10.1     |
| PC22                               | Buchhaltung  | 20      | 192.168.10.22     | 255.255.255.0     | 192.168.10.1     |
| **VLAN 30: Verkauf**               |              |         |                   |                   |                  |
| Gateway RT-Internal (Gi0/0.30)     | -            | 30      | 172.16.0.1        | 255.255.255.0     | -                |
| PC31                               | Verkauf      | 30      | 172.16.0.31       | 255.255.255.0     | 172.16.0.1       |
| PC32                               | Verkauf      | 30      | 172.16.0.32       | 255.255.255.0     | 172.16.0.1       |
| **VLAN 40: Einkauf**               |              |         |                   |                   |                  |
| Gateway RT-Internal (Gi0/0.40)     | -            | 40      | 192.168.100.1     | 255.255.255.0     | -                |
| PC41                               | Einkauf      | 40      | 192.168.100.41    | 255.255.255.0     | 192.168.100.1    |
| PC42                               | Einkauf      | 40      | 192.168.100.42    | 255.255.255.0     | 192.168.100.1    |
| **Transfernetz (WAN-Verbindung)**  |              |         |                   |                   |                  |
| Interner Router (z.B. Gi0/1)       | -            | -       | 172.16.254.1      | 255.255.255.252   | -                |
| ISP Router (z.B. Gi0/0)            | -            | -       | 172.16.254.2      | 255.255.255.252   | -                |

### 2.2 VLAN-Plan am Switch
Als nächstes wird geplant, welche Switch-Ports welchen VLANs zugeordnet werden. Jeder Port, an dem ein PC hängt, wird als Access Port konfiguriert. Das bedeutet, dass er nur einem einzigen VLAN gehört. 

| VLAN ID | Name        | Abteilung     | Zugeordnete Switch-Ports |
|--------|-------------|--------------|-------------------------|
| 10     | GL          | Geschäftsleitung | FastEthernet0/1, Fa0/2   |
| 20     | Buchhaltung | Buchhaltung    | FastEthernet0/3, Fa0/4   |
| 30     | Verkauf      | Verkauf       | FastEthernet0/5, Fa0/6   |
| 40     | Einkauf      | Einkauf       | FastEthernet0/7, Fa0/8   |

---

## 3. Konfiguration in Cisco Packet Tracer (Praxis)
Nachdem die Planungsphase abgeschlossen ist, folgt nun die praktische Umsetzung der Konfiguration in Cisco Packet Tracer. Ziel ist es, das Netzwerk gemäss dem entworfenen Plan in logische VLANs zu segmentieren, um die Netzwerkleistung und Sicherheit zu erhöhen.

![Leeres Netzwerk](/N3/8/P3_8_1_Netz_ohne_Konfiguation.png)
**Erklärung zum Bild**: Hier sind die Geräte mich nichts angeschlossen. Dies wurde dementsprechend noch angepasst. 

![Netzwerke sind übersichtlicher eingeteilt](/N3/8/P3_8_2_Netz_angepasst_Switch-zu-Router.png)
**Erklärung zum Bild**: Als Basis habe ich die Netzwerk-Topologie aus dem 'Use Case' nachgebaut. Zur besseren Übersichtlichkeit wurden die einzelnen VLAN-Bereiche farblich markiert. Zusätzlich wurde ein ISP-Router hinzugefügt, um das Netzwerk bereits für einen zukünftigen Internetzugang (WAN) vorzubereiten. Dies schult das Verständnis für reale Netzwerkszenarien.

Nun geht es weiter mit der Erstellung der VLANs. 
 
---

### 3.1 VLANs erstellen
Zuerst werden die vier VLANs am Switch erstellen und benannt. In den anderen Dokumentationen in diesem Repository habe ich die Konfigurationen im Cisco Packet Tracer öfter übers GUI (Graphical User Interface = Grafische Benutzeroberfläche) gemacht, doch bei der Konfiguration der VLANs entscheide ich mich die Konfigurationen über die Kommandozeile (CLI) durchzuführen. 

So führte ich das durch: 

![Konfiguration vom Switch über die Kommandozeile](/N3/8/P3_8_3_VLAN_erstellt_CLI.png)

Falls die ausgeführten Befehle beim Screenshot nicht lesbar wären, wäre hier sonst der Code, der ausgeführt wurde: 
```
enable
configure terminal

vlan 10
 name GL
exit

vlan 20
 name Buchhaltung
exit

vlan 30
 name Verkauf
exit

vlan 40
 name Einkauf
exit
```

Grundsätzlich hätte man die VLANs auch übers GUI erstellen können: 
![VLAN Konfiguration übers GUI](/N3/8/P3_8_6_VLAN_GUI.png)

Dies wäre eine andere Option gewesen, falls ich mit der CLI (Kommandozeile) keine Ahnung gehhabt hätte. Nun habe ich es mit der Kommandozeile durchgeführt. 

---

### 3.2 Ports den VLANs zuweisen
Jetzt werden die Switch-Ports den jeweiligen VLANs zugeordnet. Die Ports für die PCs werden als Access Ports konfiguriert, während der Port zum Router als Trunk Port eingerichtet wird, damit er den Datenverkehr aller VLANs transportieren kann.

Ich habe dies über CLI ausgeführt: 
![VLAN Konfiguration für die Switch-Ports konfiguriert über CLI](/N3/8/P3_8_4_VLAN_am_Switch_konfiguriert.png)

Falls der Screenshot nicht lesbar wäre, wäre es sonst auch als Code geschrieben: 
```
configure terminal

// Ports für VLAN 10 (GL) als Access-Ports
interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 10
exit

// Ports für VLAN 20 (Buchhaltung) als Access-Ports
interface range FastEthernet0/3 - 4
 switchport mode access
 switchport access vlan 20
exit

// Ports für VLAN 30 (Verkauf) als Access-Ports
interface range FastEthernet0/5 - 6
 switchport mode access
 switchport access vlan 30
exit

// Ports für VLAN 40 (Einkauf) als Access-Ports
interface range FastEthernet0/7 - 8
 switchport mode access
 switchport access vlan 40
exit

// Port zum Router (z.B. GigabitEthernet0/1) als Trunk-Port
interface GigabitEthernet0/1
 switchport mode trunk
exit

end
```

---

### 3.3 IP-Adressen der PCs und Router konfigurieren 
Als erstes weise ich den PCs ihre nötige IP-Adresse, Subnetzmaske und Gateway-IP zu. Somit muss ich die Konfiguration später nicht mehr machen. Dies gilt nicht nur für PCs, sondern auch für den Router, der zum Switch führt. Der braucht definitiv noch eine IP-Adresse, damit die Abteilungen überhaupt ins Internet gehen können (Siehe Abschnitt 2.1).

![Alle PCs und Router konfiguriert](/N3/8/P3_8_5_Alle_Geräte_verbunden.png)
Alle Geräte sind am LAN verbunden zu den entsprechenden LAN-Ports, damit sie zu den richtigen VLANs gehören. 

Das war aber noch nicht alles. Schliesslich soll dieses Netzwerk 2 Router verwenden. Eines für den internet Router für die VLAN-Netzwerke und eines, womit die VLANs nachher ins Internet gehen können. 
Dies wurde so konfiguriert: 
![Konfiguration Routingtabelle](/N3/8/P3_8_7_Routingtabelle_Konfiguration.png)

Nun fehlt noch ein relevanter Schritt und das wäre die Konfiguration der VLAN-Gateways beim internen Router. Denn wie soll der Router genau wissen, welche Netzwerke er wo zum ISP dann leiten muss? Genau diese Konfiguration fehlt noch. Dies habe ich so konfiguriert: 

![VLAN Sub-Interface beim Router konfiguriert](/N3/8/P3_8_8_Router_VLAN_Konfiguration.png)

---

> [!NOTE]
> **WICHTIGER HINWEIS:**  
> Der Router selbst hat beim Port "GigabitEthernet0/0" selber keine IP-Adresse konfiguriert, da er ja der Gateway zu den VLANs darstellt und der Router nur 2 Ports besitzt. Der zweite Port "GigabitEthernet0/1" hat die IP "172.16.254.1/30", welches zum ISP-Router führt. Die Konfiguration der Routingtabelle war eben genau wichtig, damit der interne Router eine statische Konfiguration hinterlegt hat, um dann ins Internet zu kommen. 

---

### 3.4 Funktionalität überprüfen
Um zu überprüfen, ob die Konfiguration erfolgreich war, werden Ping-Tests durchgeführt. Ich fügte ein paar Screenshots hinein, um zu zeigen, ob die Netzwerkverbindung funktionierte oder nicht. Ich führte einen Ping-Test aus und das mein Ergebnis

![Erfolgreicher Ping-Test](/N3/8/P3_8_9_Erfolgreicher_Ping-Test.png)

Das Netzwerk scheint grundsätzlich funktionsfähig zu sein. Es ist darauf hinzuweisen, dass alle Computer Zugriff auf den ISP-Router haben, auch als "das Internet" bekannt. Darüber hinaus ist es ihnen auch möglich, sich über die Abteilungen hinweg zu pingen. 

---

## 4. Aufgetretene Fehler
Es traten keine Fehler auf. Die Konfiguration verlief einwandfrei!

---

## 5. Fazit
In dieser Aufgabe habe ich erfolgreich ein Firmennetzwerk mittels VLANs und einer "Router on a Stick"-Konfiguration segmentiert, um die Netzwerkleistung zu verbessern. Nach der Planung der IP-Adressen und der Konfiguration von Switch und Router bestätigten Tests die einwandfreie Kommunikation innerhalb der jeweiligen Abteilungen. Eine zentrale Erkenntnis war, dass der Router standardmässig das Routing zwischen den VLANs erlaubt. Die Übung hat mein praktisches Verständnis für VLANs und Router-Konfigurationen vertieft und das Netzwerk erfolgreich für den Internetzugang vorbereitet. Nun weiss ich, wie man ein kleines VLAN-Netzwerk mit Internetverbindung bereitstellt. 

---

## Vorgehen:
-   Halten Sie die wichtigsten Infos schriftlich fest (Quick-Step-Doc).
-   CISCO Packet-Tracer öffnen.
-   [DIESES .pkg-File](VLAN_Uebung_CAL_v1.pkt) downloaden und darin öffnen.
-   Netzwerk gemäss Vorgaben einrichten (Siehe unten Ressourcen).
-   Funktionalität überprüfen / allenfalls Troubleshooting.
-   Ablauf in der oben erstellten Doku festhalten (Beweis mit eigenen Screenshots erbringen).
-   Allenfalls Troubleshooting (Falls es nicht funktioniert, sind Umfang und Tiefe relevant).-   

---

## Ressourcen:
- [Textdokument mit sämtlichen Kommandos](CISCO_PKT_Kommandos.txt)
- [Tutorial von Luis Lüscher, Kurzfassung](https://bit.ly/3DWf5PT) (ehemaliger Lernender) - 6:37
- [Live-Demo - Calisto 1. Teil](https://bit.ly/4hbO5di) (Ausführlich, während einer Demo-Lektion aufgenommen) - 38:57

---

## Abgabe:
- [Cisco Packet Tracer Lösungsdatei](/N3/8/VLAN_Loesung_CHR.pkt)
-  Live-Demo bei der LP (5-10’)
<br>

---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---