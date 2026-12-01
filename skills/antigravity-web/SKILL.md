---
name: antigravity-web
description: Úsala cuando vayas a trabajar con la versión web de Google Antigravity (Remote Agents / Remote Conversations) en los proyectos de Pablo: lanzar o supervisar una sesión de código en la nube, elegir modelo, cuidar la cuota o montar un proyecto remoto. Trae el mapa del entorno, la estrategia de modelos y las reglas de la casa.
---

# Antigravity web: entorno, modelos y estrategia

La versión web vive en **antigravity.google.com/remote** y tiene dos modos:
**Remote Conversations** (los agentes corren en la nube de Google, conectados
a repos de GitHub, Drive o archivos subidos; el computador del humano puede
estar apagado) y **Remote Control** (maneja la app de escritorio en el PC del
humano; exige que esté encendido). El modo por defecto de trabajo es
**Remote Conversations**.

## El entorno (verificado el 2026-12-01 en la cuenta AI Pro de Pablo)

- **Proyectos remotos:** cada proyecto monta *Resources* (repos de GitHub,
  Drive, archivos) en la nube; tiene un script de entorno (*Environment setup
  script*) que conviene llenar (p. ej. `npm ci && npm run build`) para no
  reinstalar dependencias en cada sesión.
- **Plugins (Customizations):** GitHub está instalado; el Marketplace ofrece
  Google Workspace (Docs, Sheets, Slides, Drive, Calendar, Gmail). Instala
  solo lo que la tarea necesite, con aprobación del humano.
- **Menú «/» (skills de fábrica):** `goal`, `plan`, `grill-me`, `teamwork`,
  `env-setup`, `generative_ui`, `github`, `migrate-workflows`,
  `web-app-development`. `/plan` y `/grill-me` se usan sin instalar nada.
- **Contexto:** «Add context» adjunta Files, Folder y menciones (@). Adjunta
  los archivos exactos en vez de dejar que el agente explore todo el repo.
- **Personalización de un proyecto (en el repo):** la ruta canónica es
  `.agents/` — `.agents/skills/<nombre>/SKILL.md`, `.agents/rules/*.md`,
  `AGENTS.md` y `GEMINI.md` (siempre activos), `.agents/mcp_config.json`.
  El formato legado `.agent/` todavía se lee.

## Modelos y cómo combinarlos

| Modelo | Niveles de pensamiento | Para qué |
|---|---|---|
| Gemini 4 Neon | Low / Medium / High / Extra | El caballo de batalla: Medium para el trabajo normal, High para implementación multifichero, depuración difícil y arquitectura |
| Gemini 4 Carbon | Low / Medium / High | Razonador profundo alterno (sistemas distribuidos, concurrencia, migraciones entre repos) |
| Gemini 4 Hydrogen | Low / Medium / High / Extra | Lo rápido y mecánico: andamiaje, pruebas unitarias de funciones definidas, documentación, scripts, limpieza |
| Claude Sonnet 5.5 | Low / Medium / High | Segunda opinión y revisión cuidadosa — gasta de la *otra* bolsa de cuota |
| Claude Opus 5.5 | Low / Medium / High | Solo la revisión o el razonamiento más difícil; es el más caro por paso |

**La combinación que rinde:** planear con Neon High (o `/plan`), ejecutar con
Neon Medium, y cerrar lo mecánico con Hydrogen. El nivel de pensamiento es un
dial de presupuesto: Medium es el defecto sano; Low para ediciones rápidas;
High cuando hay ambigüedad real; Extra solo para el paso de razonamiento más
duro de la tarea, nunca como ajuste permanente. La documentación de Google
describe además un modo **Orchestrator** (planificador fuerte + ejecutor
rápido en la misma conversación, con menos tokens que el planificador solo)
como el defecto recomendado para el desarrollo diario multifichero; si tu
interfaz lo ofrece, úsalo para construir.

## La cuota: dos bolsas y una regla

- Hay **dos bolsas separadas** (se ven en el selector de modelo → *View
  Usage*): **modelos Gemini** y **modelos Claude y GPT**. Cada una tiene un
  límite **semanal** y un límite de **cinco horas** que se renueva cada 5 h.
  Gastar de una no toca la otra: si una está baja, cambia de familia o espera
  la renovación de 5 horas.
- Google no publica cifras: el consumo **se correlaciona con la cantidad de
  trabajo que hace el agente** (pasos, herramientas, reintentos). Lo caro no
  es el prompt largo: es la sesión larga que deambula.
- Economía sin perder calidad: (1) revisa *View Usage* antes de una corrida
  larga; (2) acota la tarea con el prompt de 4 partes (abajo); (3) planifica
  y aprueba antes de ejecutar — corregir el plan es lo más barato que hay;
  (4) detén pronto la corrida que se desvía y relanza con mejor brief, en vez
  de dejarla terminar mal; (5) adjunta los archivos exactos y nombra lo que
  NO debe tocarse; (6) lo permanente va en `AGENTS.md` y las skills, no
  repetido en cada prompt; (7) una tarea sustancial por conversación.
- Los excesos pagados (AI credits) jamás se activan sin aprobación expresa
  del humano.

## Permisos: la regla de la casa

Los presets son **Request Review** (todo comando pide aprobación), **Default**
(pregunta antes de lo sensible) y **Turbo** (todo corre sin restricciones ni
sandbox). La regla de Pablo (decisión del 2026-12-01): **`/plan` antes de
implementar, siempre**; el preset es **Turbo cuando opera su agente
orquestador** (él pide, supervisa y verifica en GitHub, que es donde vive el
control) y **Request Review cuando operan personas o nadie supervisa**. El
trabajo va siempre en rama propia del agente; **nadie fusiona a `main` desde
Antigravity** ni toca despliegues de producción.

## El prompt de 4 partes (fórmula oficial de Google)

1. **Objetivo** — cómo se ve «terminado».
2. **Alcance e insumos** — archivos, módulos y recursos exactos.
3. **Restricciones** — stack, lo que no se toca, reglas del proyecto.
4. **Verificación** — una comprobación ejecutable (build, pruebas, un caso
   conocido con su resultado esperado).

Cierra siempre con la verificación: un agente que puede comprobarse a sí
mismo gasta menos turnos en correcciones. Y la regla de oro de la casa:
**si un dato no está en el proyecto ni en una fuente citable, se pregunta —
no se inventa.**
