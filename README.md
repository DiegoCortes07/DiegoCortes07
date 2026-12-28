# Diego Cortés

Construyo **herramientas locales, sistemas de verificación y productos interactivos** en Rust, TypeScript, Python y Kotlin.

Me interesan los problemas donde fallar en silencio sale caro: orquestar agentes de programación en la terminal, automatizar interfaces sin adivinar clics, verificar compatibilidad o pagos sin exponer secretos, y separar la lógica crítica de la interfaz para poder probarla de punta a punta.

[Portafolio web](https://diegocortes07.github.io/portfolio/) · [Aether](https://github.com/DiegoCortes07/aether) · [GitHub](https://github.com/DiegoCortes07)
<!-- Opcional: añade aquí correo de contacto o LinkedIn cuando quieras exponerlos públicamente -->

---

## Qué distingue mi trabajo

- **Detenerse antes que adivinar (*fail-closed*).** Si un control en pantalla está duplicado, un quórum de nodos no coincide o un parche no aplica limpio, el sistema frena y explica por qué en lugar de continuar con datos dudosos.
- **Núcleos deterministas y verificables.** Separo reglas, cálculos y simulaciones de la interfaz y de la red para probarlos con tests unitarios, propiedades, controles pareados o sondas reales.
- **Fricción mínima para probar.** Prefiero demos reproducibles en local sin cuentas obligatorias, llaves pagas ni infraestructura pesada: binarios nativos, SQLite en un archivo, reportes HTML autocontenidos o estado en el fragmento `#` de la URL.

---

## Proyecto insignia

### [Aether](https://github.com/DiegoCortes07/aether) — Centro de mando local para agentes de programación

Reúne en una interfaz de terminal (TUI) las sesiones de **Claude Code, Codex CLI, OpenCode, Antigravity CLI y Gentle Shell**. Permite ver qué proyecto atiende cada agente, qué archivos cambió, qué sesión espera respuesta y encargar trabajo en *worktrees* de Git aislados antes de integrar nada.

- **Arquitectura separada en tres límites:** observador *headless* (`aether-observer`) con historial local en SQLite, host de pseudoterminales (`PTY`/`ConPTY`) que mantiene procesos vivos aunque cierres la interfaz, y cliente TUI en Rust (`Ratatui` + `Crossterm`).
- **Capacidades integradas:** coordinación de *worktrees* (`aether-worktrees`), puente MCP, lectura de historial desacoplada y control de escritorio aislado.
- **Distribución:** ejecutables nativos para Windows x64 y Linux x64 ([Releases](https://github.com/DiegoCortes07/aether/releases)) y lanzador `npm` (`@diegocortes07/aether`).

`Rust` · `Ratatui` · `Crossterm` · `PTY / ConPTY` · `SQLite` · `Git worktrees` · `MCP`

---

## Otros proyectos por problema que resuelven

> Los proyectos marcados como *público* enlazan directo al repositorio. El resto existe hoy en repositorios privados o locales y está en revisión para publicación.

### Agentes, automatización y verificación de código

| Proyecto | Qué problema resuelve | Cómo está construido y qué lo distingue | Estado |
| :--- | :--- | :--- | :--- |
| **Calco** | Transcribir guías de despacho en papel hacia sistemas web de inventario sin API ni importador, donde un dígito mal tipeado pasa desapercibido. | Agente visual local (`VisionPsy2-850M` con `llama.cpp` + `Playwright`) con separación estricta agente/DOM, doble lectura para detectar manchas y parada obligatoria ante controles duplicados o ambiguos. `TypeScript` · `Node.js` | Privado <!-- https://github.com/DiegoCortes07/hackathon-visionpsy --> |
| **Ratchet** | Saber hasta qué versión de Bittensor SDK 11.x puede subir una subnet antes de que una llamada falle en ejecución aunque la firma no haya cambiado. | Analizador AST en `Python 3.11+` sin dependencias externas cruzado con un registro de 18 sondas sobre 16 versiones reales; genera reporte HTML autocontenido offline, GitHub Action y salida SARIF. | Local <!-- publicar repo hackathon-bittensor-tools --> |
| **Midnight Arcade** | Rescatar repositorios inactivos con rutas rotas tras mover archivos sin tocar el repositorio original. | Agente de reparación solo-lectura en `Node.js` ESM sin dependencias que lee blobs directo desde Git y valida cada parche con `git apply --check` en un directorio temporal aislado. | Privado <!-- https://github.com/DiegoCortes07/hackathon-hackmas --> |

### Privacidad, pagos y contratos verificables

| Proyecto | Qué problema resuelve | Cómo está construido y qué lo distingue | Estado |
| :--- | :--- | :--- | :--- |
| **Stub** | Demostrar pagos blindados específicos en AnomaPay (BNB Chain) —por ejemplo, para acreditar ingresos— sin revelar el resto del historial ni pedir billetera al receptor. | Sugiere el subconjunto mínimo de pagos en local, firma enlaces transportados en `#` y verifica on-chain mediante quórum *fail-closed* 2-de-3 sobre RPCs independientes. `TypeScript` · `React` · `viem` | Local <!-- publicar repo hackathon-anomapay --> |
| **Vuelve** | Evitar que el silencio del arrendador retenga depósitos de garantía de arriendo en América Latina. | Programa en `Rust` / `Anchor` (Solana) con plazos ejecutables por cualquiera, garantía del 10% del arrendador penalizada ante reclamos rechazados y núcleo aritmético probado con `proptest` y `LiteSVM`. `Solana` · `React` | Local <!-- publicar repo hackathon-solana-latam --> |

### Análisis táctico, datos y simulación determinista

| Proyecto | Qué problema resuelve | Cómo está construido y qué lo distingue | Estado |
| :--- | :--- | :--- | :--- |
| [**Hackadisc**](https://github.com/DiegoCortes07/Hackadisc2026) | Seguimiento de KPIs, metas, cobranza y pronósticos comerciales con control de si el modelo realmente acierta mes a mes. | **2° lugar en Hackadisc 2026.** ETL re-ejecutable de Excel a `SQLite` en un solo archivo sin servidor, vistas por rol y panel de rendición de cuentas frente a ventas reales. `Python` · `FastAPI` · `Next.js` | Público |
| **FLINCH** | Distinguir rotaciones defensivas reales de ruido en partidas de VALORANT para preparar planes anti-strat verificables. | Motor en `Kotlin 2.3` (`Gradle`) + interfaz `React`/`TypeScript` con rondas de control pareadas por mapa, reloj y ventaja, además de guardia en CI que impide filtrar datos licenciados. | Privado <!-- https://github.com/DiegoCortes07/cloud9-valorant --> |
| **Endpool** | Planificar series de *Fearless Draft* en League of Legends desde la partida 5 hacia atrás cuando ya se agotaron hasta 40 campeones. | Motor de reglas y análisis sobre 5.251 partidas locales sin API externa, con corte temporal estricto y verificación longitudinal de decisiones bajo presión. `TypeScript` · `React` | Privado <!-- https://github.com/DiegoCortes07/cloud9-lol --> |
| **Same Call** | Juego cooperativo de cabina para dos personas en un solo teclado donde dos aviones de papel unidos por una cuerda deben coordinarse en voz alta. | Simulación determinista a 1/120 s sin DOM ni reloj real (`TypeScript` · `Canvas 2D` · `Web Audio`), sincronización entre pantallas por `BroadcastChannel` y póster compartible por QR en `#` sin servidor. | Privado <!-- https://github.com/DiegoCortes07/cloud9-event-game --> |
| **Hermit Heist** | Juego 3D de sigilo y robo progresivo de caparazones (*The Sandbox: Steal a Game Jam*) con retroalimentación entre intentos. | Simulación desacoplada del render (`Three.js` / Sandbox Studio) que permite pruebas *headless* en QUnit y un bot capaz de completar partidas enteras. `TypeScript` | Privado <!-- https://github.com/DiegoCortes07/hackathon-the-sandbox --> |

---

## Herramientas habituales

| Área | Tecnologías que uso en producción o prototipos verificados |
| :--- | :--- |
| **Sistemas y CLI** | Rust (`Ratatui`, `Crossterm`, `Anchor`), Node.js, Python 3.11+, Kotlin (JVM 21), Git |
| **Web e interfaces** | TypeScript, React, Vite, Next.js, Astro, Canvas 2D, Web Audio, React Native / Expo |
| **Datos y contratos** | SQLite, FastAPI, Express / Sequelize, Solana (`@solana/kit`), EVM (`viem`) |
| **Pruebas y verificación** | Vitest, Playwright, `node:test`, `proptest` / `LiteSVM`, JUnit, QUnit, GitHub Actions |
