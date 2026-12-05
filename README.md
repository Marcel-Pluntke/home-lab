# Industrial HomeLab 4.0

> Kickoff · Architektur v0.3 · 06.12.2026

Modularer privater Lern- und Entwicklungsprüfstand für industrielle Automatisierung, Embedded Systems, Regelungstechnik und Industrial IT. Der Schwerpunkt liegt auf **SCL und Embedded C**. Linux, Python, Leiterplattenentwicklung, WinCC OA (SCADA/HMI) und Smart Home ergänzen die Kernbereiche.

## Systemarchitektur

```mermaid
flowchart TB
    UI["Web-HMI · Grafana · Home Assistant<br/>optionale Visualisierung"]
    OA["SIMATIC WinCC OA 3.21<br/>SCADA-Server + lokales HMI-Panel<br/>GEDI · PARA · CTRL · Demo/Test"]
    PI["Raspberry Pi<br/>Linux · Python · MQTT-Broker<br/>Zigbee2MQTT · Python-Gateway"]
    NET["Ethernet-Switch / IP-Netzwerk"]
    PLC["SIMATIC S7-1200<br/>SCL · Anlagensteuerung · Regelung"]
    LOGO["Siemens LOGO!<br/>Gebäudeautomation · FUP/KOP"]
    PAC["SENTRON PAC2200<br/>Energiemessung"]
    BUS["RS485 / Modbus RTU"]
    STM["STM32 NUCLEO-F446RE<br/>Embedded C · Sensorik"]
    PICO["Raspberry Pi Pico · RP2040<br/>Remote I/O"]
    PICO2["Raspberry Pi Pico 2 · RP2350<br/>PIO · Aktorik · Multicore"]
    ESP["ESP32 (S3 als Vorschlag)<br/>ESP-IDF · Wireless IoT"]
    WIFI["WLAN-Access-Point"]
    SHELLY["Shelly 1PM Gen4<br/>WLAN · Relais · Leistungsmessung"]
    ZCO["Sonoff ZBDongle-E<br/>USB-Zigbee-Koordinator"]
    ZS["Sonoff SNZB-02P<br/>Zigbee · Temperatur / Feuchte"]
    LOAD["Steckdosenverbraucher<br/>berührungsgeschützter Aufbau"]
    IO["Eigene PCBs · Sensoren · Aktoren<br/>I²C · SPI · UART · GPIO · ADC · PWM · optional CAN"]
    HOME["Licht · Lüftung · Bewässerung<br/>Kleinspannungsmodelle"]
    OA <-->|Ethernet / S7-Treiber; Modbus TCP optional| NET
    UI <--> PI
    PI <--> NET
    NET <-->|Modbus TCP| PLC
    NET <-->|Modbus TCP, versionsabhängig| LOGO
    NET -.->|Modbus TCP, Gerätevariante prüfen| PAC
    PLC <-->|serielle Erweiterung| BUS
    BUS <--> STM
    BUS <--> PICO
    BUS <--> PICO2
    NET <--> WIFI
    WIFI <-->|MQTT / optional Modbus TCP| ESP
    WIFI <-->|MQTT / HTTP-RPC| SHELLY
    PI <-->|USB / seriell| ZCO
    ZCO <-->|Zigbee 3.0| ZS
    SHELLY -->|Schalten / Messen| LOAD
    STM <--> IO
    PICO <--> IO
    PICO2 <--> IO
    ESP <--> IO
    LOGO <--> HOME
    classDef it fill:#eee5fa,stroke:#8559b5,color:#241738;
    classDef plc fill:#dcecff,stroke:#397bc1,color:#123352;
    classDef embedded fill:#d9f3ea,stroke:#299d83,color:#124539;
    classDef field fill:#fff0d9,stroke:#dc9842,color:#57350a;
    class UI,PI,OA it;
    class PLC,LOGO,PAC plc;
    class STM,PICO,PICO2,ESP,BUS embedded;
    class IO,HOME,LOAD field;
    classDef smart fill:#fff3d4,stroke:#bd8c29,color:#533c10;
    class SHELLY,ZCO,ZS smart;
```

Das Diagramm beschreibt die **Zielarchitektur**, nicht einen bereits aufgebauten oder validierten Schaltplan. Bei einem PAC2200 mit RTU statt Ethernet wird das Gerät über den RS485-Bus angebunden. Die Kommunikation zwischen den Geräten ist geplant, nicht notwendigerweise nativ ohne Zusatzhardware verfügbar.

## Hardware und Verantwortlichkeiten

| Gerät | Aufgabe | Entwicklungsumgebung |
|---|---|---|
| 1 × SIMATIC S7-1200 | Zentrale Steuerung, Ablaufsteuerung, Regelung, Diagnose | TIA Portal, SCL |
| 1 × Siemens LOGO! | Autarke Gebäude- und Kleinsteuerung | LOGO! Soft Comfort, FUP/KOP |
| 1 × SENTRON PAC2200 | Energie- und Leistungsdaten | Modbus |
| STM32 NUCLEO-F446RE | Intelligentes industrielles Sensor-/Feldgerät | STM32CubeIDE, C |
| Raspberry Pi Pico (RP2040) | Dezentrale I/O, Schnittstellen | Pico SDK, C |
| Raspberry Pi Pico 2 (RP2350) | PIO, zeitkritische I/O und Aktorik | Pico SDK, C |
| ESP32 (S3 als Vorschlag) | WLAN-Sensorik, MQTT, IoT | ESP-IDF, C |
| PC / VM mit WinCC OA 3.21 | SCADA, Bedienpanel, Alarme, Trends und SPS-Anbindung (Demo/Test) | GEDI, PARA, CTRL |
| Raspberry Pi | Edge-Gateway, Linux, Datenerfassung und Visualisierung | Linux, Python, Bash |
| Shelly 1PM Gen4 | Unterputzrelais, Verbrauchsmessung, lokales IoT | MQTT, HTTP/RPC, Web-UI |
| Sonoff ZBDongle-E | Zigbee-Koordinator am Raspberry Pi | Zigbee2MQTT, USB, Coordinator-Firmware |
| Sonoff SNZB-02P | Batteriebetriebener Temperatur-/Feuchtesensor | Zigbee 3.0, Zigbee2MQTT |
| Eigene Leiterplatten | Sensor-, I/O- und Aktormodule | KiCad, C |

Die zweite S7-1200 bleibt zunächst außerhalb des Projektumfangs. Arduino ist nicht Bestandteil des Projekts. Die Mikrocontroller werden primär mit ihren nativen C-Entwicklungsframeworks programmiert, ohne Arduino-Framework oder MicroPython als Hauptplattform.

## Kommunikation

| Priorität | Schnittstelle / Protokoll | Anwendung |
|---|---|---|
| Pflicht | Modbus RTU / RS485 | S7-1200 als Client zu Embedded-Servern |
| Pflicht | Modbus TCP | Linux, S7-1200, LOGO! und PAC je nach Variante |
| Pflicht | MQTT | Linux-Broker, ESP32, Shelly und Zigbee2MQTT |
| Grundlagen | UART | MCU-zu-MCU, Diagnose |
| Grundlagen | I²C | Sensorik und Peripherie |
| Grundlagen | SPI | Displays, Speicher und externe Controller |
| Grundlagen | GPIO, ADC, PWM | Signalerfassung und Aktorsteuerung |
| Geplant | S7-Kommunikation (Ethernet) | WinCC OA ↔ S7-1200, Treiber und CPU-Kompatibilität prüfen |
| Geplant | Zigbee 3.0 | Sonoff-Sensor → USB-Koordinator → Zigbee2MQTT |
| Geplant | HTTP/RPC | Lokale Shelly-API, Python-Client |
| Optional | CAN, PROFINET, OPC UA, HTTP/REST, BLE, Matter | spätere Vertiefung |

## WinCC OA – SCADA-Lernstation

- Geplant ist zunächst ein softwarebasiertes lokales Bedienpanel auf einem PC bzw. einer geeigneten VM mit WinCC OA Server und UI, kein zusätzliches physisches SIMATIC HMI-Panel. Unterstütztes Betriebssystem vor Installation prüfen.
- WinCC OA 3.21: Laut [offiziellen Release Notes](https://www.winccoa.com/documentation/WinCCOA/latest/en_US/release_notes/3.21/release_notes_3_21.html) wurde die Demo-Runtime von 30 auf 120 Minuten verlängert. Die Getting-Started-Dokumentation nennt noch 30 Minuten. Wiederholte Neustarts wurden für frühere Versionen im [Herstellerforum](https://www.winccoa.com/forum-archive/viewtopic.php%40t%3D10861.html) bestätigt; Verhalten der installierten 3.21-Version praktisch verifizieren. Ausschließlich für Lern-, Demo- und Testzwecke, nicht für produktive Hausautomation.
- Die [S7-Treiberdokumentation](https://www.winccoa.com/documentation/WinCCOA/latest/de_AT/S7_Driver/topics/s7_requirements.html) bestätigt die S7-1200-Unterstützung. Klassischer S7-Treiber: dedizierter nicht optimierter Test-DB und PUT/GET nur im isolierten Labornetz; S7Plus je nach CPU/Firmware als Alternative prüfen. Modbus TCP ist ein weiterer geplanter Testpfad.
- Die kostenfreie [Evaluation License](https://www.winccoa.com/news/detail/test-guest-1.html) umfasst laut Hersteller alle Optionen außer Video, sieben Tage Runtime, zwei Monate Gültigkeit; einmalig und nur zur Funktionsbewertung.
- Abnahmetest vor Festlegung der konkreten Treiberlösung: Projekt ohne Lizenz starten, S7-1200 verbinden, Testwert lesen und einen ungefährlichen Sollwert in dedizierten Test-DB schreiben, Panel speichern, Demo-Ablauf und Neustart überprüfen. Ohne Hardwaretest ist die konkrete Treiberfunktion im unlizenzierten Demo-Modus noch nicht bestätigt.
- Lernziele: Datenpunkttypen, Datenpunkte und Adressierung (PARA), Panels und wiederverwendbare Symbole (GEDI), CTRL-Skripte, Alarmierung, Trends, Archivierung, Benutzerrechte und Kommunikationsdiagnose.
- Bei SCADA-Ausfall oder Demo-Ende bleibt die SPS autonom; Befehle werden in der SPS plausibilisiert, verriegelt und bei Bedarf zeitlich überwacht. Raspberry Pi, MQTT, Grafana und Home Assistant bleiben unabhängige Ergänzungen.

## Smart Home – Shelly und Zigbee

### Geräte (konkrete Planungsvorschläge)

- [Shelly 1PM Gen4](https://kb.shelly.cloud/knowledge-base/shelly-1pm-gen4): Unterputzrelais mit AC-Leistungs-/Energiemessung; bis 16 A gemäß Lastart, Einbau- und Herstellerbedingungen. Zunächst WLAN mit lokalem MQTT und HTTP/RPC, ohne erforderliche Cloud-Anbindung. Zigbee-Profil, Bluetooth und Matter sind spätere Vergleichsoptionen; keine gleichzeitige Verfügbarkeit sämtlicher Protokolle voraussetzen.
- [Sonoff SNZB-02P](https://www.zigbee2mqtt.io/devices/SNZB-02P.html): batteriebetriebener Zigbee-Temperatur-/Feuchtesensor, End Device.
- [Sonoff ZBDongle-E](https://www.zigbee2mqtt.io/guide/adapters/): USB-Koordinator am Raspberry Pi; geeignete Coordinator-Firmware und Zigbee2MQTT-Kompatibilität vor Inbetriebnahme prüfen (Ember-Adapter).
- Budgetrahmen als Schätzung, keine Händlerangebote: Shelly 20–25 EUR, Sensor 10–15 EUR, Koordinator 20–30 EUR. Summe 50–70 EUR ohne Installationsmaterial oder Montage.

### Integrationskonzept

1. Shelly per WLAN mit lokalem Mosquitto-Broker verbinden, Leistungswerte und Relaisstatus lesen, HTTP/RPC und MQTT vergleichen.
2. Zigbee2MQTT auf Linux installieren, USB-Koordinator konfigurieren, Sensor koppeln, Temperatur, Feuchte und Batteriestatus auswerten.
3. Python-Gateway abonniert beide MQTT-Datenströme und stellt normierte Werte inklusive Qualitätsstatus und Aktualitätsüberwachung als Modbus-TCP-Register bereit. S7-1200 liest die Register als Client; Befehle später über separate Register und explizite Rückmeldung.
4. SCL: Energiemanagement, Schwellwerte, Hysterese, Kommunikations-Timeouts, Datenalter, Hand-/Automatikbetrieb und Freigabe. WinCC OA visualisiert die SPS-Daten; Home Assistant und Grafana können zusätzlich MQTT-Daten verwenden.
5. Später: Zigbee-Router (z. B. netzbetriebenes Gerät) für Mesh-Experimente hinzufügen; Shelly Gen4 im Zigbee-Profil separat auf Kompatibilität, Messwerte und Verhalten prüfen. Optional ESP32-C6 als eigene Zigbee-Embedded-Plattform untersuchen; der geplante ESP32-S3 bleibt für WLAN/BLE.

### Sicherheits- und Abnahmekriterien

- Die Unterputzmontage hinter einer 230-V-Steckdose erfolgt ausschließlich fachgerecht durch eine Elektrofachkraft, mit geeigneter Dose, Schutzmaßnahmen, Last- und Temperaturbewertung nach Herstellerangaben. Kein offener Netzspannungsaufbau und keine direkte elektrische Verbindung mit MCU-Breadboards. Für den Einstieg alternativ ein geschlossenes geeignetes Mess-/Schaltgerät verwenden.
- Funk- und MQTT-Kommunikation sind keine Sicherheitsfunktionen. Keine sicherheitskritischen oder unbeaufsichtigten gefährlichen Lasten schalten. Bei Kommunikationsverlust keine unkontrollierte Wiederholung alter Schaltbefehle; definierter Wiederanlauf und Zustandsrückmeldung.
- Abnahme: Shelly-Messwerte und Schaltstatus lokal erfassen; Zigbee-Sensor koppeln; beide Datenquellen in der SPS anzeigen; Gateway-Ausfall und veraltete Sensorwerte erkennen. Physische Geräte und Firmware sind noch nicht getestet.

## Engineering-Grundsätze

- Zeitkritische Prozesssteuerung bleibt auf SPS bzw. Mikrocontroller; Linux übernimmt übergeordnete Dienste.
- Module sind einzeln testbar und verfügen über dokumentierte Schnittstellen, Registermodelle, Fehlerzustände und Kommunikations-Timeouts.
- SCL und Embedded C erhalten Vorrang gegenüber fertigen Blackbox-Lösungen; vorhandene Bibliotheken dienen auch als Referenz.
- Die Versuchsaufbauten werden vorzugsweise mit sicherer Kleinspannung (24 V DC bzw. geeigneten Logikspannungen) betrieben. Netzspannungsmessung am PAC nur in einem fachgerecht ausgelegten, berührungsgeschützten Aufbau; keine offene Netzspannung am Breadboard.
- Keine Zugangsdaten, privaten Netzdetails oder Firmendokumente im Repository veröffentlichen.

## Offene Hardwareentscheidungen

- CPU-Artikelnummer und Firmware der S7-1200, serielle RS485-Erweiterung (z. B. CB/CM 1241 bei geeigneter klassischer CPU).
- LOGO!-Generation, Versorgung und unterstützte Schnittstellen.
- PAC2200-Artikelnummer, Kommunikationsvariante und sicherer Messaufbau.
- ESP32-Board und genaue Raspberry-Pi-Modelle.
- Shelly-Einbauort, Last, Schutzmaßnahmen und fachgerechte Installation; Sonoff-Koordinator-Firmware und Funknetzplanung.
- RS485-Transceiver, Busabschluss, Biasing und ggf. galvanische Trennung; Ethernet-/WLAN-Infrastruktur.
- Spannungsversorgung, Sensoren, Aktoren und Leiterplatten erst nach gemeinsamer Teilprojektplanung festlegen.

## Nächster Schritt

Teilprojekte gemeinsam definieren, priorisieren und in überschaubare, überprüfbare Meilensteine zerlegen. Als Kickoff ist ausschließlich die Architektur festgelegt. Es gibt noch keine verbindliche Roadmap, Stückliste oder Implementierung.
