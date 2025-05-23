# Fehlersuche im Netzwerk (mit Filius)

## Aufgabenstellung 3.3

## Situation

Drei Subnetze im /24er Bereich werden mit zwei Routern getrennt. Leider funktioniert es nicht so wie es sollte.

Das Netzwerklayout sieht wie folgt aus

![Netzwerkplan](netzwerkplan_800.png)

### Auftrag

-   Sie gehen strukturiert vor, um die **Fehler zu finden** und zu
    **korrigieren**.
-   Ihre ausgeführten Schritte für die **Fehlersuche** halten Sie in Ihrer **Dokumentation** fest.
-   Zusätzlich halten Sie die **gefundenen Fehler und deren Behebung** in der separaten Tabelle fest.
- Nachdem Sie alles korrekt konfiguriert und erfolgreich getestet haben, zegen Sie Ihre finale Version dem Coach/Lehrer (Live-Demo).


### Vorlage Filius-File
- [Use Case Troubleshooting](/N3/3/Vorlage/01_bigmess.fls) - downloaden und bearbeiten.


# Meine Lösung

Dieser Abschnitt der Dokumentation beschreibt die identifizierten Fehler im Netzwerk sowie die durchgeführten Korrekturen, um die Funktionalität wiederherzustellen.  
Die Lösungsdatei befindet sich im Lösungsordner und hat das "Loesung" am Ende des Dateinamens.

---

## 1. Übersicht: Fehler, Korrekturen & Screenshots
In diesem Abschnitt erkläre ich, welche Fehler es zu dieser Filius-Aufgabe gab, wie ich diese korrigierte und die entsprechenden Screenshots dazu. 

| **Device / Komponente** | **Fehlerbeschreibung**                                      | **Korrektur**                                         | **Screenshot Fehler** | **Screenshot Korrektur / Test** |
|-------------------------|------------------------------------------------------------ |-------------------------------------------------------|-----------------------|----------------------------------|
| Laptop 192.168.0.10     | Falsche Subnetzmaske (255.0.0.0), Gateway nicht angegeben   | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.0.1 gesetzt | ![Screenshot von Fehler 1](/N3/3/P3_3_Fehler-1.png)         | ![Korrektur von Fehler 1](/N3/3/P3_3_Fehler-1_Korrektur.png) |
| Laptop 192.168.0.20     | Falsche Subnetzmaske (255.255.0.0), Gateway nicht angegeben | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.0.1 gesetzt | ![Screenshot von Fehler 2](/N3/3/P3_3_Fehler-2.png)         | ![Korrektur von Fehler 2](/N3/3/P3_3_Fehler-2_Korrektur.png) |
| Laptop 192.168.1.10     | Gateway nicht angegeben                                     | Gateway auf 192.168.1.1 gesetzt                      | ![Screenshot von Fehler 3](/N3/3/P3_3_Fehler-5.png)                       | ![Korrektur von Fehler 3](/N3/3/P3_3_Fehler-5_Korrektur.png)         |
| Laptop 192.168.2.10     | Falsche Subnetzmaske (255.255.0.0), Gateway nicht angegeben | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.2.1 gesetzt | ![Screenshot von Fehler 4](/N3/3/P3_3_Fehler-8.png)         | ![Korrektur von Fehler 4](/N3/3/P3_3_Fehler-8-Korrektur.png)         |
| Laptop 192.168.2.20     | Falsche Subnetzmaske (255.0.0.0), Gateway nicht angegeben   | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.2.1 gesetzt | ![Screenshot von Fehler 5](/N3/3/P3_3_Fehler-9.png)         | ![Korrektur von Fehler 5](/N3/3/P3_3_Fehler-9_Korrektur.png)                                   |
| Router 1                | Nicht konfiguriert, keine IP-Adresse, Schnittstellen auf 0.0.0.0 | Router-IP auf 192.168.0.1 gesetzt, Schnittstelle 1: 192.168.0.1/24, Schnittstelle 2: 192.168.1.1/24 | ![Screenshot von Fehler 6](/N3/3/P3_3_Fehler-3.png)              | ![Korrektur von Fehler 6](/N3/3/P3_3_Fehler-3_Korrektur.png)                      |
| Router 2                | Nicht konfiguriert, falsche Schnittstellen-IPs (1.1.1.1 und 192.168.0.0) | Router-IP auf 192.168.2.1 gesetzt, Schnittstelle 1: 192.168.1.254/24, Schnittstelle 2: 192.168.2.1/24 | ![Screenshot von Fehler 7](/N3/3/P3_3_Fehler-6.png)     | ![Korrektur von Fehler 7](/N3/3/P3_3_Fehler-6_Korrektur.png)                    |
| Router 1 Routing        | Routingtabelle nicht konfiguriert                           | Statische Route zum Subnetz 192.168.2.0/24 über 192.168.1.254 eingerichtet | ![Screenshot von Fehler 8](/N3/3/P3_3_Fehler-4.png)             | ![Korrektur von Fehler 8](/N3/3/P3_3_Fehler-4_Korrektur.png)                         |
| Router 2 Routing        | Routingtabelle nicht konfiguriert                           | Statische Route zum Subnetz 192.168.0.0/24 über 192.168.1.1 eingerichtet   | ![Screenshot von Fehler 9](/N3/3/P3_3_Fehler-7.png)             | ![Korrektur von Fehler 9](/N3/3/P3_3_Fehler-7_Korrektur.png)                        |

---

## 2. Fehlersuche Journal
Im Abschnitt "Fehlersuche Journal" schreibe ich auf, welche Fehler ich gefunden habe, wie ich sie korrigiert habe und füge Screenshots hinzu. Der Abschnitt hier ist anders als der in Abschnitt 1. Hier schreibe ich alles noch einmal auf. Danach gebe ich alles als "Final" ab.

| **Gerät / Auftrag**     | **Test / Schritt**                          | **Beobachtung / Korrektur**                                             | **Screenshot** |
|-------------------------|---------------------------------------------|-------------------------------------------------------------------------|----------------|
| Laptop 192.168.0.10     | IP-Konfiguration überprüft                  | Subnetzmaske falsch (255.0.0.0), Gateway fehlt                          | ![Screenshot von Fehler 1](/N3/3/P3_3_Fehler-1.png)               |
|                         | Konfiguration korrigiert                    | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.0.1 gesetzt      | ![Korrektur von Fehler 1](/N3/3/P3_3_Fehler-1_Korrektur.png)               |
| Laptop 192.168.0.20     | IP-Konfiguration überprüft                  | Subnetzmaske falsch (255.255.0.0), Gateway fehlt                        | ![Screenshot von Fehler 2](/N3/3/P3_3_Fehler-2.png)               |
|                         | Konfiguration korrigiert                    | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.0.1 gesetzt      | ![Korrektur von Fehler 2](/N3/3/P3_3_Fehler-2_Korrektur.png)               |
| Laptop 192.168.1.10     | IP-Konfiguration überprüft                  | Gateway fehlt                                                           | ![Screenshot von Fehler 3](/N3/3/P3_3_Fehler-5.png)               |
|                         | Konfiguration korrigiert                    | Gateway auf 192.168.1.1 gesetzt                                         | ![Korrektur von Fehler 3](/N3/3/P3_3_Fehler-5_Korrektur.png)               |
| Laptop 192.168.2.10     | IP-Konfiguration überprüft                  | Subnetzmaske falsch (255.255.0.0), Gateway fehlt                        | ![Screenshot von Fehler 4](/N3/3/P3_3_Fehler-8.png)               |
|                         | Konfiguration korrigiert                    | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.2.1 gesetzt      | ![Korrektur von Fehler 4](/N3/3/P3_3_Fehler-8-Korrektur.png)               |
| Laptop 192.168.2.20     | IP-Konfiguration überprüft                  | Subnetzmaske falsch (255.0.0.0), Gateway fehlt                          | ![Screenshot von Fehler 5](/N3/3/P3_3_Fehler-9.png)               |
|                         | Konfiguration korrigiert                    | Subnetzmaske auf 255.255.255.0 und Gateway auf 192.168.2.1 gesetzt      | ![Korrektur von Fehler 5](/N3/3/P3_3_Fehler-9_Korrektur.png)               |
| Router 1                | Router-Konfiguration überprüft              | Router nicht konfiguriert, keine IP-Adresse, Schnittstellen auf 0.0.0.0 | ![Screenshot von Fehler 6](/N3/3/P3_3_Fehler-3.png)               |
|                         | Router konfiguriert                         | Router-IP auf 192.168.0.1 gesetzt, Schnittstelle 1: 192.168.0.1/24, Schnittstelle 2: 192.168.1.1/24 | ![Korrektur von Fehler 6](/N3/3/P3_3_Fehler-3_Korrektur.png)               |
| Router 2                | Router-Konfiguration überprüft              | Router nicht konfiguriert, falsche Schnittstellen-IPs (1.1.1.1 und 192.168.0.0) | ![Screenshot von Fehler 7](/N3/3/P3_3_Fehler-6.png)               |
|                         | Router konfiguriert                         | Router-IP auf 192.168.2.1 gesetzt, Schnittstelle 1: 192.168.1.254/24, Schnittstelle 2: 192.168.2.1/24 | ![Korrektur von Fehler 7](/N3/3/P3_3_Fehler-6_Korrektur.png)               |
| Router 1 Routing        | Routingtabelle überprüft                    | Keine Routing-Einträge vorhanden                                        | ![Screenshot von Fehler 8](/N3/3/P3_3_Fehler-4.png)               |
|                         | Statische Route eingerichtet                | Route zum Netz 192.168.2.0/24 über Next-Hop 192.168.1.254               | ![Korrektur von Fehler 8](/N3/3/P3_3_Fehler-4_Korrektur.png)               |
| Router 2 Routing        | Routingtabelle überprüft                    | Keine Routing-Einträge vorhanden                                        | ![Screenshot von Fehler 9](/N3/3/P3_3_Fehler-7.png)               |
|                         | Statische Route eingerichtet                | Route zum Netz 192.168.0.0/24 über Next-Hop 192.168.1.1                 | ![Korrektur von Fehler 9](/N3/3/P3_3_Fehler-7_Korrektur.png)               |
| Gesamtnetzwerk          | Ping-Test nach allen Korrekturen            | Notebooks können subnetzübergreifend kommunizieren                      | ![Erfolgreicher Ping-Test vom Netzwerk](/N3/3/P3_3_Erfolgreicher-Ping-Test.png)               |

---

## 3. Gerätekonfiguration
Um die Netzwerkkonfigurationen von den Geräten in diesem Netzwerk genauer zu verstehen, gibt es diese übersichtliche Liste: 

| Netzwerk   | Gerät         | Port      | IP-Adresse      | Subnetzmaske      | Gateway        |
|------------|--------------|-----------|-----------------|-------------------|---------------|
| Netzwerk 1 | Laptop 1     | -         | 192.168.0.10    | 255.255.255.0     | 192.168.0.1   |
| Netzwerk 1 | Laptop 2     | -         | 192.168.0.20    | 255.255.255.0     | 192.168.0.1   |
| Netzwerk 1 | Router 1     | Allgemein | 192.168.0.1     | -                 | -             |
| Netzwerk 1 | Router 1     | Port2     | 192.168.0.1     | 255.255.255.0     | -             |
| Netzwerk 1 | Router 1     | Port3     | 192.168.1.1     | 255.255.255.0     | -             |
| Netzwerk 2 | Laptop 1     | -         | 192.168.1.10    | 255.255.255.0     | 192.168.1.1   |
| Netzwerk 2 | Router 2     | Allgemein | 192.168.2.1     | -                 | -             |
| Netzwerk 2 | Router 2     | Port2     | 192.168.1.254   | 255.255.255.0     | -             |
| Netzwerk 2 | Router 2     | Port3     | 192.168.2.1     | 255.255.255.0     | -             |
| Netzwerk 3 | Laptop 1     | -         | 192.168.2.10    | 255.255.255.0     | 192.168.2.1   |
| Netzwerk 3 | Laptop 2     | -         | 192.168.2.20    | 255.255.255.0     | 192.168.2.1   |


**Warum funktioniert dieses Netzwerk?**: Durch die saubere Trennung der IP-Bereiche, die richtige Vergabe der Gateways und die Verbindung der Netzwerke über Router ist eine fehlerfreie Kommunikation sowohl innerhalb als auch zwischen den Netzwerken gewährleistet.

Somit sollte nun die Konfiguration der Geräte auf dieser Tabelle übersichtlicher sein.

---

## 4. Erklärung Routingtabelle

### 4.1 Was ist eine Routingtabelle?
Routingtabellen werden dazu verwendet, um zu bestimmen, wohin die Datenpakete im Netzwerk weitergeleitet werden, die über ein IP-Netzwerk übertragen werden. Die Routingtabelle dient als Adresszuordnung für Netzwerke. Sie speichert, woher (Quelle) die Datenpakete versendet werden und an wo (Ziel) diese versendet werden. 

### 4.2 Wie funktioniert eine Routingtabelle?
Die Routingtabelle funktionert so: Jedes Mal, wennn ein Paket über den Router an einen Host in einem anderen Netzwerk weitergeleitet wird, konsultiert der Router die Routing-Tabelle, um die IP-Adresse des Zielrechners und den besten Weg dorthin zu finden. Das Paket wird dann an einen benachbarten Router oder den nächsten in der entsprechenden Tabelle aufgeführten **Hop** weitergeleitet, bis es seine finale Endstation. 

### 4.3. Arten von Routingtabellen
Es gibt 2 Hauptarten von Routingtabellen, die sich in ihrer Funktionsweise unterscheiden: 
- **Statische Routen**: Die Einträge werden manuell konfiguriet und bleiben undverändert. Es sei denn, ein Systemadiministrator passt diese an. Diese Methode wird häufig in kleineren Netzwerken oder in Umgebungen mit vorhersehbarem verkehr eingesetzt. 
- **Dynamische Routingtabelle**: Hier nutzen Router Routing-Protokolle (wie RIP, OSPF oder BGP), um Routen automatisch zu berechnen und bei Änderungen im Netzwerk zu aktualisieren. Diese Methode wird oft in grossen und komplexen Netzwerken verwendet, da diese Technologien flexibler bei der Umsetzung sind. 

---

## 5. Fazit
Alle Fehler in Aufgabe N3/3 konnten nun erfolgreich gefunden und behoben werden. Die häufigsten Problemen waren die fehlenden Gateway-Einstellungen bei den Laptops, sowie die fehlkonfigurierte Routing-Infrastruktur (damit ist die Routingtabelle gemeint). Nach der Korrektur der Laptop-Konfigurationen, der Routing-Interfaces und dem einrichten vom statischem Routing, funktioniert das Netzwerk einwandfrei. 
Das Netzwerk in Aufgabe N3/3 besteht aus 3 Subnetzen (192.168.0.0/24, 192.168.1.0/24 und 192.168.2.0/24), die über zwei Router verbunden sind. Die korrekte Konfigurationen der Routingtabelle sorgen dafür, dass alle 3 Subnetze miteinander verbunden sind und ohne grosse Mühe miteinander kommunizieren können. 

---

## 6. Anhang

- Filius-Lösungsdatei:  
  - [Filius-Lösung](/N3/3/Lösung/01_bigmess_Loesung.fls)

- Screenshots der Konfiguration und Ping-Tests (siehe oben)



<br>


---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)

---
