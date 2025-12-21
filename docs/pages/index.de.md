[![en](https://img.shields.io/badge/lang-en-blue.svg)](index.md)
[![de](https://img.shields.io/badge/lang-de-blue.svg)](index.de.md)

# Hakkā Board – Montageanleitung

## Über das Board

Das **Hakkā Board** ist ein **Persistence-of-Vision-(POV)-Bausatz**, der auf einem leistungsfähigen
**ESP32-C3** Mikrocontroller (RISC-V-Architektur) mit integriertem **WLAN** und **Bluetooth** basiert.
Es verfügt über 8 LEDs sowie einen Erschütterungs- bzw. Neigungssensor.

**Während das Board bewegt wird**, werden die LEDs extrem schnell ein- und ausgeschaltet.
Durch die Trägheit des menschlichen Auges und den Nachbildeffekt entstehen dabei scheinbar
frei schwebende Texte oder Bilder.

Das Board kann jedoch noch viel mehr – wir sind gespannt, was ihr damit umsetzen werdet.

---

## Hinweise zum SMD-Löten

SMD-Löten ist nicht wesentlich schwieriger als das Löten von bedrahteten Bauteilen.
Dies gilt insbesondere dann, wenn die Bauteile – wie beim Hakkā Board – nicht sehr klein sind.

Eine kurze SMD-Lötanleitung mit den wichtigsten Punkten ist direkt auf der Leiterplatte aufgedruckt.
Wenn du noch nie gelötet hast oder unsicher bist, empfiehlt es sich, vorab ein SMD-Löt-Tutorial
im Internet anzuschauen.

---

## Empfohlene Löt-Reihenfolge

### 1. C1 – 100 nF  
**Abblockkondensator**  
Stabilisiert die Versorgungsspannung und dient als kurzfristige Energiequelle bei
kurzzeitig hohem Strombedarf.

![C1](assets/C1.png)

---

### 2. C2 – 47 µF  
**Abblockkondensator**  
Stabilisiert die Versorgungsspannung und dient als kurzfristige Energiequelle bei
kurzzeitig hohem Strombedarf.

![C2](assets/C2.png)

---

### 3. R1 – R8 – 1 kΩ  
**Vorwiderstände für LEDs**  
Begrenzen den Strom durch die LEDs und bestimmen deren Helligkeit.

![R1-R8](assets/R1R8.png)

---

### 4. D1 – D8 – LEDs  

**Leuchtdioden (LEDs)** sind Halbleiterbauelemente, die Licht emittieren, wenn Strom durch sie fließt.

Wie alle Dioden lassen LEDs den Strom nur in eine Richtung fließen und müssen daher mit der
korrekten Polarität eingebaut werden.

![LED Polarity](assets/polarity.png)

Auf der Leiterplatte ist eine weiße Markierung aufgedruckt, die anzeigt, wo sich die größere
Metallfläche der LED befinden muss. Auf diesem Board werden die LEDs **kopfüber** montiert,
was das Löten etwas anspruchsvoller macht.

Dabei entsteht ein kleiner Abstand zwischen Leiterplattenpad und LED-Anschlussfläche,
der mit ausreichend Lötzinn überbrückt werden muss. Achte darauf, die LED nicht zu stark zu
erhitzen, da das Gehäuse schmelzen und die LED beschädigt werden kann.

Aus diesem Grund liegen dem Bausatz zwei Ersatz-LEDs bei.

![LED1–LED8](assets/LED1LED8.png)

---

### 5. U1 – ESP32-C3  
**Mikrocontroller-Modul**

Ein kompaktes Modul, das Prozessor und Speicher enthält und das gesamte Board steuert.

⚠️ Der **USB-C-Anschluss muss nach außen zeigen**.

![U1](assets/U1.png)

---

### 6. U2 – Erschütterungssensor  

Funktioniert wie ein Schalter, der durch seitliche Bewegung ausgelöst wird.

Ein im Mikrocontroller integrierter Pull-up-Widerstand sorgt dafür, dass der mit dem Sensor
verbundene Eingangspin ein definiertes Signalniveau hat. Dadurch werden Störeinflüsse unterdrückt.
Der Pull-up-Widerstand muss in der Software aktiviert werden.

![U2](assets/U2.png)

---

### 7. SW – Taster  

Ein mechanischer Schalter, der den Stromkreis so lange schließt, wie er gedrückt wird.

Auch hier sorgt ein interner Pull-up-Widerstand des Mikrocontrollers für ein definiertes
Signalniveau am Eingangspin. Dieser Pull-up-Widerstand muss ebenfalls in der Software aktiviert werden.

![SW](assets/SW.png)

---

### 8. BT1 – Batteriehalter  

Nimmt **drei AAA-Batterien** auf, die in Reihe geschaltet sind.
Jede Batterie liefert 1,5 V, was zu einer Gesamtversorgungsspannung von **4,5 V** führt.

Kürze die Kabel mit einem Seitenschneider auf die passende Länge und verlöte sie anschließend.
Es ist hilfreich, die abisolierten Kabelenden vorher zu verzinnen. Achte beim Löten unbedingt
auf die richtige Polarität: Das rote Kabel ist der Pluspol, das schwarze Kabel der Minuspol.

Nachdem die Kabel korrekt verlötet sind, sollte der Batteriehalter mit doppelseitigem Klebeband
auf der Leiterplatte befestigt werden.

⚠️ **Wichtig:**  
Wird das Mikrocontroller-Board über USB mit Strom versorgt, muss **mindestens eine Batterie entfernt**
werden. Andernfalls können sich die Batterien stark erhitzen, auslaufen oder sogar explodieren.

![BT](assets/BT.png)

---

## Inbetriebnahme des Boards

Herzlichen Glückwunsch! Du hast das Hakkā Board erfolgreich zusammengebaut.

Bevor du das Board mit einem Computer verbindest, solltest du die gesamte Leiterplatte noch einmal
sorgfältig überprüfen. Kontrolliere, ob alle Bauteile korrekt verlötet sind und ob es weder zu viele
noch zu wenige Lötstellen gibt. Achte insbesondere darauf, dass keine benachbarten Pins oder Pads
durch Lötzinn miteinander verbunden sind und dass sich keine losen Lötzinnspritzer auf der Platine
befinden. Solche Fehler können Kurzschlüsse verursachen und müssen vor dem ersten Einschalten
behoben werden.

Verbinde das Board nun mit einer USB-Stromquelle.  
Die Power-LED auf dem Mikrocontroller-Modul sollte jetzt leuchten.

Leuchtet die LED **nicht**, wird das Board warm oder steigt sogar Rauch auf, trenne die Stromversorgung
sofort. Dies deutet auf einen Kurzschluss hin, der das Board oder das Netzteil beschädigen kann.
(Gute Netzteile begrenzen in diesem Fall den Strom oder schalten automatisch ab, was unkritisch ist.)

Falls die LED nicht leuchtet, überprüfe die Platine erneut auf Lötbrücken oder fehlerhafte Verbindungen.
Ein Multimeter kann bei der Fehlersuche ebenfalls hilfreich sein. Scheue dich nicht, Hilfe in Anspruch
zu nehmen oder allgemeine Anleitungen zur Fehlersuche bei Elektronikprojekten zu konsultieren.

Wenn die LED normal leuchtet, kannst du das Board nun mit deinem Computer verbinden.
Der nächste Schritt besteht darin, die Firmware zu installieren und mithilfe des
**End-of-Line-(EOL)-Tests** die Funktion aller Komponenten zu überprüfen.

Folge dazu den Anweisungen im Firmware-Repository:

https://github.com/hakkaatachi/hakkaa-firmware
