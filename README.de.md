[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)
[![de](https://img.shields.io/badge/lang-de-blue.svg)](README.de.md)

# ハッカー (Hakkā) – Einführung in SMT-Löten und Mikrocontroller-Programmierung

![board front](docs/images/hakkaa_top.png)
![board back](docs/images/hakkaa_bottom_unpobulated.png)

## Was ist das Hakkaa Board?

Das **Hakkaa Board** ist ein kleines **Persistence-of-Vision-(POV)-Hardware-Kit**, das als
Einführung in das **SMT-Löten** und die **Programmierung von Mikrocontrollern** entwickelt wurde.

**Beim schnellen Bewegen des Boards** werden die LEDs sehr schnell ein- und ausgeschaltet.
Durch die Trägheit des menschlichen Auges und den Nachbildeffekt
entstehen scheinbar frei schwebende Texte oder Bilder.

Im Zentrum des Boards befindet sich ein leistungsfähiger **ESP32-C3** Mikrocontroller
mit **RISC-V-Architektur**, integriertem **WiFi** und **Bluetooth**.

## Eigenschaften

- ESP32-C3 Mikrocontroller (RISC-V)
- WiFi und Bluetooth
- 8 LEDs
- Shake-Sensor
- Taster
- Batteriebetrieb (3 × AAA)
- USB-C-Anschluss zum Programmieren

## Was kann man damit machen?

- POV-Texte und Grafiken darstellen
- SMT-Löten praxisnah erlernen
- Eigene Animationen und Lichteffekte programmieren
- Experimente mit Bewegungssensoren durchführen
- Funkprojekte mit WiFi oder Bluetooth umsetzen

## Board bestellen / herstellen

Die Produktionsdaten (Gerber-Dateien) befinden sich im folgenden Ordner:

➡️ [`/production`](production)

Dort liegt eine ZIP-Datei mit allen benötigten Gerber-Dateien.
Diese ZIP-Datei kann **direkt bei einem Leiterplattenhersteller**
(z. B. OSH Park, JLCPCB, PCBWay, Aisler)
hochgeladen werden, um die Platine fertigen zu lassen.


## Lizenz

### Hardware (PCB)

Lizenziert unter der **CERN Open Hardware Licence – Weakly Reciprocal (CERN-OHL-W) v2.0**.

- Lizenztext: https://cern-ohl.web.cern.ch/
- SPDX-Identifier: CERN-OHL-W-2.0

Diese Lizenz gilt für alle Leiterplattendesigns, Schaltpläne, Layouts und Produktionsdaten.

---

### Dokumentation & Grafiken

Lizenziert unter der **Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-SA 4.0)** Lizenz.

Eine Kopie dieser Lizenz ist verfügbar unter:  
https://creativecommons.org/licenses/by-sa/4.0/

Diese Lizenz gilt für alle Dokumentationen, Bilder, Grafiken und Texte, sofern nicht anders angegeben.

---

## Mitwirkung (Contribution)

Sofern nicht ausdrücklich anders angegeben, werden alle Beiträge,
die bewusst zur Aufnahme in dieses Projekt eingereicht werden,
unter denselben Lizenzbedingungen veröffentlicht wie der jeweilige Projektteil:

- **Hardware-Beiträge** unter CERN-OHL-W v2.0  
- **Dokumentation und Grafiken** unter CC BY-SA 4.0  

ohne zusätzliche Bedingungen oder Einschränkungen.

