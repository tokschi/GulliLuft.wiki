# GulliLuft
https://thingspeak.mathworks.com/channels/2725739

## Übersicht
Gulliluft ist ein Projekt zum Messen des Wasserstands im Gulli der Tiefgarage unseres Hauses. Es nutzt Unltraschall zum Ermitteln des Verbleibenden Abstands zwischen Wasseroberfläche und Gullideckel. 
Der Wasserstand wird an der Tiefgarageneinfahrt an einem großen Display angezeigt und per The Things Network (LoRaWAN) ins Internet eingespielt. Die Daten werden auf Thingspeak gesammelt und können dort von jedem life eingesehen werden. Zur Übersicht werden dort auch die letzten Regendaten und der Elbpegel mit angezeigt.
Wer möchte kann sich in einer Google Group anmelden um Mails zu erhalten wenn der Wasserstand stark ansteigt oder bedrohlich hoch ist.

Hier noch ein paar Bilder vom Projekt: https://drive.google.com/drive/folders/10WhRx9io1CfglKyBBGNbUIAr_NyplAew?usp=drive_link

## Anleitung
Bitte einfach einen Favorit auf die folgende Webseite anlegen und regelmäig vorbeischauen:
https://thingspeak.mathworks.com/channels/2725739

Wer life benachrichtigt werden möchte trägt sich bitte in diese Google Group ein:
https://groups.google.com/g/wasserstandamufer

<img width="1366" height="768" alt="Thingspeak Channel" src="https://github.com/user-attachments/assets/c4a45ab8-dd22-456e-9fe7-3ca5dde41def" />

Hier eine kurze Erklärung zu den Kacheln:
* Übersicht, mit den aktuellen Daten und deren Veränderung am letzten Tag. Bei rund 260cm ist der Gulli leer. Der Wert kann je nach Temperatur und Luftfeuchte um 2 bis 3cm schwanken.
* Field 1 Chart: der Wasserstand in cm über die letzten sieben Tage
* Field 4 Chart: der Elbpegel über die letzten sieben Tage
* Field 3 Chart: Regenmenge am Wetterterminal Flughafen Klotzsche für jede Stunde in den letzten sieben Tagen
* Field 2 Chart: die Temperatur im Gulli (interessiert keinen, fällt aber an und vielleicht kann man damit mal den Sensor kallibrieren)
* Matlab Art: eine kleine Spielerei für die 'Kunst am Bau'
* Field 5 Chart: die Messverzögerung sollte immer 0 sein (interessiert auch niemand, nur Heiko und mich falls mal etwas nicht funktioniert)
(Leider werde ich die Fieldbezeichnungen nicht los, die müssen nun so durcheinander sein ;-)

## Allgemeiner Aufbau

Die folgende Skizze zeigt eine Übersicht über die beteiligten Komponenten.
```mermaid
graph TD;
    A[Ultraschallsensor] -->|RS485 Buskabel| B(Anzeigebox);
    B(Anzeigebox) --> |Funk über LoraWan| C(The Things Network TTN);
    C(The Things Network TTN) --> |Webhook| F(Thingspeak Web Site);
    D(pegelonline.wsv.de) --> |Rest API| F(Thingspeak Web Site);
    E(dwd.api.bund.dev) --> |Rest API| F(Thingspeak Web Site);
    F(Thingspeak Web Site) --> |Email über André| G(Google Group WasserStandAmUfer);
    G(Google Group WasserStandAmUfer) --> |Email| H(Mitbewohner);
```
Die Komponenten sind:
* Der Gullisensor auf TTN: https://eu1.cloud.thethings.network/console/applications/grundwasser/devices/gully-sens-tg-otaa/data
* Testgerät auf TTN: https://eu1.cloud.thethings.network/console/applications/grundwasser/devices/gully-test-test-otaa
* Der WasserstandAmUfer Channel auf Thingspeak: https://thingspeak.mathworks.com/channels/2725739
* Google Group WasserStandAmUfer: https://groups.google.com/g/wasserstandamufer
* Infos zum scrapen des Elbpegel Dresden
    Doku: https://pegelonline.wsv.de/webservice/dokuRestapi
    URL: https://pegelonline.wsv.de/webservices/rest-api/v2/stations/70272185-b2b3-4178-96b8-43bea330dcae/W/measurements.json?start=PT1H
* Infos zum scrapen der Regenmenge Dresden Klotzsche (das war die nächstmögliche Wetterstation)
    Doku: url von unten ist undocumented, aber hier erklärt: https://listed.to/@DieSieben/7851/api-des-deutschen-wetterdienstes
    URL: https://s3.eu-central-1.amazonaws.com/app-prod-static.warnwetter.de/v16/current_measurement_10488.json
    Klotzsche: 10488, Hosterwitz: O458
    Doku der offiziellen Schnittstelle, hier fehlen aber die aktuellen Daten (nur forecast): https://dwd.api.bund.dev/
    URL: https://dwd.api.proxy.bund.dev/v30/stationOverviewExtended?stationIds=10488

Das Ganze ist ein Wenig vereinfacht. Hinzu kommen folgende Komponenten:
* Durch die Hausverwaltung wurde eine extra Steckdose neben der Anzeigebox installiert.
* In unserem Flur betreibe ich ein LoraWan (TTN) Gateway um die Funksignale ins Internet einzuleiten. Das ist bei LoraWan nicht zwingen notwendig da es im Stadtgebiet einige andere Gateways gibt. Jedoch sorgt das für Zuverlässigkeit und wir helfen dem freien TTN Netzwerk mit dieser zusätzlichen Ressource.
* Heiko und ich bekommen Fehlermails von Thingspeak, wenn die Datenübertragung aussetzen würde.

Im The Things Network werden zwar keine Daten gespeichert aber es lässt sich der Datenverkehr live beobachten. Hier für das Testgerät:
<img width="1366" height="741" alt="TTN Testgerät" src="https://github.com/user-attachments/assets/d74a949b-62bd-47ec-a218-fc66ec1e1077" />

## Sensor und Anzeigebox - Hardware
Heiko hat sich um die ganze 'Mechanik' gekümmert. Er hat die Leerrohre und Kabel verlegt sowie Gehäuse und Sensor angebracht. Die Elektronik haben wir zwei Mal aufgebaut, einmal als Testschaltung auf einem Steckerboard zum Üben und Debuggen von Fehlern und dann ordentlich auf einer Platine für die Sensorbox. Deshalb sind viele Komponenten doppelt beschafft worden. Langfristig kann die Testschaltung auch als Ersatzteillieferant dienen. Das war uns wichtig, da es bei günstigen Komponenten oft schwierig ist nach ein paar Jahren baugleichen Ersatz zu besorgen und wir dann nicht wieder in die Entwicklung gehen wollen.

Folgende Elektronikteile wurden Benötigt:

| Komponente | Menge | Anmerkung |
|---|---|---|
| LILYGO TTGO LoRa 868Mhz OLED 0.96 Zoll SD Karte ESP32 Entwicklungsboard TTGO LoRa32 V2.1.6| 2 | Entwicklungsboard mit LoRa und ESP32-Chip, Das ist die Hauptplatine |
| SenseCAP M2 Multi-Platform - LoRaWAN indoor gateway SX1302-EU868 | 1 | LoRaWAN-Gateway für Funkkommunikation zum einleiten des Funks ins Internet |
| AZDelivery 3 x Real Time Clock (RTC) kompatibel mit DS3231 I2C Echtzeituhr | 1 | Echtzeituhr-Modul (3er-Set) |
| MAX7219 8x32 4 in 1 Dot Matrix LED Anzeigemodul (3x LED Matrix) | 1 | LED-Anzeigemodul |
| MINIATURE ULTRASONIC DISTANCE RA (DFRobot SEN0591) | 2 | Miniatur-Ultraschallsensor |
| JZK 5 Stück TTL auf RS485 Modul | 1 | Adapter-Modul zur Signalwandlung (5er-Set) |
| Pes RJ45 Adapter Board / Modular Ethernet Connector Adapter | 1 | Netzwerk-Stecker (Mama) |
| TRU COMPONENTS CAT 6A RJ45 STE | 2 | Netzwerk-Stecker (Papa) |
| MP1584en Step Down | 1 | Spannungsregler zur Versorgung von 3.3V |
| altes 5V Netzteil | 1 |  |
| Steckerboard, Platine, Kabel usw. |  |  |


Hier die Beschaltung des LILYGO Boards
[TTGO LoRa32 V2.1.6 Pinout (LLP).pdf](https://github.com/user-attachments/files/24019957/TTGO.LoRa32.V2.1.6.Pinout.LLP.pdf)

Verwendete Pins des TTGO LoRa32 V2.1.6 Boards

| Funktion im Code | Pin-Name im Code | GPIO Pin-Nummer | Pin-Bezeichnung auf dem Board | Anmerkungen |
| :--- | :--- | :--- | :--- | :--- |
| **Betriebsmodus** | `PIN_DEVELOP` | **25** | GP1O25 / ADC2_8 / DAC2 / LED | Test/Produktionsmodus-Schalter. |
| **Taste 1** | `BUTTON1_PIN` | **36** | GP1O36 / ADC1_0 | Custom Button 1. |
| **Taste 2** | `BUTTON2_PIN` | **39** | GP1O39 / ADC1_3 | Custom Button 2. |
| **Taste 3** | `BUTTON2_RST` | **33** | RST             | Reset Button |
| **RS485 RX** | `RXD2` | **00** | GPIO00 | Serial 2 für den Abstandssensor |
| **RS485 TX** | `TXD2` | **04** | GPIO04 | Serial 2 für den Abstandssensor |
| **SDA** | keiner, Standard | **21** | GPIO21 / SDA | Standart I2C Port für das RTC-Clock Modul |
| **SCL** | keiner, Standard | **22** | GPIO22 / SCL | Standart I2C Port für das RTC-Clock Modul |
| **LED Matrix CS** | `CS_PIN` | **12** | GP1O12 / ADC2_5 / TPUCH5 | Chip Select (CS) für den SPI-Multiplexer der LED-Matrix. |
| **LED Matrix Daten/Takt** | `SD_MOSI`, `SD_SCK` | **15**, **14** | GP1O15 / ADC2_3, GP1O14 / ADC2_6 | Teilen sich die SPI-Pins mit der MicroSD-Karte. |

Die SD-Karte ist aktuell nicht implementiert. So würde die SPI Doppelbelegung aussehen (SD-Karte & LED-Matrix):

| SPI Funktion | Pin-Name im Code | GPIO Pin-Nummer | Pin-Bezeichnung auf dem Board |
| :--- | :--- | :--- | :--- |
| **MOSI** (Master Out Slave In) | `SD_MOSI` | **15** | MicroSD MOSI |
| **SCK** (Serial Clock) | `SD_SCK` | **14** | MicroSD SCK |
| **CS** (Chip Select) MicroSD | *(Nicht explizit im Code)* | **13** | MicroSD CS |
| **CS** (Chip Select) LED-Matrix | `CS_PIN` | **12** | GP1O12 |

Das Ganze ist wie folgt verschaltet:
<img width="2349" height="1326" alt="Gulli-Steckzeichnung" src="https://github.com/user-attachments/assets/0677e494-dd4c-4921-9876-0dac67bb7113" />
Die Buttons mit den Pull-Up Widerständen sind auf der Testschaltung nicht implementiert und hier nur angedeutet. Zum Schalten müssen die Pins auf Masse gezogen werden, sonst eigentlich auf VCC.
Wichtig ist hier die Verbindung von Pin 25 mit GND. Das Signalisiert der SW, dass das Board im Testmodus ist und versendet die Daten nur an das Test TTN Device. Dadurch werden beim Testen die produktiven Daten nicht gestört.

<img width="705" height="493" alt="Testaufbau." src="https://github.com/user-attachments/assets/8ae4dc73-6f73-4a3b-941d-756301f4cd97" />

Das Netzteil liegt absichtlich in der Kabelrolle um die Übertragung etwas zu stören. Das machte aber keine Probleme. 

## Software
Das Liligo Board wird ähnlich wie ein Arduino in C++ programmiert. Dazu wurde Visual Studio Code mit dem Plugin PlattformIO genutzt. Das Projekt wird unten genauer beschrieben.

Hinzu kommen noch ein paar Matlabscripte auf Thingspeak für
* das Abgreifen (scrapen) der Pegel- und Regendaten
* die Visualisierung
* und die Benachrichtigungmails.

Bei der folgenden Doku habe ich eine Menge von Copilot machen lassen. Also bitte nicht über die 'Werbetexte' wundern.

#### Abhängigkeiten der Includes
```mermaid
graph TD;
    main.cpp --> myLogging.h;
    main.cpp --> RS485_distance.h;
    main.cpp --> TTN_Lora.h;
    main.cpp --> myButton.h;
    main.cpp --> MD_Parola.h;
    main.cpp --> MD_MAX72xx.h;
    main.cpp --> RTClib.h;
    myLogging.h --> ssd1306.h;
    myLogging.h --> ssd1306_console.h;
    RS485_distance.h --> myLogging.h;
    TTN_Lora.h --> TTN_Lora_Keys.h;
    myButton.h --> myLogging.h;
    subgraph Externe Bibliotheken
        MD_Parola.h;
        MD_MAX72xx.h;
        RTClib.h;
        ssd1306.h;
        ssd1306_console.h;
    end
```

#### Benutzte Bibliotheken
- `Wire.h`: Bibliothek zur Kommunikation mit I2C-Geräten.
- `SPI.h`: Bibliothek zur Kommunikation über SPI.
- `LoRa.h`: Bibliothek zur Kommunikation über das LoRa-Netzwerk.

### Das Hauptprogram main.cpp

Das Hauptprogramm `main.cpp` ist der Einstiegspunkt des GulliLuft-Projekts. Es initialisiert alle Komponenten (Sensoren, LoRa, RTC, Display, Buttons) und führt die Hauptlogik in einer kontinuierlichen Loop aus. Das Programm misst Distanz und Temperatur über RS485, sendet Daten über LoRaWAN an TTN, synchronisiert die Zeit und zeigt Informationen auf einem LED-Matrix-Display an.

#### Setup-Funktion
- Initialisiert Logging (`setup_myLogging()`).
- Setzt Produktions-/Entwicklungsmodus basierend auf Pin 25.
- Konfiguriert LED-Matrix (Intensität, Textausrichtung).
- Initialisiert RTC und synchronisiert Systemzeit.
- Richtet RS485-Distanzsensor ein.
- Startet TTN-LoRa-Kommunikation.

#### Loop-Funktion
- Ruft `loop_TTN_Lora()` für LoRa-Event-Handling auf.
- Handhabt Button-Presses: Button1 für Sensor-Test, Button2 für Testmodus (kürzere Intervalle).
- Führt State-Machine für Distanz-/Temperatur-Messungen aus (States 0-4).
- Aktualisiert LED-Matrix-Anzeige (Scrolltext, Distanz).
- Sendet Daten an TTN basierend auf Intervallen.

#### Wichtige Variablen
- `distanceMm`, `temperature`: Gemessene Werte.
- `SENS_STATE`: State für Sensor-Messungen.
- `testMode`: Flag für Testmodus.
- `TTN_data[]`: Datenpuffer für TTN-Upload.

#### Abhängigkeiten
- Alle Include-Dateien: `myLogging.h`, `RS485_distance.h`, `TTN_Lora.h`, etc.
- Externe Bibliotheken: MD_Parola, RTClib, etc.

#### Verwendung
Das Programm läuft automatisch nach dem Hochladen. Für Debugging aktiviere Logs in `myLogging.h`. Im Testmodus werden kürzere TTN-Intervalle verwendet.

Diese Struktur ermöglicht modulare Erweiterungen und zuverlässige IoT-Funktionalität.

### TTN_Lora.h - TTN LoRa-Kommunikationsbibliothek für Arduino

#### Übersicht
Die Header-Datei `TTN_Lora.h` definiert Funktionen und Variablen für die Kommunikation mit The Things Network (TTN) über LoRa. Sie basiert auf der MCCI LoRaWAN LMIC-Bibliothek und handhabt OTAA-Join, Daten-Uploads, Zeit-Synchronisation und Event-Handling. Dies ermöglicht zuverlässige IoT-Kommunikation in Low-Power-Anwendungen wie ESP32-Boards.

Die Bibliothek unterstützt Produktions- und Testmodi mit konfigurierbaren Intervallen.

#### Ursprung
Diese Implementierung basiert auf dem offiziellen MCCI LoRaWAN LMIC library Beispiel `ttn-otaa-network-time.ino` aus dem GitHub-Repository:
- **Original-Repository**: [mcci-catena/arduino-lmic](https://github.com/mcci-catena/arduino-lmic)
- **Beispiel-Datei**: [ttn-otaa-network-time.ino](https://github.com/mcci-catena/arduino-lmic/blob/master/examples/ttn-otaa-network-time/ttn-otaa-network-time.ino)

Die Datei wurde für das GulliLuft-Projekt angepasst und erweitert mit:
- Umwandlung in Header-Format für bessere Modularisierung
- Test/Production-Mode-Unterstützung mit separaten Schlüsseln
- Integration mit der custom `myLogging.h`-Utility
- Konfigurierbare Übertragungsintervalle (TIME_SYNC_INTERVAL, TX_INTERVAL)
- Dynamische Port-Auswahl (TTN_PORT vs TTN_PORT_DEVELOP)

#### Funktionen und Variablen
##### Globale Variablen und Konstanten
- `timeSyncInterval`, `txInterval`: Intervalle für Zeit-Sync und Daten-Upload (in Sekunden).
- `TTN_port`: Port für TTN-Nachrichten (1 für Produktion, 2 für Test).
- `TTN_data[8]`: Puffer für Upload-Daten (16-Bit-Werte für Distanz/Temperatur).
- `sendjob`: OS-Job für LoRa-Senden.

##### Wichtige Funktionen
- `void setup_TTN_Lora(bool testMode)`: Initialisiert LoRa, setzt Modus und startet OTAA-Join.
- `void loop_TTN_Lora()`: Muss in der Hauptloop aufgerufen werden, um LoRa-Events zu verarbeiten.
- `void TTN_adjust_times(uint32_t *pUserUTCTime)`: Passt Systemzeit und RTC basierend auf TTN-Zeit an.
- `void onEvent(ev_t ev)`: Event-Handler für LoRa-Events (Join, Send, etc.).
- `void TTN_send_task(osjob_t* j)`: Sendet Daten an TTN und triggert Zeit-Sync.

##### Abhängigkeiten
- `<TimeLib.h>`: Für Zeit-Funktionen.
- `<lmic.h>`, `<hal/hal.h>`: Für LoRaWAN.
- `"TTN_Lora_Keys.h"`: Für Schlüssel.
- `"myLogging.h"`: Für Logs.

#### Verwendung
1. Füge `#include "TTN_Lora.h"` ein.
2. Rufe `setup_TTN_Lora(isDevMode)` in `setup()` auf.
3. Rufe `loop_TTN_Lora()` in `loop()` auf.
4. Fülle `TTN_data[]` mit Sensordaten und sende via `TTN_send_task(&sendjob)`.

#### Hinweise
- Verwendet Pins aus `lmic_pins` (NSS, RST, DIO).
- OTAA-Join erfolgt automatisch.
- Zeit-Sync über TTN für genaue RTC.
- Logs für Debugging.

Diese Bibliothek ist spezialisiert auf TTN und kann für andere LoRaWAN-Netze angepasst werden.

### TTN_Lora_Keys.h - Schlüssel für TTN LoRa-Kommunikation

#### Übersicht
Die Header-Datei `TTN_Lora_Keys.h` enthält die kryptografischen Schlüssel für die Verbindung zu The Things Network (TTN). Sie definiert APPEUI, DEVEUI und APPKEY in den erforderlichen Endian-Formaten (Little-Endian für EUI, Big-Endian für KEY). Separate Schlüssel für Produktions- und Testmodi sind verfügbar.

Dies stellt die Sicherheit der LoRa-Kommunikation sicher und sollte nicht in öffentliche Repositories committet werden.

#### Definierte Schlüssel
- `prodAPPEUI`, `testAPPEUI`: Application EUI (Little-Endian).
- `prodDEVEUI`, `testDEVEUI`: Device EUI (Little-Endian).
- `prodAPPKEY`, `testAPPKEY`: Application Key (Big-Endian).

#### Verwendung
- Included in `TTN_Lora.h`.
- die Schlüssel werden Automatisch basierend auf `isTTNTestMode` ausgewählt.
- Die original Datei wird hier nicht eingecheckt. Stattdessen findest du hier nur die Datei `RS485_distance Template.h`. Passe deren Schlüssel an und benenne sie um.

#### Hinweise
- Halte Schlüssel geheim.
- Für Produktion verwende eindeutige Schlüssel von TTN.

Diese Datei ist essenziell für sichere TTN-Verbindungen.

### RS485_distance.h - RS485 Distanzsensor-Bibliothek für Arduino

#### Übersicht
Die Header-Datei `RS485_distance.h` definiert die `RS485_distance_Sensor`-Klasse für die Kommunikation mit einem RS485-basierten Distanzsensor (z.B. Ultraschall- oder Laser-Sensor). Sie ermöglicht das Lesen von Distanz- und Temperaturwerten über ein RS485-Protokoll mit Modbus-ähnlicher Kommunikation. Die Klasse handhabt die gesamte State-Machine für synchrone und asynchrone Messungen, einschließlich Fehlerbehandlung und CRC-Prüfung.

Die Details zum Protokoll wurden hier entnommen:
https://wiki.dfrobot.com/Ultrasonic_Ranging_Sensor_3m_SKU_SEN0591

#### Funktionen und Methoden
Die Klasse verwendet eine State-Machine für die Kommunikation und unterstützt verschiedene Sensor-Register (z.B. für Distanz, Temperatur, Baudrate).

##### Konstruktor
- `RS485_distance_Sensor(byte SensorAddress)`: Erstellt ein Sensor-Objekt mit der angegebenen Adresse (1-254).

##### Öffentliche Methoden
- `boolean start_sens_RS485(byte RW, functionCode FCN, uint16_t &DATA)`: Startet eine synchrone Messung (RW: READ/WRITE, FCN: Register, DATA: Payload).
- `boolean loop_sens_RS485()`: Muss in der Hauptloop aufgerufen werden, um die Kommunikation zu verarbeiten. Gibt `true` zurück, wenn beschäftigt.
- `boolean get_sens_RS485_result(uint16_t &DATA)`: Holt das Ergebnis der Messung. Gibt `true` zurück, wenn erfolgreich.
- `bool sens_RS485_synchr(byte RW, functionCode FCN, uint16_t &DATA)`: Kombiniert start, loop und get für synchrone Operationen.
- `void setup_sens_RS485()`: Initialisiert den Sensor (Baudrate, Winkel, Rauschreduzierung, Reichweite).
- `void test_sens_RS485(int numberOfTests)`: Führt Tests mit verschiedenen Einstellungen durch (für Kalibrierung).

##### Enums und Konstanten
- `functionCode`: Register wie `SENS_PROCESS_VAL` (Distanz), `SENS_TEMP_VAL` (Temperatur), `SENS_BAUDRATE` (Baudrate), etc.
- `sensBaudrates`: Unterstützte Baudraten (z.B. BR_9600).
- Konstanten: `TARGET_BAUDRATE`, `RXD2`, `TXD2`, `TIMEOUT_DELAY`, `TIME_COOLDOWN`.

##### Geschützte Variablen
- `unsigned long serial2Time`: Zeitstempel für Timeouts.
- `byte message[MESSAGE_LEN]`: Puffer für RS485-Nachrichten.
- `byte STATE`: Aktueller Zustand der State-Machine.

#### Abhängigkeiten
- `<Arduino.h>`: Für Serial2 und Timing-Funktionen.
- `"myLogging.h"`: Für Debug-Logs (z.B. `infof`).

#### Verwendung
1. Füge `#include "RS485_distance.h"` in deinen Sketch ein.
2. Erstelle ein Sensor-Objekt: `RS485_distance_Sensor DS(0x01);`
3. Initialisiere in `setup()`: `DS.setup_sens_RS485();`
4. Verwende in `loop()`:
   ```cpp
   uint16_t distance;
   if (DS.sens_RS485_synchr(DS.SENS_READ, DS.SENS_PROCESS_VAL, distance)) {
       // Distanz verwenden
   }
   ```
5. Für asynchrone Messungen: `start_sens_RS485()`, dann `loop_sens_RS485()` und `get_sens_RS485_result()`.

#### Hinweise
- Verwendet Serial2 für RS485-Kommunikation (Pins RXD2=0, TXD2=4).
- CRC16-Prüfung für Datenintegrität.
- Timeout-Handling verhindert Hängenbleiben.
- Baudrate wird automatisch auf 9600 gesetzt.
- Für Debugging aktiviere Logs in `myLogging.h`.

Diese Bibliothek ist spezialisiert auf RS485-Sensoren und kann für ähnliche Modbus-Geräte angepasst werden.

### myLogging.h - Logging Utility für Arduino

#### Übersicht
Die Header-Datei `myLogging.h` stellt eine einfache Logging-Utility für Arduino-Projekte bereit, die Nachrichten sowohl an den Serial-Monitor (für Debugging) als auch an ein SSD1306 OLED-Display ausgibt. Sie ermöglicht eine flexible Steuerung der Logging-Ebene und unterstützt verschiedene Ausgabeformate (mit oder ohne Zeilenumbruch, formatiert). Dies ist besonders nützlich für Embedded-Systeme wie ESP32-Boards, wo sowohl serielle Ausgaben als auch visuelle Anzeigen auf einem Display benötigt werden.

Die Utility basiert auf der `ssd1306`-Bibliothek für OLED-Displays und integriert sich nahtlos in Arduino-Sketches.

#### Funktionen und Makros
Die Logging-Funktionalität wird durch Makros bereitgestellt, die je nach Logging-Ebene aktiviert oder deaktiviert werden. Die Ebene wird über das Präprozessor-Makro `#define LOG` gesteuert:

- **LOG = 0**: Kein Logging (alle Makros sind leer).
- **LOG = 1**: Grundlegendes Logging aktiviert.
- **LOG > 1**: Zusätzliches Info-Logging aktiviert.

##### Grundlegendes Logging (aktiv bei LOG > 0)
Diese Makros geben Nachrichten an Serial und OLED aus:
- `logln(...)`: Gibt eine Nachricht mit Zeilenumbruch aus (ähnlich `Serial.println`).
- `logf(...)`: Gibt eine formatierte Nachricht aus (ähnlich `Serial.printf`).
- `log(...)`: Gibt eine Nachricht ohne Zeilenumbruch aus (ähnlich `Serial.print`).

##### Info-Logging (aktiv bei LOG > 1)
Zusätzliche Makros für detaillierte Informationen:
- `infoln(...)`: Info-Nachricht mit Zeilenumbruch.
- `infof(...)`: Formatierte Info-Nachricht.
- `info(...)`: Info-Nachricht ohne Zeilenumbruch.

Alle Makros verwenden das globale `Ssd1306Console`-Objekt `console` für die OLED-Ausgabe und `Serial` für den Monitor.

#### Zeitformat
Ein vordefiniertes Zeitformat ist verfügbar:
- `#define MY_TIME_FORMAT "%4d%02d%02d %02d:%02d:%02d"`: Format für Jahr, Monat, Tag, Stunde, Minute, Sekunde (z.B. für Logging mit Zeitstempeln).

#### Initialisierung
- **setup_myLogging()**: Muss in der `setup()`-Funktion des Arduino-Sketches aufgerufen werden. Initialisiert:
  - Serielle Kommunikation mit 115200 Baud.
  - SSD1306 OLED-Display (128x64 Pixel, I2C-Interface) und setzt eine feste Schriftart (`ssd1306xled_font6x8`).

#### Abhängigkeiten
- `<Arduino.h>`: Für Serial-Funktionen.
- `"ssd1306.h"` und `"ssd1306_console.h"`: Für OLED-Display-Unterstützung (aus der SSD1306-Bibliothek).

#### Verwendung
1. Füge `#include "myLogging.h"` in deinen Sketch ein.
2. Rufe `setup_myLogging()` in `setup()` auf.
3. Verwende die Makros im Code, z.B.:
   ```cpp
   logln("Hallo Welt!");
   infof("Temperatur: %d°C\n", temp);
   ```
4. Passe `#define LOG` an, um die Logging-Ebene zu steuern (z.B. auf 0 setzen für Produktionscode ohne Ausgaben).

#### Hinweise
- Die OLED-Ausgabe erfolgt über die `console`, die automatisch scrollt und formatiert.
- Bei deaktiviertem Logging (LOG = 0) werden die Makros zu No-Ops kompiliert, um Performance zu sparen.
- Sicherstellen, dass das OLED-Display korrekt angeschlossen ist (Standard-I2C-Pins: SDA=21, SCL=22 auf ESP32-Boards wie TTGO LoRa32).

Diese Utility ist ideal für Debugging und Benutzerfeedback in IoT-Projekten mit Displays. Für erweiterte Funktionen (z.B. Datei-Logging) kann sie angepasst werden.

### myButton.h - Button-Bibliothek für Arduino

#### Übersicht
Die Header-Datei `myButton.h` stellt eine einfache Button-Klasse für Arduino-Projekte bereit, die Tastenbetätigungen mit Entprellfunktion (Debounce) behandelt. Sie ermöglicht die Erkennung von Tasten-Druck, Entprellung und -Loslassen, um zuverlässige Eingaben in Embedded-Systemen zu gewährleisten. Dies ist besonders nützlich für ESP32-Boards mit mehreren Buttons, um falsche Auslösungen durch mechanische Schaltvorgänge zu vermeiden.

Die Klasse integriert sich nahtlos in Arduino-Sketches und nutzt die `myLogging.h`-Bibliothek für optionale Debug-Ausgaben.

#### Funktionen und Methoden
Die Button-Funktionalität basiert auf einer State-Machine, die kontinuierlich in der `loop()`-Methode aktualisiert wird. Die Entprellzeit ist konfigurierbar.

##### Konstruktor
- `myButton(byte pin, unsigned long debounceDelay=400)`: Erstellt ein Button-Objekt für den angegebenen Pin. `debounceDelay` gibt die Entprellzeit in Millisekunden an (Standard: 400 ms). Der Pin wird automatisch als INPUT konfiguriert.

##### Öffentliche Methoden
- `boolean iPressed()`: Gibt `true` zurück, wenn der Button gerade gedrückt wurde (sofortige Erkennung).
- `boolean isDebounced()`: Gibt `true` zurück, wenn der Button gedrückt und die Entprellzeit abgelaufen ist.
- `boolean isReleased()`: Gibt `true` zurück, wenn der Button losgelassen wurde (nach Entprellung). Diese Methode setzt den Release-Status zurück, um Mehrfachauslösungen zu vermeiden.
- `void loop()`: Muss regelmäßig aufgerufen werden, um den Button-Status zu aktualisieren. Wird automatisch von den anderen Methoden aufgerufen, kann aber manuell verwendet werden.

##### Geschützte Variablen
- `unsigned long lastPressTime`: Zeitstempel des letzten Drucks (für Entprellung).

#### Abhängigkeiten
- `<Arduino.h>`: Für `digitalRead`, `pinMode` und `millis`.
- `"myLogging.h"`: Für optionale Info-Logs (z.B. `infof` für Debug-Ausgaben).

#### Verwendung
1. Füge `#include "myButton.h"` in deinen Sketch ein.
2. Erstelle ein Button-Objekt, z.B.: `myButton btn(36);`
3. Rufe in `loop()` die Methoden auf, z.B.:
   ```cpp
   if (btn.isReleased()) {
       // Aktion bei Loslassen
   }
   ```
4. Passe die Entprellzeit an, falls nötig: `myButton btn(36, 200);`

#### Hinweise
- Die Klasse geht von einem Pull-up-Widerstand aus (Button zieht auf LOW bei Druck).
- Logs werden nur ausgegeben, wenn `LOG > 0` in `myLogging.h` aktiviert ist.
- Für mehrere Buttons erstelle separate Objekte.
- Sicherstellen, dass `loop()` häufig genug aufgerufen wird, um Eingaben nicht zu verpassen.

Diese Bibliothek ist ideal für einfache Button-Handling in IoT-Projekten und kann bei Bedarf erweitert werden (z.B. für Long-Press-Erkennung).