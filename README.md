<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Diego Cortés — Herramientas locales, sistemas fail-closed y núcleos deterministas" src="./assets/banner-dark.svg" width="100%">
  </picture>

  <br /><br />

  <a href="https://github.com/DiegoCortes07/aether">
    <img src="https://img.shields.io/badge/Aether-v1.1.0-0284C7?style=flat-square&labelColor=0D1117" alt="Aether v1.1.0" />
  </a>
  <a href="https://diegocortes07.github.io/portfolio/">
    <img src="https://img.shields.io/badge/Portafolio-web-0D1117?style=flat-square&labelColor=1F2937" alt="Portafolio web" />
  </a>
  <a href="https://github.com/DiegoCortes07">
    <img src="https://img.shields.io/badge/GitHub-DiegoCortes07-0D1117?style=flat-square&logo=github&logoColor=white&labelColor=1F2937" alt="GitHub DiegoCortes07" />
  </a>
  <!-- Opcional: añade aquí correo de contacto o LinkedIn cuando quieras exponerlos públicamente -->
</div>

<br />

Me interesan los problemas donde **fallar en silencio sale caro**: orquestar agentes de programación en la terminal, automatizar interfaces sin adivinar clics, verificar compatibilidad o pagos sin exponer secretos, y separar la lógica crítica de la interfaz para poder probarla de punta a punta.

> [!TIP]
> **Qué distingue mi trabajo**
> - **Detenerse antes que adivinar (*fail-closed*).** Si un control en pantalla está duplicado, un quórum de nodos no coincide o un parche no aplica limpio, el sistema frena y explica por qué en lugar de continuar con datos dudosos.
> - **Núcleos deterministas y verificables.** Separo reglas, cálculos y simulaciones de la interfaz y de la red para probarlos con tests unitarios, propiedades, controles pareados o sondas reales.
> - **Fricción mínima para probar.** Prefiero demos reproducibles en local sin cuentas obligatorias, llaves pagas ni infraestructura pesada: binarios nativos, SQLite en un archivo, reportes HTML autocontenidos o estado en el fragmento `#` de la URL.

---

## Proyecto insignia

<a href="https://github.com/DiegoCortes07/aether">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/aether-card-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/aether-card-light.svg">
    <img alt="Aether — Centro de mando local en terminal para agentes de programación" src="./assets/aether-card-dark.svg" width="100%">
  </picture>
</a>

Reúne en una terminal las sesiones de **Claude Code, Codex CLI, OpenCode, Antigravity CLI y Gentle Shell**: muestra qué proyecto atiende cada agente, qué archivos cambió, cuál espera respuesta y permite encargar trabajo en *worktrees* de Git aislados antes de integrar nada.

- **Tres límites separados:** observador *headless* (`aether-observer`) con historial local en SQLite, host de pseudoterminales (`PTY`/`ConPTY`) que mantiene procesos vivos aunque cierres la interfaz, y cliente TUI en Rust (`Ratatui` + `Crossterm`).
- **Distribución:** ejecutables nativos para Windows x64 y Linux x64 ([Releases](https://github.com/DiegoCortes07/aether/releases)) y lanzador `npm` (`@diegocortes07/aether`).

---

## Otros proyectos por problema que resuelven

> [!NOTE]
> Los proyectos marcados como **Público** enlazan directo al repositorio. El resto vive hoy en repositorios privados o locales en revisión para publicación.

### Agentes, automatización y verificación de código

| Proyecto | Qué problema resuelve | Cómo está construido y qué lo distingue | Estado |
| :--- | :--- | :--- | :--- |
| **Calco** | Transcribir guías de despacho en papel hacia sistemas web de inventario sin API ni importador, donde un dígito mal tipeado pasa desapercibido. | Agente visual local (`VisionPsy2-850M` con `llama.cpp` + `Playwright`) con separación estricta agente/DOM, doble lectura para detectar manchas y parada obligatoria ante controles duplicados o ambiguos. `TypeScript` · `Node.js` | ![Privado](https://img.shields.io/badge/Privado-30363D?style=flat-square) <!-- https://github.com/DiegoCortes07/hackathon-visionpsy --> |
| **Ratchet** | Saber hasta qué versión de Bittensor SDK 11.x puede subir una subnet antes de que una llamada falle en ejecución aunque la firma no haya cambiado. | Analizador AST en `Python 3.11+` sin dependencias externas cruzado con un registro de 18 sondas sobre 16 versiones reales; genera reporte HTML autocontenido offline, GitHub Action y salida SARIF. | ![Local](https://img.shields.io/badge/Local-7C4D12?style=flat-square) <!-- publicar repo hackathon-bittensor-tools --> |
| **Midnight Arcade** | Rescatar repositorios inactivos con rutas rotas tras mover archivos sin tocar el repositorio original. | Agente de reparación solo-lectura en `Node.js` ESM sin dependencias que lee blobs directo desde Git y valida cada parche con `git apply --check` en un directorio temporal aislado. | ![Privado](https://img.shields.io/badge/Privado-30363D?style=flat-square) <!-- https://github.com/DiegoCortes07/hackathon-hackmas --> |

### Privacidad, pagos y contratos verificables

| Proyecto | Qué problema resuelve | Cómo está construido y qué lo distingue | Estado |
| :--- | :--- | :--- | :--- |
| **Stub** | Demostrar pagos blindados específicos en AnomaPay (BNB Chain) —por ejemplo, para acreditar ingresos— sin revelar el resto del historial ni pedir billetera al receptor. | Sugiere el subconjunto mínimo de pagos en local, firma enlaces transportados en `#` y verifica on-chain mediante quórum *fail-closed* 2-de-3 sobre RPCs independientes. `TypeScript` · `React` · `viem` | ![Local](https://img.shields.io/badge/Local-7C4D12?style=flat-square) <!-- publicar repo hackathon-anomapay --> |
| **Vuelve** | Evitar que el silencio del arrendador retenga depósitos de garantía de arriendo en América Latina. | Programa en `Rust` / `Anchor` (Solana) con plazos ejecutables por cualquiera, garantía del 10% del arrendador penalizada ante reclamos rechazados y núcleo aritmético probado con `proptest` y `LiteSVM`. `Solana` · `React` | ![Local](https://img.shields.io/badge/Local-7C4D12?style=flat-square) <!-- publicar repo hackathon-solana-latam --> |

### Análisis táctico, datos y simulación determinista

| Proyecto | Qué problema resuelve | Cómo está construido y qué lo distingue | Estado |
| :--- | :--- | :--- | :--- |
| [**Hackadisc**](https://github.com/DiegoCortes07/Hackadisc2026) | Seguimiento de KPIs, metas, cobranza y pronósticos comerciales con control de si el modelo realmente acierta mes a mes. | **2° lugar en Hackadisc 2026.** ETL re-ejecutable de Excel a `SQLite` en un solo archivo sin servidor, vistas por rol y panel de rendición de cuentas frente a ventas reales. `Python` · `FastAPI` · `Next.js` | ![Público](https://img.shields.io/badge/P%C3%BAblico-1F6F43?style=flat-square) |
| **FLINCH** | Distinguir rotaciones defensivas reales de ruido en partidas de VALORANT para preparar planes anti-strat verificables. | Motor en `Kotlin 2.3` (`Gradle`) + interfaz `React`/`TypeScript` con rondas de control pareadas por mapa, reloj y ventaja, además de guardia en CI que impide filtrar datos licenciados. | ![Privado](https://img.shields.io/badge/Privado-30363D?style=flat-square) <!-- https://github.com/DiegoCortes07/cloud9-valorant --> |
| **Endpool** | Planificar series de *Fearless Draft* en League of Legends desde la partida 5 hacia atrás cuando ya se agotaron hasta 40 campeones. | Motor de reglas y análisis sobre 5.251 partidas locales sin API externa, con corte temporal estricto y verificación longitudinal de decisiones bajo presión. `TypeScript` · `React` | ![Privado](https://img.shields.io/badge/Privado-30363D?style=flat-square) <!-- https://github.com/DiegoCortes07/cloud9-lol --> |
| **Same Call** | Juego cooperativo de cabina para dos personas en un solo teclado donde dos aviones de papel unidos por una cuerda deben coordinarse en voz alta. | Simulación determinista a 1/120 s sin DOM ni reloj real (`TypeScript` · `Canvas 2D` · `Web Audio`), sincronización entre pantallas por `BroadcastChannel` y póster compartible por QR en `#` sin servidor. | ![Privado](https://img.shields.io/badge/Privado-30363D?style=flat-square) <!-- https://github.com/DiegoCortes07/cloud9-event-game --> |
| **Hermit Heist** | Juego 3D de sigilo y robo progresivo de caparazones (*The Sandbox: Steal a Game Jam*) con retroalimentación entre intentos. | Simulación desacoplada del render (`Three.js` / Sandbox Studio) que permite pruebas *headless* en QUnit y un bot capaz de completar partidas enteras. `TypeScript` | ![Privado](https://img.shields.io/badge/Privado-30363D?style=flat-square) <!-- https://github.com/DiegoCortes07/hackathon-the-sandbox --> |

---

## Herramientas habituales

| Área | Tecnologías que uso en producción o prototipos verificados |
| :--- | :--- |
| **Sistemas y CLI** | `Rust` (`Ratatui`, `Crossterm`, `Anchor`) · `Node.js` · `Python 3.11+` · `Kotlin` (JVM 21) · `Git` |
| **Web e interfaces** | `TypeScript` · `React` · `Vite` · `Next.js` · `Astro` · `Canvas 2D` · `Web Audio` · `React Native` / `Expo` |
| **Datos y contratos** | `SQLite` · `FastAPI` · `Express` / `Sequelize` · `Solana` (`@solana/kit`) · `EVM` (`viem`) |
| **Pruebas y verificación** | `Vitest` · `Playwright` · `node:test` · `proptest` / `LiteSVM` · `JUnit` · `QUnit` · `GitHub Actions` |
