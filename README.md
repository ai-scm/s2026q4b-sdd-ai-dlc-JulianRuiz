# Mapa mental: TDD · BDD · SDD vs AI-DLC

Diagrama en draw.io que resume las lecturas para iniciar el día sobre **TDD**, **BDD**, **SDD** y **AI-DLC** (AI-Driven Development Lifecycle) y responde **cuándo usaría una u otra alternativa**.

> **Este mapa es un resumen del documento que pide la actividad:** las lecturas para iniciar el día sobre TDD, BDD, SDD y AI-DLC. Se basa **solo** en tres fuentes: la charla *TDD → BDD → SDD* (Layne Granados, SHIFT), la introducción del blog de AWS *AI-Driven Development Life Cycle: Reimagining Software Engineering* y el paper *AI-Driven Development Lifecycle (AI-DLC) Method Definition*, estos dos últimos de Raja SP (AWS).

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Mapa mental TDD BDD SDD AI-DLC.drawio` | El diagrama editable (3 páginas) |
| `README.md` | Este archivo |

## Cómo abrir el diagrama

- **Web:** [app.diagrams.net](https://app.diagrams.net) → *File → Open from → Device* → selecciona el `.drawio`.
- **VS Code:** instala la extensión *Draw.io Integration* (`hediet.vscode-drawio`) y abre el archivo.
- **draw.io Desktop:** doble clic sobre el archivo.

Las páginas se cambian con las pestañas de abajo. Para exportar: *File → Export as → PNG / SVG / PDF*.

## Páginas del diagrama

Las tres páginas son mapas mentales **radiales**: un nodo central con ramas de colores a los lados y una caja por idea, unida a su rama con un conector curvo. Se leen de arriba hacia abajo, primero el lado izquierdo y después el derecho.

| Página | Lectura | Ramas |
|---|---|---|
| **1. Charla TDD-BDD-SDD** | Charla *TDD → BDD → SDD* | Idea central · TDD (2000) · BDD (2003) · SDD (2025) · El taller · Spec Kit (7 pasos) · Para cerrar |
| **2. AI-DLC** | Blog de AWS (introducción) + paper *AI-DLC Method Definition* | Problema y contexto · ¿Qué es AI-DLC? · Los 10 principios · Artefactos y vocabulario · Fases y rituales · Workflow (9 pasos) · Roles y escenarios · Beneficios · Adopción |
| **3. Cuándo usar cuál** | Conclusión | TDD · BDD · SDD · AI-DLC · Low-code / no-code · Cómo se combinan |

## Conclusión en una línea

> No compiten, se apilan: **TDD**, **BDD** y **SDD** cambian *quién traduce* la intención en código (tú en código → tú en prosa → un agente), y **AI-DLC** organiza todo el ciclo de vida de un equipo con la IA al centro, con variantes DDD, BDD o TDD.

## Resumen de cada documento

### 1. Charla *TDD → BDD → SDD* (Layne Granados Mogollón, SHIFT)

La idea central es que **no cambió lo que queremos verificar, sino quién traduce la intención en código**:

- **TDD (2000):** una función, un test, escrito antes del código. Hablas en código y la máquina ejecuta literal lo que escribiste. Ejemplo: `assert(esValida(6) === false)`.
- **BDD (2003):** escenarios *Given / When / Then* en Gherkin. Es casi lenguaje natural, pero Gherkin sigue siendo un parser rígido y tú sigues traduciendo.
- **SDD (2025):** el spec es el contrato. Escribes la intención en prosa, un agente de IA la interpreta y escribe el código y los tests, y tú revisas el resultado, no la sintaxis.

En el taller se construye una app de registro y feedback guardada en CSV con **GitHub Spec Kit**, en 7 pasos: Constitución → Especificación → Clarify → Plan → Tareas → Analyze → Implement. El reflejo nuevo es que, cuando algo sale raro, **se arregla el spec, no el código**. Para cerrar: el test sigue siendo la red de seguridad, el spec es el contrato de intención y la IA es un traductor falible que hay que revisar.

### 2. Blog de AWS: *AI-Driven Development Life Cycle: Reimagining Software Engineering* (Raja SP, introducción)

Hoy la IA se usa de dos formas. Como **asistente**, en tareas sueltas, o de forma **autónoma**, construyendo apps sin humanos. Ninguna de las dos da buenos resultados en velocidad ni en calidad. AI-DLC propone poner a la IA como colaboradora central de todo el ciclo de vida, con dos dimensiones: **la IA ejecuta con supervisión humana** y **el equipo colabora en tiempo real**.

El modelo es simple: la IA crea un plan, pregunta lo que necesita y solo implementa cuando un humano lo valida. El trabajo pasa por tres fases: **Inception** (*Mob Elaboration*), **Construction** (*Mob Construction*) y **Operations**. El contexto queda guardado en el repositorio. Los *sprints* pasan a ser **bolts** (horas o días) y las *épicas* **Units of Work**. Los beneficios son velocidad, innovación, calidad, respuesta al mercado y mejor experiencia del desarrollador.

### 3. Paper: *AI-Driven Development Lifecycle (AI-DLC) Method Definition* (Raja SP, AWS)

Define formalmente el método. Parte del paso de la era *AI-Assisted* a la era *AI-Driven*, en la que **la IA inicia y dirige** el trabajo y **el humano valida y decide**, como en Google Maps: tú fijas el destino y el sistema traza la ruta. Se apoya en **10 principios**, entre ellos reimaginar en lugar de adaptar, integrar el diseño al método (con variantes DDD, BDD o TDD) y mantener al humano como responsable final.

- **Artefactos:** Intent → Units → Bolts → Domain Design → Logical Design → código y tests → Deployment Units.
- **Workflow:** 9 pasos repartidos en Inception, Construction y Operations. Cada paso enriquece el contexto del siguiente.
- **Escenarios:** greenfield (sistema nuevo) y brownfield (sistema existente). En brownfield, la IA primero convierte el código en modelos.
- **Alcance:** sistemas complejos, con varios equipos u organizaciones reguladas. Los sistemas simples quedan mejor con low-code o no-code.
- **Adopción:** se aprende practicando los rituales. El anexo trae prompts en los que la IA siempre escribe un plan y espera aprobación.
