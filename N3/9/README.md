# VLAN für ein KMU einrichten (mit Inter-VLAN Routing)

## Aufgabenstellung 3.9

**Mit Inter-VLAN Routing** bedeutet, dass **auch VLAN-übergreifend** Datenpackete gesendet und empfangen werden können. Ein Datentransfer (z.B. Ping) von einem VLAN in ein anderes VLAN ist mit dieser Konfiguration nun **möglich**.


## Fokus:
Sie kennen und verstehen die wesentlichen Funktionen von VLAN und können eine kleines Firmennetzwerk entsprechend einrichten, optimieren und ausbauen (über einen Router hinweg)


## Use Case:

Nachdem Sie nun das LAN der Firma mit den entsprechenden VLAN’s (unterschiedliche Broadcast-Domains) konfiguriert haben, setzen Sie sich mit dem zweiten Schritt – dem Routing – auseinander. Damit die Mitarbeiter auch abteilungsübergreifend kommunizieren und in’s WAN können, muss auf Layer 3 noch ein korrektes Routing ermöglicht werden. Konfigurieren Sie den Router so, dass VLAN-Übergreifend und auch über den Router hinweg kommuniziert werden kann.<br>

![VLAN Netzwerk 2](3-9_VLAN_netzwerk.jpg)


# Meine Lösung

## 1. Erklärung zu VLAN
Erklärung Inter-VLAN Routing
Nachdem in der vorherigen Aufgabe die VLANs zur Segmentierung des Netzwerks eingerichtet wurden, geht es in diesem Schritt darum, die kontrollierte Kommunikation zwischen diesen VLANs zu ermöglichen. Dies wird als Inter-VLAN Routing bezeichnet.

Während VLANs auf Layer 2 (Datensicherungsschicht) arbeiten, um Netzwerke zu trennen, findet das Routing auf Layer 3 (Vermittlungsschicht) statt. Der Router agiert hier als zentrale Vermittlungsstelle. Er nimmt Datenpakete aus einem VLAN (z.B. VLAN 10) entgegen und leitet sie gezielt in ein anderes VLAN (z.B. VLAN 50) weiter.

Man kann sich den Router wie einen intelligenten Verkehrspolizisten an einer grossen Kreuzung vorstellen, der die verschiedenen "Strassen" (VLANs) miteinander verbindet. Jedes Datenpaket, das sein eigenes VLAN verlassen möchte, geht zuerst zum Router, der dann entscheidet, in welches Ziel-VLAN es weitergeleitet werden soll.

In dieser Aufgabe wird das "Router on a Stick"-Prinzip erweitert, um nicht nur alle VLANs miteinander zu verbinden, sondern auch den Zugang zum Internet (WAN) zu gewährleisten.

---

## 2. Planungsphase (Theorie)
Die grundlegende Planung aus Aufgabe 3.8 wird übernommen und um das neue VLAN 50 (Logistik) erweitert. Die IP-Adressen und Gateways werden für alle Abteilungen definiert, um eine strukturierte und funktionierende Kommunikation sicherzustellen.

### 2.1 IP-Adressplan

Der IP-Plan wird um die neue Abteilung "Logistik" (VLAN 50) ergänzt. Jedes VLAN hat weiterhin sein eigenes Subnetz und ein dediziertes Gateway auf dem Router.

| Gerät        | Abteilung    | VLAN ID | IP-Adresse       | Subnetzmaske   | Gateway             |
|--------------|-------------|---------|------------------|---------------|---------------------|
| VLAN 10: GL   |              | 10      | 10.0.0.11        | 255.255.255.0 | 10.0.0.1            |
| PC11          | GL           | 10      | 10.0.0.11       | 255.255.255.0 | 10.0.0.1            |
| PC12          | GL           | 10      | 10.0.0.12       | 255.255.255.0 | 10.0.0.1            |
| VLAN 20: Buchhaltung |              | 20      | 192.168.10.21    | 255.255.255.0 | 192.168.10.1        |
| PC21          | Buchhaltung  | 20      | 192.168.10.21   | 255.255.255.0 | 192.168.10.1        |
| PC22          | Buchhaltung  | 20      | 192.168.10.22   | 255.255.255.0 | 192.168.10.1        |
| VLAN 30: Verkauf |              | 30      | 172.16.0.31     | 255.255.255.0 | 172.16.0.1          |
| PC31          | Verkauf      | 30      | 172.16.0.31    | 255.255.255.0 | 172.16.0.1          |
| PC32          | Verkauf      | 30      | 172.16.0.32     | 255.255.255.0 | 172.16.0.1          |
| VLAN 40: Einkauf |              | 40      | 192.168.100.41  | 255.255.255.0 | 192.168.100.1       |
| PC41          | Einkauf      | 40      | 192.168.100.41  | 255.255.255.0 | 192.168.100.1       |
| PC42          | Einkauf      | 40      | 192.168.100.42  | 255.255.255.0 | 192.168.100.1       |
| VLAN 50: Logistik |              | 50      | 192.168.1.51    | 255.255.255.0 | 192.168.1.1          |
| PC51          | Logistik     | 50      | 192.168.1.51   | 255.255.255.0 | 192.168.1.1          |
| PC52          | Logistik     | 50      | 192.168.1.52    | 255.255.255.0 | 192.168.1.1          |
| Transfernetz (WAN-Verbindung) |              |         | 172.16.254.1   | 255.255.255.252 | -                   |
| Interner Router (z.B. Gi0/2) |              |         | 172.16.254.1   | 255.255.255.252 | -                   |
| ISP Router (z.B. Gi0/0)    |              |         | 172.16.254.2   | 255.255.255.252 | -                   |

---

### 2.2 VLAN-Plan an den Switches

Da nun zwei Switches im Einsatz sind, wird der Plan aufgeteilt:

**Switch0 (links):**

| VLAN ID | Name    | Zugeordnete Switch-Ports |
|--------|---------|--------------------------|
| 10     | GL      | FastEthernet0/1, Fa0/2   |
| 20     | Buchhaltung | FastEthernet0/3, Fa0/4  |
| 30     | Verkauf  | FastEthernet0/5, Fa0/6  |
| 40     | Einkauf  | FastEthernet0/7, Fa0/8  |
| 50     | Logistik | FastEthernet0/1, Fa0/2   |

**Switch1 (rechts):**
| VLAN ID | Name    | Zugeordnete Switch-Ports |
|--------|---------|--------------------------|
| 50     | Logistik      | FastEthernet0/1, Fa0/2   |

---

## 3. Konfiguration in Cisco Packet Tracer (Praxis)
In diesem Abschnitt wird die Konfiguration der Switches und des Routers vorgenommen, um das Inter-VLAN-Routing zu ermöglichen.

### 3.1 VLANs erstellen
Die Konfiguration von VLAN 10-40 und den Access-Ports bleibt wie in Aufgabe 3.8. Der Port zum Router (z.B. GigabitEthernet0/1) muss als Trunk konfiguriert sein. 

So führte ich das durch: 
#### Befehle am internen Router via Befehlszeile (CLI):
```
enable
configure terminal

// VLAN für Logistik erstellen
vlan 50
 name Logistik
exit

// Ports für VLAN 50 (Logistik) als Access-Ports
interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 50
exit

// Port zum Router (z.B. GigabitEthernet0/1) als Trunk-Port
interface GigabitEthernet0/1
 switchport mode trunk
exit
```

### 3.2 Router-Konfiguration für Inter-VLAN Routing
Der interne Router wird so konfiguriert, dass er als Gateway für alle fünf VLANs dient. Dies geschieht über zwei physische Interfaces, die jeweils mit einem Switch verbunden sind.

#### Befehle am internen Router via Befehlszeile (CLI):
```
enable
configure terminal

// ---  WAN-Verbindung zum ISP-Router an Gi0/0 ---
interface GigabitEthernet0/0
 description ## Verbindung zum ISP Router (WAN) ##
 ip address 172.16.254.1 255.255.255.252
 no shutdown
exit

// --- Konfiguration für den linken Switch (VLAN 10-40) an Gi0/1 ---
interface GigabitEthernet0/1
 description ## Verbindung zu Switch0 (VLAN 10-40) ##
 no shutdown
exit

interface GigabitEthernet0/1.10
 encapsulation dot1q 10
 ip address 10.0.0.1 255.255.255.0
exit

interface GigabitEthernet0/1.20
 encapsulation dot1q 20
 ip address 192.168.10.1 255.255.255.0
exit

interface GigabitEthernet0/1.30
 encapsulation dot1q 30
 ip address 172.16.0.1 255.255.255.0
exit

interface GigabitEthernet0/1.40
 encapsulation dot1q 40
 ip address 192.168.100.1 255.255.255.0
exit

// --- KORREKTUR: Konfiguration für den rechten Switch (VLAN 50) an Gi0/2 ---
interface GigabitEthernet0/2
 description ## Verbindung zu Switch2 (VLAN 50) ##
 no shutdown
exit

interface GigabitEthernet0/2.50
 encapsulation dot1q 50
 ip address 192.168.1.1 255.255.255.0
exit

// --- Default Route bleibt logisch gleich, zeigt aber aus dem neuen WAN-Port ---
ip route 0.0.0.0 0.0.0.0 172.16.254.2

end
copy running-config startup-config

```

**Wichtiger Hinweis**: Der Router kennt nun alle VLANs als direkt verbundene Netze (über die Sub-Interfaces). Er routet automatisch zwischen ihnen, ohne dass zusätzliche statische Routen für die internen VLANs nötig sind.

### 3.3 Funktionalität testen
Damit ich nun sicherstellen kann, ob die Konfigurationen und mit Erfolg und ohne Fehler funktionieren, führe ich ein paar Ping-Tests aus. 

**Ergebnis:** Es funktioniert leider nicht 😞.

## 4. Fazit
Ich habe das Transfernetz gleich anschliessend gewählt, da es die spätere Erweiterung des Netzwerks vereinfacht. Da aktuell keine weiteren Netzerweiterungen geplant sind, würde eine spätere Anbindung sinnlos sein und potenzielle Probleme durch Umstellungen vermeiden.

---

## 5. Eigene Lösungsversuche
Ich habe während der Bearbeitung dieser Aufgabe zahlreiche Ansätze ausprobiert, verschiedene Varianten getestet und alle naheliegenden Fehlerquellen überprüft. Trotz intensiver Fehlersuche und mehrfachen Anpassungen an Switch-, Router- und PC-Konfigurationen, konnte ich keine funktionierende Inter-VLAN-Kommunikation über beide Switches hinweg erreichen. Teilweise funktionierten die einzelnen VLANs lokal, aber die VLAN-übergreifende Verbindung blieb aus. Auch die Anwendung der in Aufgabe N3/8 erfolgreichen Strategie führte hier nicht zum Ziel.

---

# Gesamtes Fazit zum Modul 129
Das Modul 129 hat mir einen tiefen Einblick in die Planung, Einrichtung und Fehlersuche von Subnetzmasken in unterschiedlich grosse Netzwerken vermittelt. Besonders, wie man auch ohne Taschenrechner berechnen kann, wie gross ein Netzwerk ist mithilfe der Binärtabelle. Auch lernte ich, welche Anforderungen welches Netzwerk haben muss, um die gegebene Netzgrösse vom ISP passend zu einem Firmennetz angepasst wird usw. Dennoch war der Teil der theoretischen Prüfung (LB1) noch nicht alles. In den praktischen Projekten (LB2) lernte ich, wie ich dieses neu erlente Wisssen in die Praxis umsetzen kann. Manchmal gab es Rückschläge, aber meistens lief es erfolgreich. Trotz aller Herausforderungen und Rückschläge habe ich viele wichtige Praxiserfahrungen gesammelt, die für zukünftige Netzwerkprojekte und die Fehlersuche im Berufsalltag sehr wertvoll sind. 

---

## Ressourcen:
- [Textdokument mit sämtlichen Kommandos](CISCO_PKT_Kommandos.txt)
- [Tutorial von Luis Lüscher, Kurzfassung](https://bit.ly/3DWf5PT) (ehemaliger Lernender) - 6:37
- [Live-Demo - Calisto 2. Teil](https://bit.ly/3Ca8zEy) (Ausführlich, während einer Demo-Lektion aufgenommen) - 18:36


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

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)



---
