# Requirements – Open-Hardware-DC-Rollladensteuerung

**Version:** 0.1 – Entwicklungsgrundlage  
**Stand:** 30.12.2026  
**Status:** Konzept; keine validierte Hardwareauslegung

## 1. Ziel und Systemgrenze

Entwicklung einer kompakten, offenen Steuerung für zwei Roto ZRO RT2 Funk Solar Außenrollläden. Je Rollladen wird eine identische Einkanalsteuerung vorgesehen. Motor und Mechanik bleiben erhalten; die ursprüngliche Solarversorgung, Batterie und Steuerung werden ersetzt. Der BleBox shutterBoxDC v2 dient als funktionale Referenz, nicht als verbindliche elektrische Auslegung.

Der vorhandene Zweileiter-Gleichstrommotor arbeitet mit 12 V und ca. 1,3 A; Auslegungsnennstrom der neuen Steuerung: 1,5 A. Die Drehrichtung wird durch Umpolung bestimmt, die Endlage anhand des Stromanstiegs erkannt.

## 2. Verbindlichkeit

- **MUSS:** verbindliche Anforderung.
- **SOLL:** angestrebte Eigenschaft; Abweichung dokumentieren.
- **OFFEN:** noch zu entscheiden oder zu dimensionieren.

## 3. Elektrische Anforderungen

| ID | Priorität | Anforderung |
|---|---|---|
| EL-01 | MUSS | Versorgung mit 12–24 V DC. |
| EL-02 | MUSS | Ein bidirektionaler Motorausgang für Zweileiter-DC-Motoren. |
| EL-03 | MUSS | Motornennstrom 1,5 A unter den vorgesehenen Einbaubedingungen. |
| EL-04 | MUSS | Integrierte MOSFET-H-Brücke TI DRV8243H-Q1. |
| EL-05 | MUSS | ESP32-C3-MINI-1 als Mikrocontroller. |
| EL-06 | MUSS | 3,3-V-Logikversorgung über das vorgesehene LM2596-Wandlermodul; tatsächlichen Modultyp und Eingangsspannungsfestigkeit prüfen. |
| EL-07 | MUSS | Motorstrom über IPROPI und internen ADC1 des ESP32 erfassen. |
| EL-08 | SOLL | Vorläufiger Strommessbereich 0–5 A. |
| EL-09 | MUSS | Hardwareseitige Strombegrenzung unabhängig von der Firmware. |
| EL-10 | MUSS | Schutz gegen Verpolung, Kurzschluss und induktive Überspannungen; geeignete Sicherung und TVS vorsehen. |
| EL-11 | SOLL | Versorgungsspannung über Spannungsteiler erfassen. |
| EL-12 | SOLL | Platinentemperatur über NTC nahe der H-Brücke erfassen. |
| EL-13 | MUSS | Motorausgang bei Reset, Boot und uninitialisierten GPIOs deaktiviert. |
| EL-14 | SOLL | Zwei geschützte lokale Tastereingänge, gegen GND schaltend. |
| EL-15 | SOLL | Native USB-Schnittstelle für Programmierung und Diagnose; Boot-/Reset-Testpads. |
| EL-16 | SOLL | RGB-LED zur Statusanzeige. |
| EL-17 | MUSS | Bei 24 V Versorgung darf ein angeschlossener 12-V-Motor nicht unzulässig elektrisch oder thermisch belastet werden; geeignete Betriebsstrategie festlegen. |
| EL-18 | SOLL | Keine separate Bremsenergieableitung; Überspannungsverhalten dennoch bei Inbetriebnahme überprüfen. |

## 4. Bedienung und Kommunikation

| ID | Priorität | Anforderung |
|---|---|---|
| COM-01 | MUSS | WLAN 2,4 GHz und lokale Home-Assistant-Integration ohne Cloud. |
| COM-02 | MUSS | Lokale Bedienung unabhängig von Home Assistant und WLAN-Infrastruktur. |
| COM-03 | MUSS | Lokale Funkbedienung und Home-Assistant-Integration gleichzeitig nutzbar. |
| COM-04 | MUSS | Handelsüblicher Funksender ohne eigene Senderfirmware. |
| COM-05 | SOLL | Optionales 433,92-MHz-ASK/OOK-Empfangs-Daughterboard, z. B. RX470C, für EV1527-Fernbedienungen. |
| COM-06 | SOLL | Erweiterungsanschluss mit 3,3 V, GND und vier GPIOs, alternativ UART/I²C nutzbar. |
| COM-07 | MUSS | Nur angelernte Senderkennungen auswerten; wiederholte Telegramme eines Tastendrucks entprellen. |
| COM-08 | SOLL | Anlernen und Löschen von Sendern ohne Firmwareänderung. |
| COM-09 | SOLL | OTA-Updates und lokales Webinterface zur Parametrierung und Diagnose. |

Unverschlüsselte Funktelegramme sind für die lokale Bedienung akzeptiert. Eine Senderkennung ist kein kryptografischer Manipulationsschutz; Funkbefehle dürfen Schutzfunktionen nicht umgehen.

## 5. Steuerungsfunktionen

| ID | Priorität | Anforderung |
|---|---|---|
| SW-01 | MUSS | Befehle Auf, Ab und Stopp lokal ausführen. |
| SW-02 | MUSS | Endlagen durch konfigurierbaren Motorstromanstieg mit Zeitfilter erkennen und Motor abschalten. |
| SW-03 | MUSS | Anlaufstrom bei der Endlagenauswertung berücksichtigen; Hardware-Strombegrenzung bleibt wirksam. |
| SW-04 | MUSS | Maximale Fahrzeit überwachen und bei Überschreitung abschalten. |
| SW-05 | MUSS | Richtungswechsel mit definierter Umschaltpause durchführen. |
| SW-06 | MUSS | Treiberfehler und Überlast erkennen und Motor abschalten. |
| SW-07 | MUSS | Kein automatischer Wiederanlauf nach Spannungsausfall oder Reset. |
| SW-08 | MUSS | Stopp hat Vorrang; konkurrierende Bedienbefehle deterministisch behandeln. |
| SW-09 | SOLL | Position anhand kalibrierter Fahrzeiten schätzen und als Home-Assistant-Cover bereitstellen. |
| SW-10 | SOLL | Referenzfahrt und Kalibrierung der Fahrzeiten für beide Richtungen. |
| SW-11 | SOLL | PWM-Sanftanlauf; vorläufig 20 kHz. |
| SW-12 | SOLL | Motoren mit internen Endschaltern ebenfalls unterstützen. |
| SW-13 | SOLL | Kurze Entlastungsfahrt nach Endlagenerkennung, sofern mechanisch geeignet und parametrierbar. |
| SW-14 | SOLL | Betriebsparameter, Senderzuordnung und Kalibrierwerte persistent speichern. |
| SW-15 | SOLL | Strom, Position, Betriebszustand und Fehler diagnostisch bereitstellen. |
| SW-16 | SOLL | ESPHome als Firmwarebasis, bei Bedarf eigene Komponente für Stromabschaltung und Steuerungslogik. |

Stromanstieg allein unterscheidet eine mechanische Endlage nicht zuverlässig von einem Hindernis. Die Funktion ist nicht als validierter Einklemmschutz zu betrachten. Das Verhalten bei Blockade und unbekannter Position ist vor Inbetriebnahme festzulegen.

## 6. Mechanik und Umgebung

| ID | Priorität | Anforderung |
|---|---|---|
| ME-01 | MUSS | Einbau innerhalb der Fensterleibung in eigenem passiv belüftetem Gehäuse. |
| ME-02 | MUSS | Schutzart des fertigen Gehäuses mindestens IP20. |
| ME-03 | MUSS | Gesamthöhe einschließlich Gehäuse maximal 25 mm. |
| ME-04 | SOLL | Betriebstemperatur −20 bis +50 °C als vorläufiges Entwicklungsziel. |
| ME-05 | SOLL | Zweilagige Leiterplatte, sofern thermisch und EMV-technisch ausreichend. |
| ME-06 | SOLL | Flache Anschlussklemmen und seitliche Kabeleinführung. |
| ME-07 | SOLL | DC/DC-Modul und Funk-Daughterboard möglichst ohne vertikale Stapelung montieren. |
| ME-08 | MUSS | Einbauumgebung trocken und ohne Kondenswasser; andernfalls Schutzkonzept anpassen. |

Vorläufiges Höhenbudget: Gehäuseboden 2 mm, Abstand 2 mm, PCB 1,6 mm, Bauteile 15 mm, Freiraum 2,4 mm, Deckel 2 mm. Summe 25 mm. Länge und Breite sind noch offen.

## 7. Open Hardware und Open Source

| ID | Priorität | Anforderung |
|---|---|---|
| OS-01 | MUSS | Editierbare Schaltplan- und Layoutdateien in KiCad veröffentlichen. |
| OS-02 | MUSS | Firmwarequellcode und Build-/Flash-Anleitung veröffentlichen. |
| OS-03 | MUSS | Stückliste mit Herstellerteilenummern, Gerber- und Bestückungsdaten bereitstellen. |
| OS-04 | MUSS | Anschluss-, Inbetriebnahme- und Parametrierungsdokumentation bereitstellen. |
| OS-05 | SOLL | Hardwarelizenz CERN-OHL-S v2; Softwarelizenz GPL-3.0, unter Berücksichtigung der Abhängigkeiten. |
| OS-06 | SOLL | Versionsverwaltung in einem öffentlichen Git-Repository. |

## 8. Offene Auslegungspunkte

- GPIO-Belegung einschließlich Boot-Strapping, USB, ADC und Erweiterungsanschluss.
- IPROPI-Skalierung, Filterung, Messgenauigkeit und Abtastrate.
- Strombegrenzung, Sicherung, TVS-Klemmspannung, Verpolungsschutz und Pufferkapazität dimensionieren.
- Thermische Auslegung des DRV8243H-Q1 einschließlich Kupferflächen und Vias.
- Tatsächlichen LM2596-Modultyp, Bauhöhe und Spannungsfestigkeit prüfen; Mini-360 ist keine eindeutige Typbezeichnung.
- 3 A Kurzzeitstrom und 5 A Spitzenstrom/Strombegrenzung sind bisher nur vorläufige Auslegungsannahmen, keine validierten Grenzwerte.
- Leiterplattenlänge/-breite, Klemmen, Befestigung, Antennenführung und Daughterboard-Pinout festlegen.
- Konkreten EV1527-Sender auswählen und Funkreichweite sowie Störfestigkeit prüfen.
- Firmwarearchitektur, Bedienprioritäten und Fehler-/Referenzierungsverhalten detaillieren.
- Eigenverbrauch unter 1 W als optionales Referenzziel prüfen.

## 9. Inbetriebnahme und Verifikation

Motorspezifische Messungen erfolgen während der Inbetriebnahme, nicht als Voraussetzung für den Schaltungsentwurf. Erste Fahrversuche erfolgen mit konservativer Strombegrenzung und Fahrzeitlimit; Grenzwerte anschließend anhand der Messungen festlegen.

| ID | Prüfung | Akzeptanzkriterium |
|---|---|---|
| VT-01 | Versorgung bei 12 V und 24 V | Stabiler Betrieb innerhalb der spezifizierten Grenzen. |
| VT-02 | Motorbetrieb bei 1,5 A | Keine unzulässige Erwärmung im vorgesehenen Gehäuse. |
| VT-03 | Anlauf- und Blockierstrom messen | Messwerte dokumentiert; Stromschwellen und Zeitfilter festgelegt. |
| VT-04 | Vollständige Fahrt in beide Richtungen | Endlagenabschaltung zuverlässig; Fahrzeiten dokumentiert. |
| VT-05 | Blockade und Fahrzeitüberschreitung | Motor wird abgeschaltet; kein unkontrollierter Wiederanlauf. |
| VT-06 | Richtungswechsel, Reset und Spannungsausfall | Definierte Abschaltung und kein unbeabsichtigter Motorstart. |
| VT-07 | Home Assistant, Funk und lokale Eingänge | Bedienung funktioniert einzeln und parallel; lokale Bedienung auch ohne Router/HA. |
| VT-08 | Funktelegrammwiederholungen | Ein Tastendruck löst nur eine Bedienaktion aus. |
| VT-09 | Abschalttransienten und Bremsen | Versorgung und Treiber bleiben innerhalb zulässiger Spannungsgrenzen. |
| VT-10 | Mechanischer Aufbau | Gesamthöhe ≤25 mm; IP20 und ausreichende Belüftung. |
| VT-11 | Dokumentation | Hardware und Firmware anhand veröffentlichter Unterlagen reproduzierbar. |

## 10. Referenzen

- TI DRV8243-Q1: https://www.ti.com/product/DRV8243-Q1
- BleBox shutterBoxDC v2: https://blebox.eu/wp-content/uploads/shutterBoxDC_v2_Manual_EN.pdf
- ESPHome Remote Receiver: https://esphome.io/components/remote_receiver/
- ESPHome Current Based Cover: https://esphome.io/components/cover/current_based/ (Stromanstieg als Endlage projektspezifisch prüfen bzw. implementieren)
