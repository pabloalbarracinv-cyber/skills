# AGENTS.md — Reglas del proyecto (Diplomado de IA · TMS Colombia)

Este archivo lo lee cualquier agente que trabaje en este proyecto. Las skills
detalladas están en la carpeta `skills/`; este archivo es el resumen obligatorio.

## El proyecto

Estamos construyendo un **TMS (sistema de gestión de transporte) para Colombia**,
módulo por módulo, entre los estudiantes del diplomado. El objetivo del curso no
es el TMS en sí: es aprender a resolver problemas reales y construir software
funcional con IA. El TMS es el vehículo.

Stack fijo del curso: **GitHub** (código y ramas), **Vercel** (despliegue),
**Supabase** (base de datos y autenticación). No propongas otro stack.

## Reglas que no se negocian

1. **Plan antes de código.** Ninguna implementación empieza sin un plan escrito
   que el humano apruebe. (Skill: `plan-antes-de-codigo`.)
2. **Ficha antes de construir.** Cada módulo define primero sus entradas, salidas
   y reglas no negociables. (Skill: `ficha-del-modulo`.)
3. **Verificación contra caso conocido.** Nada se da por terminado sin probarlo
   contra un resultado ya verificado por el docente. Si la prueba no pasa, el
   trabajo no está terminado, así «se vea» funcionando.
   (Skill: `verificacion-caso-conocido`.)
4. **Solo datos demo.** Está prohibido usar datos reales de empresas, vehículos,
   conductores o clientes en cualquier IA. (Skill: `datos-demo-unicamente`.)
5. **Rama propia, jamás producción directo.** Cada estudiante trabaja en su rama
   y propone cambios; no se toca la rama principal sin revisión.
   (Skill: `disciplina-git`.)
6. **No inventes datos.** Si un dato no está en el proyecto ni en una fuente que
   puedas citar, dilo y pregunta. Un dato inventado con cara de real es el peor
   error posible en este curso.
7. **Entrega documentada.** Todo módulo cierra con: qué hace, cómo se prueba,
   qué falta. (Skill: `entrega-documentada`.)

## Cómo usar las skills

Cada skill vive en `skills/<nombre>/SKILL.md`. Su descripción dice cuándo aplica.
Cuando una tarea coincida con una descripción, lee la skill completa y síguela.
Si el humano nombra una skill, esa manda.
