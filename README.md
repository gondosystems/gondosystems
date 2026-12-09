# Gondosystems

Software ye ground control station ye drones — yakavakirwa pa Qt 6,
QML ne MAVLink.

Ground control station (GCS) inoshanda pamaplatform akasiyana ye drones
dzino shandisa MAVLink uye airframes dzakagadzirwa nechizvarwa. Codebase
imwe chete inoshanda pa Android, iOS ne desktop.

## Kutarisa uye kuchengetedza mhuka dzesango

Basa guru re GCS iri nderekuita mabasa ekuchengetedza zvipembenene
muZambezi:

- **Mapatrol ekurwisa kupondaura mhuka** — patrol grids pamatunhu
  ane njodzi huru
- **Kuverenga mhuka kubva mudenga** — transect surveys kuti tizive
  huwandu hwemhuka
- **Kutarisa zvisipili nemageza emvura** — ndege dzinoongorora panguva
  yechirimo
- **Kutevera mhuka dzine ma-radio collars** — kutungamirira ku
  coordinates e beacon
- **Mhinduro yekukurumidza** — FPV investigation yemashoko emaranger

Chokwadi chemumunda ndicho chinotungamira dhizaini: map tiles e
offline (hapana network musango), MAVLink pamafuti emaradio anokwira
kure, video pipeline inogona kushandisa thermal camera, uye tlog
flight logging yemaripoti mushure memission.

## Mapurojekiti

| Purojekiti | Tsananguro | Mamiriro |
|------------|------------|----------|
| **gondosystems-gcs** | Qt 6 / QML ground control station: FPV HUD, virtual sticks, mission planning, telemetry, protocol-adapter architecture (MAVLink kutanga) | Ichiri kuvakwa |

## Open source yatinoshandisa

- [mavlink/mavlink](https://github.com/mavlink/mavlink) — protocol
- [ArduPilot/ardupilot](https://github.com/ArduPilot/ardupilot) — flight stack + SITL simulator
- [mavlink/qgroundcontrol](https://github.com/mavlink/qgroundcontrol) — reference GCS architecture
- [qt](https://www.qt.io) — Qt 6 / QtQuick / QtLocation

## Stack

Qt 6 · QML · C++17 · CMake/Ninja · MAVLink (common + ardupilotmega) · GStreamer

## Kubatsira

Vhura issue kana discussion pa chero repo. GCS iri pakuvakwa
kwekutanga — mock-adapter architecture inobvumidza kuvaka nekuyedza
UI yese pasina hardware chaiyo.
