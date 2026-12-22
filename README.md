<div align="center">
  <img src="public/icon-512.png" alt="AgroDrone logo" width="140" />

  # AgroDrone

  **Plataforma autónoma de riego de precisión con telemetría en tiempo real y PWA**

  Sistema de riego agrícola inteligente que integra un hexacóptero diseñado desde cero, sensores de humedad del suelo, datos satelitales NASA SMAP y una Progressive Web App para monitoreo y control remoto en tiempo real.

  > 🏛️ **Presentado en el 20.° Congreso Colombiano de Computación (20CCC 2026)** de la **Sociedad Colombiana de Computación (SCo2)**, en Cartagena de Indias (Escuela Naval de Cadetes "Almirante Padilla").  
  > **Ponencia:** *AgroDrone: Autonomous Precision Irrigation Platform with Real-Time Telemetry and PWA* — [Certificado](certificado-20CCC-ponencia-agrodrone.pdf) · [Verificación oficial](https://miembros.sco2.org/certificados/PUB-EWJM1R5VSX)

  [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
  [![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
  [![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
  [![Webots](https://img.shields.io/badge/Webots-R2023b%2B-E53935?logo=cyberbotics&logoColor=white)](https://cyberbotics.com/)
  [![PWA](https://img.shields.io/badge/PWA-Ready-5A0FC8?logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)
  [![NASA SMAP](https://img.shields.io/badge/NASA-SMAP-0B3D91?logo=nasa&logoColor=white)](https://smap.jpl.nasa.gov/)

</div>

---

## Presentación académica

<div align="center">

**20.° Congreso Colombiano de Computación (20CCC 2026)**  
*Sociedad Colombiana de Computación (SCo2)*

📍 Cartagena de Indias, Colombia — Escuela Naval de Cadetes "Almirante Padilla"

</div>

AgroDrone fue presentado en el **20.° Congreso Colombiano de Computación 2026** de la **Sociedad Colombiana de Computación (SCo2)**, realizado en **Cartagena de Indias** en la **Escuela Naval de Cadetes Almirante Padilla**.

- **Ponencia:** *AgroDrone: Autonomous Precision Irrigation Platform with Real-Time Telemetry and PWA*
- **Certificado de participación:** [Ver PDF](certificado-20CCC-ponencia-agrodrone.pdf)
- **Verificación oficial:** [miembros.sco2.org/certificados/PUB-EWJM1R5VSX](https://miembros.sco2.org/certificados/PUB-EWJM1R5VSX)

> Este hito respalda la validación académica del proyecto en un espacio nacional de divulgación científica en computación.

---

## Vista previa

<div align="center">
  <img src="public/agrodron_dashboard.png" alt="Dashboard de AgroDrone - PWA" width="100%" />
  <p><em>Dashboard de la PWA con telemetría en tiempo real, mapa de zonas y control de misión.</em></p>
</div>

<br/>

<div align="center">
  <img src="public/webots_simulation.png" alt="Simulación de AgroDrone en Webots" width="100%" />
  <p><em>Simulación del hexacóptero AgroDrone en el entorno Webots.</em></p>
</div>

---

## Descripción

**AgroDrone** es una solución de agricultura de precisión que combina simulación robótica, IoT y una interfaz web moderna para automatizar decisiones de riego. El sistema recolecta lecturas de humedad del suelo (simuladas o provenientes de datos satelitales NASA SMAP), las fusiona con la telemetría del dron en un bridge UDP/WebSocket y las presenta en una PWA que permite monitorear zonas de cultivo y enviar comandos de misión en tiempo real.

El proyecto fue desarrollado por el equipo **ACEIS** (Asociación Centro de Estudios de Ingeniería de Sistemas) de la **Universidad Popular del Cesar**.

## Características principales

- **Telemetría en tiempo real:** actualización continua del estado del dron y de las zonas de cultivo.
- **Control autónomo de riego:** activación de misión basada en lógica difusa sobre niveles de humedad.
- **PWA responsive:** interfaz instalable, optimizada para escritorio y móvil.
- **Comunicación bidireccional:** comandos de misión desde la web hacia el controlador del dron.
- **Visualización geoespacial:** mapa interactivo con zonas, estados y niveles de humedad.
- **Integración satelital:** soporte para datos reales de humedad del suelo con **NASA SMAP** y fallback simulado.
- **Simulación robótica:** entorno en **Webots** con un hexacóptero agrícola diseñado para el proyecto.

## Arquitectura del sistema

```text
┌─────────────────┐                                   ┌──────────────────┐    WebSocket (8765)      ┌──────────────┐
│  sensor_nasa.py │ ── UDP 5005 (lectura de suelo) ─► │  udp_websocket   │ ◄──────────────────────► │     PWA      │
│                 │                                   │    _bridge.py    │   (snapshot agregado     │  (Frontend)  │
└─────────────────┘                                   │  (agregador con  │   + comandos de misión)  └──────────────┘
                                                      │     estado)      │
┌─────────────────┐                                   │                  │
│ agrodrone_      │ ── UDP 5005 (drone_telemetry) ──► │                  │
│ controller.py   │ ◄─ UDP 5006 (lecturas + cmds) ──  └──────────────────┘
│ (Webots/Dron)   │
└─────────────────┘
        │
┌───────▼─────────────────────────────────────────────────────────────────┐
│                       Webots Simulation Environment                     │
└─────────────────────────────────────────────────────────────────────────┘
```

El bridge fusiona ambas fuentes (humedad de suelo + telemetría real del dron) en un único snapshot `telemetry_update` (ver [`docs/TELEMETRY.md`](docs/TELEMETRY.md)) y reenvía los comandos de misión enviados por la PWA (`start_mission`, `stop_mission`, `emergency_stop`, `request_status`) al controlador por UDP.

## Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| **Frontend** | React 19, TypeScript, Vite 8, Bootstrap 5, React Bootstrap, Lucide React |
| **PWA** | Vite Plugin PWA, Web Manifest, Service Worker |
| **Backend / Bridge** | Python 3.8+, WebSockets, UDP sockets, asyncio |
| **Datos satelitales** | NASA SMAP, EarthAccess, h5py, NumPy |
| **Simulación** | Webots R2023b+, controlador Python para hexacóptero |
| **Seguridad / Dev** | TLS local con mkcert, variables de entorno, token compartido opcional |

## Estructura del proyecto

```text
AgroDrone/
├── public/                         # Íconos y assets estáticos de la PWA
├── scripts/                        # Bridge, sensores y utilidades Python
│   ├── udp_websocket_bridge.py     # Puente UDP ↔ WebSocket
│   ├── sensor_nasa.py              # Ingesta de datos NASA SMAP / fallback simulado
│   ├── sensor_mock.py              # Sensor simulado
│   ├── set_earthdata_token.py      # Registro seguro del token Earthdata
│   └── measure_bridge_latency.py   # Medición de latencia UDP → WebSocket
├── src/                            # Frontend React + TypeScript
│   ├── components/                 # UI (telemetría, mapa, control de misión, etc.)
│   ├── contexts/                   # Estado global de telemetría
│   ├── hooks/                      # Hooks de consumo de datos
│   ├── lib/                        # Cliente WS, comandos y utilidades
│   └── styles/                     # Estilos globales
├── webots/                         # Simulación robótica
│   ├── controllers/                # Controladores del dron
│   └── worlds/                     # Mundos Webots (AgroDrone2.wbt principal)
├── docs/
│   └── TELEMETRY.md                # Protocolo y formato de telemetría
├── certificado-20CCC-ponencia-agrodrone.pdf
├── package.json
├── requirements.txt
└── README.md
```

## Inicio rápido

### Prerrequisitos

- **Node.js** 20.19+ o 22.12+
- **Python** 3.8+
- **Webots** R2023b+ *(opcional, para la simulación completa)*

### 1. Clonar e instalar dependencias

```bash
git clone https://github.com/MigatoA/AgroDrone.git
cd AgroDrone
npm run setup
```

> `npm run setup` instala dependencias de Python (`requirements.txt`) y de Node.js en un solo paso.

### 2. Ejecutar el sistema

**Terminal 1 — Bridge UDP/WebSocket**

```bash
cd scripts
python udp_websocket_bridge.py
```

**Terminal 2 — Fuente de datos de humedad (NASA SMAP recomendado)**

```bash
cd scripts
python sensor_nasa.py
```

**Terminal 3 — Frontend (PWA)**

```bash
npm run dev -- --host
```

**Terminal 4 — Simulación del dron en Webots (opcional)**

1. Abrir `webots/worlds/AgroDrone2.wbt`.
2. Verificar que el robot **"AgroDrone Hexacopter"** use el controlador `agrodrone_controller.py`.
3. Iniciar la simulación.

La PWA quedará disponible en `http://localhost:3000` (o en la IP local de tu equipo si usas `--host`).

## Configuración de datos NASA SMAP

Para usar datos reales del satélite SMAP:

1. Crea una cuenta y genera un token en [NASA Earthdata](https://urs.earthdata.nasa.gov/home).
2. Instala `keyring` (si no está disponible):
   ```bash
   python -m pip install keyring
   ```
3. Guarda el token de forma segura:
   ```bash
   python scripts/set_earthdata_token.py "TU_TOKEN_AQUI"
   ```

El token se almacena en el servicio `earthdata` (usuario `token`) y `sensor_nasa.py` lo lee automáticamente. Si no hay credenciales o falla la conexión remota, el sistema usa un **fallback simulado** sin interrumpir la telemetría.

## Puertos y comunicación

| Servicio | Puerto | Protocolo | Descripción |
|----------|--------|-----------|-------------|
| Frontend PWA | `3000` | HTTP/HTTPS | Interfaz web |
| Bridge ↔ PWA | `8765` | WebSocket / WSS | Telemetría y comandos |
| Sensores / Dron → Bridge | `5005` | UDP | Entrada de lecturas y telemetría |
| Bridge → Controlador | `5006` | UDP | Reenvío de lecturas y comandos |
| Webots (opcional) | `1999` | TCP | Entorno de simulación |

> Los puertos UDP `5005` y `5006` se separan intencionalmente para evitar conflictos de bind entre el bridge y el controlador.

## Comandos de misión

| Comando | Acción |
|---------|--------|
| `start_mission` | Inicia la misión hacia la zona objetivo |
| `stop_mission` | Detiene la misión y ordena retorno a base |
| `emergency_stop` | Fuerza un descenso seguro inmediato |
| `request_status` | Solicita sincronización inmediata del estado |

## Lógica de decisión de riego

El controlador implementa una activación basada en lógica difusa (ecuaciones del paper): se dispara una misión cuando la pertenencia combinada de humedad seca/muy seca supera el umbral configurado.

```text
μ_dry(h) + μ_very_dry(h) > θ
```

- `θ` actual de implementación: `0.35` (configurado en `scripts/humidity_thresholds.py` para activar riego preventivo).
- La escala de color LV0–LV5 de la interfaz es independiente y se usa solo para visualización.

## Scripts útiles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Inicia el frontend en modo desarrollo |
| `npm run dev -- --host` | Expone el frontend en la red local |
| `npm run build` | Genera build de producción |
| `npm run preview` | Previsualiza el build |
| `npm run setup` | Instala dependencias Python + Node |
| `python scripts/udp_websocket_bridge.py` | Inicia el bridge |
| `python scripts/sensor_nasa.py` | Inicia la fuente de datos NASA/fallback |
| `python scripts/measure_bridge_latency.py --samples 300` | Mide latencia UDP → WebSocket |

## Seguridad y despliegue

- El bridge y el canal UDP están pensados para **demo en red local controlada**.
- Si `AGRODRONE_SHARED_TOKEN` / `VITE_SHARED_TOKEN` están vacíos, el bridge acepta conexiones sin autenticación.
- `VITE_SHARED_TOKEN` se inyecta en el bundle del frontend (no debe tratarse como secreto real en producción).
- Para un despliegue productivo se recomienda autenticación en backend, restricción de red/bind y TLS/WSS con certificados confiables.
- El proyecto incluye soporte para desarrollo local con **mkcert** (ver configuración TLS en el repositorio/historial del proyecto).

## Documentación

- [Protocolo de telemetría](docs/TELEMETRY.md)
- [Certificado de ponencia (20CCC 2026)](certificado-20CCC-ponencia-agrodrone.pdf)
- [Verificación oficial del certificado](https://miembros.sco2.org/certificados/PUB-EWJM1R5VSX)

## Equipo y créditos

Proyecto desarrollado por **ACEIS** (Asociación Centro de Estudios de Ingeniería de Sistemas) de la **Universidad Popular del Cesar**.

**Agradecimientos:**
- Universidad Popular del Cesar / ACEIS
- Sociedad Colombiana de Computación (SCo2)
- NASA SMAP / Earthdata
- Cyberbotics (Webots)

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).

---

<div align="center">
  Hecho con enfoque en agricultura de precisión, simulación robótica y sistemas en tiempo real.
</div>
