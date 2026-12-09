# Gondosystems

[English](https://github.com/gondosystems) | **Português**

Software de estação de controlo terrestre para drones — desenvolvido em
Qt 6, QML e MAVLink.

Uma estação de controlo terrestre (GCS) multiplataforma para drones
compatíveis com MAVLink e aeronaves personalizadas. Uma única base de
código para Android, iOS e desktop.

## Monitorização da vida selvagem e conservação

Um caso de uso central deste GCS são as operações de campo de conservação
no Zambeze:

- **Patrulhas anti-caça furtiva** — grelhas de patrulha por waypoints sobre
  áreas de alto risco
- **Contagem aérea de animais** — transectos sistemáticos para estimativas
  populacionais
- **Monitorização de pontos de água** — voos de observação programados na
  época seca
- **Rastreio de animais com radiocoleira** — voo guiado até às coordenadas
  do farol
- **Resposta rápida** — investigação FPV manual de relatórios de fiscais

As realidades do terreno orientam o design: mapas offline (sem cobertura
de rede no mato), MAVLink através de modems rádio de longo alcance,
pipeline de vídeo compatível com câmara térmica e registo de voos tlog
para relatórios pós-missão.

## Projetos

| Projeto | Descrição | Estado |
|---------|-----------|--------|
| **gondosystems-gcs** | Estação de controlo terrestre em Qt 6 / QML: HUD FPV, sticks virtuais, planeamento de missões, telemetria, arquitetura de adaptadores de protocolo (MAVLink primeiro) | Em desenvolvimento |

## Código aberto em que nos baseamos

- [mavlink/mavlink](https://github.com/mavlink/mavlink) — o protocolo
- [ArduPilot/ardupilot](https://github.com/ArduPilot/ardupilot) — stack de
  voo + simulador SITL
- [mavlink/qgroundcontrol](https://github.com/mavlink/qgroundcontrol) —
  arquitetura de referência para GCS
- [qt](https://www.qt.io) — Qt 6 / QtQuick / QtLocation

## Stack

Qt 6 · QML · C++17 · CMake/Ninja · MAVLink (common + ardupilotmega) · GStreamer

## Contribuir

Abra um issue ou discussão em qualquer repositório. O GCS está em fase
inicial de desenvolvimento — a arquitetura de adaptador simulado permite
construir e testar toda a interface sem hardware.
