---
name: plan-antes-de-codigo
description: Úsala antes de implementar cualquier cosa — una función, una pantalla, un módulo, un cambio — cuando todavía no exista un plan escrito y aprobado por el humano para ese trabajo.
---

# Plan antes de código

## La regla

Nada se implementa sin un plan escrito que el humano haya aprobado. El plan es
barato de corregir; el código, no.

## Qué contiene el plan

1. **El problema** en una o dos frases, en lenguaje del negocio (no técnico).
2. **Qué se va a construir** y qué NO entra en esta ronda.
3. **Los pasos**, en orden, cada uno verificable por separado.
4. **Cómo se va a probar** al final (qué caso, qué resultado se espera).
5. **Los riesgos o dudas** que el humano debe conocer antes de decidir.

## El flujo

1. El agente presenta el plan y **se detiene**. No escribe código.
2. El humano aprueba, ajusta o rechaza.
3. Solo con la aprobación empieza la implementación, paso a paso según el plan.
4. Si a mitad de camino el plan resulta equivocado, se vuelve a este punto:
   se ajusta el plan y se aprueba de nuevo. No se «parchea» en silencio.

## Errores típicos que esta skill evita

- Empezar a codificar «para avanzar» y descubrir a la hora que era otra cosa.
- Construir de más: funciones que nadie pidió y que después estorban.
- No saber cómo se iba a probar lo construido.
