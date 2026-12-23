<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# ⚔️ Nexus Battles VI — Combat

**El motor de batalla: salas, turnos, azar verificable, chat en vivo e inteligencia artificial.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/MongoDB-datos-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB datos" />
<img src="https://img.shields.io/badge/ONNX%20Runtime-IA-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX Runtime IA" />
<img src="https://img.shields.io/badge/Pruebas-235%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 235 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Ana elige a su rival, lanza un golpe crítico y gana la batalla" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [🎲 El azar](#-el-azar) · [🤖 La IA](#-la-ia) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Combat es el servicio detrás de **Jugar Online**. Es el **único lugar del juego donde existen las reglas de combate**: si una misión o un torneo necesitan resolver una pelea, se la piden a él.

|                 |                                                                       |
| --------------- | --------------------------------------------------------------------- |
| 🚪 **Salas**    | Jugador vs Jugador en 1v1, 2v2 y 3v3, y Jugador vs Máquina en 1v1     |
| ⏱️ **Turnos**   | 30 segundos por turno y 6 minutos por batalla                         |
| 🗡️ **Acciones** | Ataque básico, habilidades y épicas, con Poder y recarga              |
| 🏁 **Final**    | Por eliminación, por desconexión (30 s para volver) o por tiempo      |
| 💰 **Premios**  | Apuestas de créditos, cofres y objetos del rival                      |
| 💬 **Chat**     | En el lobby y en cada sala, con filtro de lenguaje ofensivo           |
| 🤖 **IA**       | Rival automático, y un ciclo completo para entrenar y evaluar modelos |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/lobby.gif" alt="Creación de una sala y mensaje en el chat" /><br /><sub>Crear sala y chatear</sub></td>
<td align="center" width="50%"><img src="docs/media/arena-3v3.webp" alt="Batalla 3 contra 3" /><br /><sub>Arena 3 vs 3</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="docs/media/sala.webp" alt="Sala de espera con dos equipos" /><br /><sub>Sala de espera</sub></td>
<td align="center" width="50%"><img src="docs/media/victoria.webp" alt="Resultado con créditos, cofre y apuesta ganada" /><br /><sub>Resultado y premios</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni MongoDB, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + WebSocket"| entrada
  otros["🗺️ Missions<br/>🏆 Tournament"] -->|"HTTP firmado (HMAC)"| entrada
  subgraph combat["⚔️ Combat"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>reglas de batalla"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> mongo[("MongoDB")]
  salida -->|"reservas y premios"| externos["🎒 Player-Inventory<br/>💰 Wallet · 📚 Catalog"]
```

**Qué pasa cuando atacas**

```mermaid
sequenceDiagram
  actor J as Jugador
  participant C as Combat
  participant D as MongoDB
  actor R as Rival
  J->>C: attack + commandId
  C->>C: valida turno y objetivo
  C->>C: resuelve ataque, defensa y azar
  C->>D: guarda la nueva versión de la batalla
  C-->>J: evento con número de secuencia
  C-->>R: el mismo evento
```

- El cliente **envía intenciones, nunca resultados**.
- Primero se guarda y **después** se avisa: nadie ve un golpe que no quedó registrado.
- Repetir un `commandId` devuelve el mismo resultado, así que un reintento no golpea dos veces.
- Al reconectar se retoma desde el último evento recibido.
- El WebSocket se abre con un **ticket de un solo uso** que dura 30 segundos; el token de sesión no viaja por él.

## 🎲 El azar

Todo número aleatorio nace en el servidor y sigue el mismo camino:

```mermaid
flowchart LR
  a["Mersenne Twister<br/>MT19937"] --> b["Box-Müller<br/>distribución normal"] --> c["Índice<br/>1 a 8000"] --> d["Tabla de efectos<br/>del héroe"] --> e["Normal · crítico · resistido<br/>evadido · escape · sin daño"]
```

Cada tipo de héroe tiene su propia tabla de 8000 filas, y subir la probabilidad de crítico mueve filas dentro de ella. La misma semilla reproduce la misma secuencia: así se prueban las batallas. Detalle en [motor pseudoaleatorio](docs/hu-24-randomness-engine.md) y [tabla de efectos](docs/hu-25-effect-control-table.md).

## 🤖 La IA

El rival de Jugador vs Máquina decide con **reglas**. Además construimos el ciclo completo para que una red neuronal pudiera sustituirlo:

```mermaid
flowchart LR
  p["Decisiones de<br/>batallas"] --> t["Maestro MCTS<br/>128 simulaciones"] --> e["Entrenamiento<br/>PyTorch"] --> o["Modelo<br/>ONNX"] --> v{"¿Supera los<br/>umbrales?"}
  v -->|"sí"| act["Se activa"]
  v -->|"no"| rec["Se rechaza"]
```

La evaluación enfrentó cuatro políticas en **1392 combates acelerados** con el motor real y las mismas semillas:

| Enfrentamiento         | Combates | Gana la primera | Gana la segunda | Sin terminar |
| ---------------------- | :------: | :-------------: | :-------------: | :----------: |
| MCTS vs reglas         |    64    |     **48**      |        8        |      8       |
| MCTS vs azar           |    64    |     **37**      |       19        |      8       |
| MCTS vs red neuronal   |    64    |     **41**      |       16        |      7       |
| Red neuronal vs reglas |   400    |     **232**     |       116       |      52      |
| Red neuronal vs azar   |   400    |       160       |     **231**     |      9       |
| Reglas vs azar         |   400    |       53        |     **290**     |      57      |

> [!IMPORTANT]
> **La red neuronal no llegó a producción, y es el resultado correcto.** Se entrenó con pocos datos sintéticos, pensados para probar el proceso, y perdió contra el azar. En la prueba de extremo a extremo, la promoción automática la rechazó: no alcanzó el 60 % de victorias exigido contra el azar y dejó combates sin terminar. No bajamos el umbral para que pasara.

Los datos completos están en la [evidencia de la evaluación](docs/evidence/en-036-5-full-run-20261007/summary.md) y en la [prueba de aprendizaje continuo](docs/en-037-continuous-learning-e2e.md).

## 🔧 Cómo se hizo

Combat nació en el segundo sprint a cargo de **Team Alfa**. Cada regla salió del documento oficial del juego y de su historia de usuario; las dudas las resolvía el Product Owner.

**Lo que se complicó**

- **Cofres que nunca llegaban.** Se quedaban atascados porque Combat enviaba un identificador legible y el inventario exigía un UUID. Peor aún: trataba ese rechazo como un fallo pasajero y reintentaba sin fin. Se corrigieron el identificador y los reintentos.
- **Una base sin migrar.** El servicio respondía sano en producción mientras su base no tenía aplicadas las migraciones 002 a 011. Que un contenedor diga «healthy» no demuestra que el producto funcione.
- **Una prueba con fecha de caducidad.** Un test comparaba con una fecha fija y empezó a fallar solo, días después de integrarse.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni MongoDB:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Combat.git
cd Nexus-Battle-Combat
npm ci
npm run build
npm start
```

|                         |                                             |
| ----------------------- | ------------------------------------------- |
| Documentación de la API | <http://localhost:3006/api/docs>            |
| Estado del servicio     | <http://localhost:3006/api/health/ready>    |
| Salas abiertas          | <http://localhost:3006/api/v1/combat/rooms> |

Solo con este servicio puedes explorar la API y crear salas. Para jugar una batalla necesita los perfiles de héroe de [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory).

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # MongoDB real con Testcontainers; requiere Docker
npm run test:perf       # latencia del chat; requiere Docker
```

El CI ejecuta además el entrenamiento en Python y una evaluación corta de las políticas de IA.

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Batalla, turnos, efectos y premios, sin dependencias
├── application/     Casos de uso, puertos y políticas de decisión
├── adapters/        HTTP, WebSocket, MongoDB y clientes de otros servicios
├── evaluation/      Combates acelerados para comparar políticas
└── infrastructure/  Configuración, modelos de IA y arranque
ai/                  Datos, entrenamiento y exportación a ONNX (Python 3.13)
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): cada historia, contratos y configuración
- [Arquitectura](docs/architecture.md) · [Turnos](docs/hu-17-turn-order.md) · [Ataque y defensa](docs/hu-20-attack-resolution.md) · [Habilidades](docs/hu-19-skills.md) · [Chat](docs/hu-13-chat.md)
- [Maestro MCTS](docs/en-036-mcts-teacher.md) · [Entrenamiento](docs/en-036-neural-training.md) · [Evaluación](docs/en-036-ai-evaluation.md) · [Promoción](docs/en-037-automatic-model-promotion.md)
- [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, segundo factor y roles   | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | **Combat** ← estás aquí                                                    | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, moderación y sanciones        | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/Richard117297"><img src="https://github.com/Richard117297.png?size=120" width="64" alt="Richard117297" /><br /><sub><b>Richard117297</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/MEDINAX-JUAN"><img src="https://github.com/MEDINAX-JUAN.png?size=120" width="64" alt="MEDINAX-JUAN" /><br /><sub><b>MEDINAX-JUAN</b></sub></a><br /><sub>Team Beta</sub></td>
<td align="center" width="140"><a href="https://github.com/juanpa-arenas-upb"><img src="https://github.com/juanpa-arenas-upb.png?size=120" width="64" alt="juanpa-arenas-upb" /><br /><sub><b>juanpa-arenas-upb</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/StonksUp"><img src="https://github.com/StonksUp.png?size=120" width="64" alt="StonksUp" /><br /><sub><b>StonksUp</b></sub></a><br /><sub>Team Alfa</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Combat** is the battle engine of Nexus Battles VI, a browser RPG built by students at Universidad Pontificia Bolivariana, Colombia. It is the only place in the game where combat rules exist.

- **Server authority:** clients send intentions; the server validates, resolves, stores and only then broadcasts over WebSocket. Retrying a command never hits twice.
- **Verifiable randomness:** Mersenne Twister → Box-Müller → an 8000-row effect table per hero type, reproducible from a seed.
- **An honest AI pipeline:** an MCTS teacher labels decisions, PyTorch trains a model and ONNX Runtime serves it. In 1,392 accelerated battles MCTS beat every other policy, while the neural model lost to random play. In an end-to-end run the promotion gate **rejected** the candidate, so the rule-based opponent stayed in production.
- **Clean + Hexagonal**, 235 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3006/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                               | Data / tech     |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees        | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, second factor and roles | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory         | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office     | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout        | PostgreSQL      |
| ⚔️  | **Combat** ← you are here                                                  | Turn-based battles, chat and combat AI     | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards         | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments             | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid                | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes                  | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, moderation and sanctions         | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                   | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM          | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment    | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum            | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
