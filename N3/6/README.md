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

# Meine Lösung

## 1. Teilauftrag (Theorie)

Zuerst wird ein Netzwerkplan für die Firma **Global Tech AG** erstellt. Dieser Netzwerkplan besteht aus den folgenden Punkten: 
- Netzgrösse
- Netzadressen
- Grafische Darstellung (mithilfe des [Kreisdiagramms](/N3/6/P3_6_Kreisdiagramm.png))
- Übersicht der IPs mit Binärzahlen der verschiedneen Netzwerke in einer [Excel-Tabelle](/N3/6/P3_6_Netzwerk-Einteilung_Loesung.xlsx)

### 1.1 Netzgrössen

| Netz    | Benötigte Adressen | Gewählte  Netzgrösse |
|---------|--------------------|----------------------|
| Netz I  | 0 PCs + 0 LTs + 0 DR + 2 RT + 2 = 4  |    4  |
| Netz T1 | 0 PCs + 0 LTs + 0 DR + 2 RT + 2 = 4 | 4 |
| Netz T2 | 0 PCs + 0 LTs + 0 DR + 2 RT + 2 = 4 | 4 |
| Netz A  | 25 PCs + 50 LTs + 5 DR + 1 RT + 2 = 83 | 83 |
| Netz B  | 290 PCs + 510 LTs + 20 DR + 1 RT + 2 = 823 | 823 |
| Netz C  | 120 PCs + 200 LTs + 10 DR + 1 RT + 2 = 333 | 333 |

---

> [!NOTE]
> **WICHTIGER HINWEIS:**  
> Die einzelne Zahl "2" steht für Adressen, die nicht vergeben werden (Netzadresse und Broadcastadresse)

---

### 1.2 Netzadressen

| Netz   | Grösse | Netzadresse/Netzmaske (Bit) | Dezimale Schreibweise der Netzmaske | Broadcastadresse |
|--------|-----|-----|-----|-----|
| Netz I |  4  | 135.233.183.252 /30  | 255.255.255.252 | 135.233.183.255 |
| Netz T1 | 4 | 135.233.183.244 /30 | 255.255.255.252 | 135.233.183.247 |
| Netz T2 | 4 | 135.233.183.248 /30 | 255.255.255.252 | 135.233.176.251 |
| Netz A  | 83 | 135.233.182.0 /25 | 255.255.255.128 | 135.233.182.127 |
| Netz B  | 823 | 135.233.176.0 /22 | 255.255.252.0 | 135.233.179.255 |
| Netz C  | 333 | 135.233.180.0 /23 | 255.255.254.0 | 135.233.181.255 |

Ich habe mich für die Transfernetze bewusst dazu entschieden, diese am Ende vom Netzwerk zu platzieren, damit Flexibiltät im Netzwerk entsteht. Sagen wir mal, die entsprechende IT-Firma bekommt neue Mitarbeiter und neue Abteilungen. Da macht es Sinn die Transfernetze am Schluss vom Netzwerk zu packen. 

---

### 1.3 Grafische Darstellung (Kreisdiagramm)
In diesem Abschnitt wird die grafische Darstelung mihilfe eines Kreisdiagramms dargestellt. Dieser Kreis, wie das Netzwerk bildlich konfiguriert ist. 

So sieht das Netzwerk bildlich dargestellt aus: 
![Kreisdiagramm](/N3/6/P3_6_Kreisdiagramm.png) 

**Erklärung**: Das Kreisdiagramm zeigt die Aufteilung des gesamten /21-Adressbereichs auf die einzelnen Subnetze als „Kuchenstücke“:

**Netz B (/22)** belegt das größte Stück des Kreises, da es den meisten Platz im Adressraum braucht.

**Netz C (/23)** folgt direkt danach und nimmt etwa ein Viertel des Kreises ein.

**Netz A (/25)** ist ein kleineres Stück, das nach Netz C kommt.

**Die Transfernetze (/30)** sind als schmale Sektoren am Ende des Kreises platziert.

Ich habe die Transfernetze bewusst ganz ans Ende gelegt, damit bei zukünftigem Wachstum noch genug Platz für neue oder größere Subnetze bleibt.

---

### 1.4 Excel-Tabellen
Die Excel-Tabelle zeigt, wie die Subnetzmasken und IP-Adressen in den jeweiligen Netzwerken aufgeteilt sind. Die ersten und die letzten nutzbaren IPs im jeweiligen Netzwerk (inkl. Transfernetze). Hier befindet sich die Lösungsdatei der Excel-Tabelle: [Excel-Lösung](/N3/6/P3_6_Netzwerk-Einteilung_Loesung.xlsx)

Hier sind noch ein paar Screenshots als Beweis zu sehen sein, im Fall, wenn die Excel-Datei sich nicht öffnen würden. 

![Excel Screenshot](/N3/6/P3_6_Gesamtes_Netzwerk_in_Exceltabelle.png)

---

<br>

### 1.5 Router-Interfaces

| Router | Interfaceadresse      | Interface |
|-------|------------------------|-----------|
| Router A Netz A | 135.233.182.1 /25   | e0/0      |
| Router A Netz I  | 135.233.183.253 /30 | e1/0      |
| Router A Netz T1 | 135.233.183.245 /30 | e2/0      |
| Router B Netz B  | 135.233.176.1 /22   | e0/0      |
| Router B Netz T1 | 135.233.183.246 /30 | e1/0      |
| Router B Netz T2 | 135.233.183.249 /30 | e2/0      |
| Router C Netz C  | 135.233.180.1 /23   | e0/0      |
| Router C Netz T2 | 135.233.183.250 /30 | e1/0      |
| Router ISP Netz I| 135.233.183.254 /30 | e0/0      |

### 1.6 Routingtabelle Router A

| Destination Network (Zielnetz + Netzmaske) | Next Hop (Nächster Router) | Metric (Hop Count) | Interface |
|------------------------------------------|---------------------------|--------------------|-----------|
| 135.233.182.0 /25 (Netz A)                 | --                         | 0                  | e0/0      |
| 135.233.183.252 /30 (Netz I)               | --                         | 0                  | e1/0      |
| 135.233.183.244 /30 (Netz T1)              | --                         | 0                  | e2/0      |
| 135.233.176.0 /22 (Netz B)                | 135.233.183.246            | 1                  | e2/0      |
| 135.233.180.0 /23 (Netz C)                | 135.233.183.246            | 2                  | e2/0      |
| 0.0.0.0 /0 (Default)                      | 135.233.183.254            | --                 | e1/0      |

### 1.7 Routingtabelle Router B

| Destination Network (Zielnetz + Netzmaske) | Next Hop (Nächster Router) | Metric (Hop Count) | Interface |
|------------------------------------------|---------------------------|--------------------|-----------|
| 135.233.176.0 /22 (Netz B)                | --                         | 0                  | e0/0      |
| 135.233.183.244 /30 (Netz T1)              | --                         | 0                  | e1/0      |
| 135.233.183.248 /30 (Netz T2)              | --                         | 0                  | e2/0      |
| 135.233.180.0 /23 (Netz C)                | 135.233.183.250            | 1                  | e2/0      |
| 0.0.0.0 /0 (Default)                      | 135.233.183.245            | --                 | e1/0      |

### 1.8 Routingtabelle Router C

| Destination Network (Zielnetz + Netzmaske) | Next Hop (Nächster Router) | Metric (Hop Count) | Interface |
|------------------------------------------|---------------------------|--------------------|-----------|
| 135.233.180.0 /23 (Netz C)                | --                         | 0                  | e0/0      |
| 135.233.183.248 /30 (Netz T2)              | --                         | 0                  | e1/0      |
| 0.0.0.0 /0 (Default)                      | 135.233.183.249            | --                 | e1/0      |

### 1.9 Routingtabelle Router ISP

| Destination Network (Zielnetz + Netzmaske) | Next Hop (Nächster Router) | Metric (Hop Count) | Interface |
|------------------------------------------|---------------------------|--------------------|-----------|
| 135.233.183.252 /30 (Netz I)               | --                         | 0                  | e0/0      |
| 135.233.182.0 /25 (Netz A)                 | 135.233.183.253            | 1                  | e0/0      |
| 135.233.176.0 /22 (Netz B)                | 135.233.183.253            | 2                  | e0/0      |
| 135.233.180.0 /23 (Netz C)                | 135.233.183.253            | 3                  | e0/0      |
| 0.0.0.0 /0 (Default)                      | 135.233.183.253            | --                 | e0/0      |

**Erklärung der Logik:**

- **Router A** ist der zentrale Router mit Internetanbindung. Er leitet alle unbekannten Ziele (Default-Route) an den ISP weiter (`0.0.0.0/0 via 135.233.183.254`). Zusätzlich weiß Router A explizit, dass Netz B (`135.233.176.0/22`) und Netz C (`135.233.180.0/23`) über Router B (`135.233.183.246`) erreichbar sind.
- **Router B** ist der mittlere Router. Er leitet alle unbekannten Ziele (Default-Route) an Router A weiter (`0.0.0.0/0 via 135.233.183.245`). Für Netz C (`135.233.180.0/23`) gibt es eine explizite Route über Router C (`135.233.183.250`).
- **Router C** ist der Endrouter für Netz C. Er leitet alle unbekannten Ziele (Default-Route) an Router B weiter (`0.0.0.0/0 via 135.233.183.249`). Weitere spezifische Routen sind auf C nicht nötig, da alle anderen Netze über B erreichbar sind.
- **Router ISP** leitet alle unbekannten Ziele (Default-Route) an Router A weiter (`0.0.0.0/0 via 135.233.183.253`). In dieser Simulation sorgt das dafür, dass Rückantworten aus dem "Internet" immer wieder ins interne Netz gelangen.

Mit dieser Konfiguration ist sichergestellt, dass:
- **Alle Router leiten unbekannte Ziele schrittweise nach „oben“ weiter** (C → B → A → ISP).
- **Spezifische statische Routen** sorgen dafür, dass interne Netze gezielt über die richtigen Nachbarn erreicht werden.
- **Die gesamte Kommunikation zwischen den Netzen und zum Internet funktioniert zuverlässig**, weil jeder Router entweder eine spezifische Route oder eine Default-Route für alle möglichen Ziele hat.

---

### 1.10 Endgeräte-Konfiguration

| Gerät | IP-Adresse | Subnetzmaske | Gateway | Subnetz |
| :-- | :-- | :-- | :-- | :-- |
| **Netz I (Internet)** |  |  |  |  |
| Router ISP (e0/0) | 135.233.183.254 | 255.255.255.252 | – | Netz I |
| Router A (e1/0) | 135.233.183.253 | 255.255.255.252 | – | Netz I |
| **Netz A (Hauptsitz)** |  |  |  |  |
| Router A (e0/0) | 135.233.182.1 | 255.255.255.128 | – | Netz A |
| PC-1822 | 135.233.182.2 | 255.255.255.128 | 135.233.182.1 | Netz A |
| LT-1823 | 135.233.182.3 | 255.255.255.128 | 135.233.182.1 | Netz A |
| **Netz B (Tochter US)** |  |  |  |  |
| Router B (e0/0) | 135.233.176.1 | 255.255.252.0 | – | Netz B |
| PC-2 | 135.233.176.2 | 255.255.252.0 | 135.233.176.1 | Netz B |
| LT-1763 | 135.233.176.3 | 255.255.252.0 | 135.233.176.1 | Netz B |
| **Netz C (Tochter EMEA)** |  |  |  |  |
| Router C (e0/0) | 135.233.180.1 | 255.255.254.0 | – | Netz C |
| PC-1802 | 135.233.180.2 | 255.255.254.0 | 135.233.180.1 | Netz C |
| LT-1803 | 135.233.180.3 | 255.255.254.0 | 135.233.180.1 | Netz C |
| **Transfernetz T1** |  |  |  |  |
| Router A (e2/0) | 135.233.183.245 | 255.255.255.252 | – | Transfernetz T1 |
| Router B (e1/0) | 135.233.183.246 | 255.255.255.252 | – | Transfernetz T1 |
| **Transfernetz T2** |  |  |  |  |
| Router B (e2/0) | 135.233.183.249 | 255.255.255.252 | – | Transfernetz T2 |
| Router C (e1/0) | 135.233.183.250 | 255.255.255.252 | – | Transfernetz T2 |


---

## 2. Teilauftrag (Praxis)
Dieser Abschnitt befasst sich mit der Praxis in Aufgabe N3/6. Es handelt sich darum, die theoretischen Elemente aus Kapitel 1 in Cisco Packet Tracer (Simulationssoftware für Netzwerke) umzusetzen. So kann ich herausfinden, ob das Netzwerk erfolgreich funktioniert und umgesetzt werden kann oder nicht und wo ich welche Fehler machte. 

### 2.1 IP-Adressen und Gateway an Clients konfigurieren
Als erstes konfiguriere ich wie immer die Geräte mit den passenden IP-Adressen zu ihren Netzwerken (Siehe Endgeräte-Konfiguration ab Abschnitt 1.10). 

**Kabelverbindung fehlt im Netzwerk**
![Konfiguration fehlt](/N3/6/P3_6_01_Kabel_fehlen.png)


**Kabel verbunden und Geräten die richtige IPs zugeteilt**
![Konfiguration fehlt](/N3/6/P3_6_02_Geräte_konfiguriert.png)

Nachdem alle Geräte im Cisco Packet Tracer ihre IPs und Gateways konfiguriert haben, muss ich nur noch die Schrittstellen an den Routern konfigurieren, damit der Gateway z.B. dem von Netz A oder B vom jeweiligen Gerät im entsprechenden Netz übereinstimmt. 

---

#### 2.1.1 Warum funktioniert das Netzwerk noch nicht?
Das Netzwerk funktioniert noch nicht, weil die IPs zu den Transfernetzen und Routingtabellen noch nicht fürs Netzwerk konfiguriert wurden. 

---

### 2.2 Transfernetze einrichten
Damit dann jedes Netzwerk von jedem Gerät erreichbar ist, müssen die Transfernetze konfiguriert werden. Ein Transfernetz (im Kontext zu Routing) ist ein kleines Netzwerksegment, oft in /30 subnettiert, welches ausschliesslich zur Verbindung zwischen zwei verschiedenen Routern dient. 

Das führt dazu, dass das Routing zwischen verschiedenen Netzwerken ermöglicht wird. 

Ich gab den Routern in diesem Netzwerk die folgenden IPs: 
**Transfernetz zwischen Router A und ISP (Netz I)**:
- Router A: 135.233.183.253 /30
- ISP: 135.233.183.254 /30

**Transfernetz zwischen Router A und Router B (Transfernetz T1)**:
- Router A: 135.233.183.245 /30
- Router B: 135.233.183.246 /30

**Transfernetz zwischen Router B und Router C (Transfernetz T2)**:
- Router B: 135.233.183.249 /30
- Router C: 135.233.183.250 /30

Diese Konfiguration stellt sicher, dass alle Router über dedizierte Punkt-zu-Punkt-Verbindungen miteinander verbunden sind und das Routing zwischen den einzelnen Standorten sowie zum Internet funktioniert.

![Transfernetze konfiguriert](/N3/6/P3_6_03_Transfernetze_konfiguriert.png)

🚨 Die Symbole neben den Routern leuchten nun grün auf. Das heisst aber noch lange nicht, dass die Verbindungen zwischen den Netzwerken funktioniert. 

---

## 2.3 Routingtabelle konfigurieren

Damit die übergreifende Verbindung zwischen den Netzwerken funktionieren kann, müssen die Routingtabellen noch konfiguriert werden.

Hier ist ein Screenshot der Konfiguration bei allen 4 Routern:  
![Routingtabelle für dieses Netzwerk richtig konfiguriert](/N3/6/P3_6_04_Routingtabelle_richtige)

---

### 2.3.1 Erklärung Konfiguration Router A (Hauptsitz)

**Statische Routen:**
- `135.233.176.0/22 via 135.233.183.246`  
  *Netz B (US-Tochter) wird über Router B (IP: 135.233.183.246) erreicht.*
- `135.233.180.0/23 via 135.233.183.246`  
  *Netz C (EMEA-Tochter) wird ebenfalls über Router B weitergeleitet (2 Hops).*

**Default-Route:**
- `0.0.0.0/0 via 135.233.183.254`  
  *Alle unbekannten Ziele (z.B. Internet) werden an den ISP-Router gesendet.*

**Warum funktioniert das?**  
Router A kennt alle Wege:
- Netz A direkt (`e0/0`)
- Netz B und C über Router B (`e2/0`)
- Internet über ISP (`e1/0`)

---

### 2.3.2 Erklärung Konfiguration Router B (US-Tochter)

**Statische Routen:**
- `135.233.182.0/25 via 135.233.183.245`  
  *Netz A (Hauptsitz) wird über Router A (IP: 135.233.183.245) erreicht.*
- `135.233.180.0/23 via 135.233.183.250`  
  *Netz C (EMEA-Tochter) wird über Router C (IP: 135.233.183.250) erreicht.*

**Default-Route:**
- `0.0.0.0/0 via 135.233.183.245`  
  *Alles Unbekannte wird an Router A weitergeleitet (z.B. Internet-Zugriff).*

**Warum funktioniert das?**  
Router B ist der zentrale Vermittler:
- Netz B direkt (`e0/0`)
- Netz A über Router A (`e1/0`)
- Netz C über Router C (`e2/0`)

---

### 2.3.3 Erklärung Konfiguration Router C (EMEA-Tochter)

**Default-Route:**
- `0.0.0.0/0 via 135.233.183.249`  
  *Alles Unbekannte wird an Router B (IP: 135.233.183.249) gesendet.*

**Warum funktioniert das?**  
Router C leitet alle Anfragen weiter:
- Netz C direkt (`e0/0`)
- Netz A, B und Internet über Router B (`e1/0`)

---

### 2.3.4 Erklärung Konfiguration Router ISP

**Statische Routen:**
- `135.233.182.0/25 via 135.233.183.253`
- `135.233.176.0/22 via 135.233.183.253`
- `135.233.180.0/23 via 135.233.183.253`  
  *Alle internen Netze werden über Router A (IP: 135.233.183.253) erreicht.*

**Warum funktioniert das?**  
Der ISP-Router leitet Antwortpakete aus dem "Internet" korrekt zurück ins interne Netz.

Somit wäre der letzte Schritt der Konfigurationen durchgeführt worden, bevor es dann zum Ping-Test rübergeht. 

---

### 2.4 Ping-Test
Zum Abschluss mache ich noch einen Ping-Test. So kann ich überprüfen, ob die Geräte Zugriff zum ISP-Router haben (Also ins Internet kommen). Hier ist ein Screenshot, der den Beweis zeigt, dass das Netzwerk funktioniert. 

![Erfolgreicher Ping-Test absolviert](/N3/6/P3_6_05_Erfolgreicher_Ping-Test.png)

Bei allen Netzen (Jeweils Geräte aus Netz A, B und C) können nicht nur ins Internet, sondern können auch Netzwerkübergreifen sich anpingen. 

---

> [!NOTE]
> **WICHTIGER HINWEIS:**  
> Ich sparte mir die Mühe Screenshots für jede einzelne Konfiguration einzupacken. Denn die relevanten Informationen stehen eigentlich schon im Theorieabschnitt  

---

## 3. Aufgetretene Fehler
Bei der Durchführung dieses Auftrags ist mir ein Fehler passiert, der verhinderte, dass das Netzwerk läuft. Hier ist ein Screenshot: 

![Falsche Konfiguration für Routingtabelle](/N3/6/P3_6_06_Routingtabelle_falsche_Konfiguration.png)

**Erklärung**: Bei **Router A** fehlte eine entscheidende Routing-Information:
Die Route zum Netz C war nicht eingetragen.

Das lässt sich gut mit einer Autobahn-Analogie erklären:
Wenn Fahrzeuge von St. Gallen nach Zürich fahren wollen, müssen sie zunächst wissen, wie sie nach Winterthur gelangen, bevor sie weiter nach Zürich fahren können.
Genauso benötigt Router A eine klare Anweisung, wie er Pakete zum Netz C weiterleiten soll.

Ohne diese Information weiß Router A nicht, welchen Weg es nehmen soll, um das Zielnetz C zu erreichen. Dadurch wird die Kommunikation zwischen den Netzwerken unterbrochen.

**Lösung**:
Durch das Hinzufügen der fehlenden Route in der Routingtabelle von Router A konnte das Problem behoben und das Netzwerk wieder ordnungsgemäß in Betrieb genommen werden.

---

## 4. Formative Fragen

#### 1. Wieviele freie IP-Adressen gibt es in der Abteilung **Einkauf**?
Im Netz C (EMEA), das auch als „Einkauf“ genutzt wird, sind insgesamt 512 Adressen im /23-Subnetz reserviert. Davon werden 330 Adressen benötigt (siehe Tabelle). Das bedeutet, es bleiben 182 IP-Adressen frei, die für zukünftige Geräte oder Nutzer verwendet werden können. 

#### 2. Ist ein mögliches Wachstum der Firma berücksichtigt?
Ja, das mögliche Wachstum ist berücksichtigt. Die Subnetze wurden bewusst großzügig gewählt, sodass in allen Abteilungen noch freie IP-Adressen zur Verfügung stehen. Besonders Netz B und Netz C haben ausreichend Reserve für neue Geräte oder ganze Teams. Außerdem wurden die Transfernetze ans Ende des Adressbereichs gelegt, damit die Hauptnetze flexibel erweitert werden können, falls die Firma wächst oder neue Standorte dazukommen.

#### 3. Ist das Netzwerk-Design sinnvoll?
Das Netzwerk-Design ist sinnvoll und übersichtlich aufgebaut. Die Aufteilung in große, mittelgroße und kleine Subnetze entspricht dem tatsächlichen Bedarf der Abteilungen. Die Transfernetze sind klar abgegrenzt und die Routingtabellen sorgen dafür, dass alle Netze miteinander und mit dem Internet kommunizieren können. Die Struktur ist flexibel und lässt sich bei Bedarf leicht anpassen.

#### 4. Gibt es Verbesserungsvorschläge bzgl. Netzwerk-Design?
Ein Verbesserungsvorschlag wäre, noch mehr Redundanz und Ausfallsicherheit einzuplanen, zum Beispiel durch eine zweite Internetanbindung oder zusätzliche Transfernetze für Failover. Außerdem könnten VLANs oder zusätzliche Sicherheitsmaßnahmen (wie Access Control Lists) für noch mehr Segmentierung und Schutz sorgen. Ein regelmäßiges Monitoring der Auslastung hilft, Engpässe frühzeitig zu erkennen.

#### 5. Welche zusätzlichen Informationen wären nützlich, um für dieses Netzwerk-Design einen Optimierungsvorschlag auszuarbeiten?
Empfehlenswert wären:
- Den konkreten Bandbreitenanforderungen der einzelnen Standorte und Anwendungen
- geplanten neuen Abteilungen oder Standorten
- Sicherheitsanforderungen und Compliance-Vorgaben

---

## 5. Fazit
Bei Aufgabe N3/6 habe ich gezeigt, wie ein komplexes Firmennetzwerk mit mehreren Standorten, unterschiedlichen Subnetzgrössen und mehreren Routern geplant und mit statischem Routing erfolgreich umgesetzt werden kann. 

Durch die richtige Vergabe der IP-Adressen, das Einrichten der Transfernetze und die etwas komplexere Konfiguration der Routingtabellen ist eine stabile Kommunikation zwischen allen Netzwern und zum Internet möglich.

Fehler im Routing konnten durch gezielte Analyse schnell erkannt und gelöst werden. 
Die Aufgabe hat mein Verständnis für Subnetting, Routing, Transfernetze und Netzwerkanalyse weiter gestärkt. Nun komme ich mit diesem Theme viel besser klar. 


### Abgabe:
- Dokumentation mit allen Angaben zum Netzwerk
- Live-Demo bei der LP - Doku und CISCO PT (10’)
- Excel-Sheet mit den Daten: [Excel-Lösung](/N3/6/P3_6_Netzwerk-Einteilung_Loesung.xlsx)
- Cisco Packet Tracer Lösungsdatei: [Lösung](/N3/6/Loesung.pkt)

---

### Ressourcen:
- [Lösungen zu einer ählichen Aufgabe, die im Unterricht durchgeführt wurde](../5/P3_5_uebung_a.pdf)
- [Tutorial "Routing Teil 2 (Statisches Routing)](https://web.microsoftstream.com/video/0d47cf40-6a8a-4539-a7b4-b0cfeeac51ce?list=studio) (Statisches Routing auf CISCO Packet Tracer erklärt) - 8:55

---

> [!NOTE]
> **WICHTIGER HINWEIS:**  
> Dies ist nicht die finale Version der Dokumentation. Ich bin derzeit noch mit den Vorbereitungen beschäftigt.

---

> [⇧ **Zurück zu N3** (Expert)](N3/)

---

> [⇧ **Zurück zur Hauptseite**](https://gitlab.com/christoph.haas07/m129-lb2/)


---