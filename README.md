# Carpeta de Skills del Diplomado de IA — TMS Colombia

Esta carpeta es la **única fuente de verdad** del conocimiento de trabajo del curso.
Contiene *skills*: archivos de texto (Markdown) con las reglas, el contexto y los
pasos que cualquier agente de IA debe seguir para trabajar bien en este proyecto.
La leen igual Antigravity, Claude Code, Codex, Gemini CLI o cualquier modelo al
que se le pase el texto.

## Qué hay aquí

```
skills_grupo/
├── AGENTS.md          ← reglas generales (lo leen Antigravity, Codex y otros)
├── CLAUDE.md          ← apuntador para Claude Code
├── GEMINI.md          ← apuntador para Gemini CLI
├── skills/            ← las 7 skills del curso, una carpeta por skill
│   ├── contexto-tms/
│   ├── plan-antes-de-codigo/
│   ├── ficha-del-modulo/
│   ├── verificacion-caso-conocido/
│   ├── disciplina-git/
│   ├── datos-demo-unicamente/
│   └── entrega-documentada/
└── antigravity/
    └── .agents/       ← equivalente para Antigravity: reglas + workflows
        ├── rules/
        └── workflows/   ← se invocan con /plan, /ficha, /verificar
```

## Cómo se usa

1. **Copia esta carpeta dentro del repo de tu proyecto** (o clónala junto a él).
2. Abre tu herramienta de IA **desde la raíz del proyecto**: ella sola encuentra
   `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` según cuál uses.
3. En **Antigravity**: copia la carpeta `.agents/` (dentro de `antigravity/`) a la raíz de tu proyecto. Las
   reglas se aplican solas y los workflows se invocan escribiendo `/plan`,
   `/ficha` o `/verificar` en el chat.
4. Cuando el agente necesite una skill, la lee de `skills/<nombre>/SKILL.md`.
   Tú también puedes pedírsela por nombre: «aplica la skill ficha-del-modulo».

## Las 3 reglas de oro de esta carpeta

1. **No se duplica.** Si una regla cambia, se cambia aquí, en un solo lugar, y se
   sube el cambio a Git. Nada de copias viejas circulando por WhatsApp.
2. **La descripción manda.** Cada `SKILL.md` empieza con una descripción que dice
   *cuándo* se usa. Si el agente no activa una skill, casi siempre es porque esa
   descripción está mal escrita, no porque el modelo «no entendió».
3. **Corto manda.** El `SKILL.md` es el índice y los pasos; el detalle pesado va
   en archivos aparte dentro de la misma carpeta de la skill. Un archivo gigante
   hace que el modelo se pierda.

## Qué NO va aquí

- Datos reales de empresas, vehículos, conductores o clientes. **Solo datos demo.**
- Contraseñas, tokens o claves de ningún servicio.
- Código del proyecto: eso va en el repo del TMS, no en la carpeta de skills.

---
Diplomado de IA — construir software funcional con IA. El TMS es el vehículo;
las skills son el conocimiento que no se pierde entre sesiones.
