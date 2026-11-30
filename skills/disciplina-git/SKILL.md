---
name: disciplina-git
description: Úsala para cualquier operación con el repositorio del curso — crear ramas, guardar cambios (commits), proponer la unión de un módulo — y siempre que haya duda sobre qué se puede tocar y qué no.
---

# Disciplina Git

## La regla

El repositorio es de todos; tu rama es tuya. Nadie trabaja sobre el trabajo de
otro sin pasar por revisión.

## Cómo trabajamos

1. **Rama propia por estudiante y por módulo.** Nombre claro:
   `estudiante/<nombre>-modulo-<numero>` (ej.: `estudiante/juliana-modulo-04`).
2. **La rama principal no se toca directo.** Todo cambio llega por solicitud de
   unión (pull request) y se revisa antes de aceptarse.
3. **Commits pequeños y con mensaje que explique el qué y el porqué.**
   Bien: «Módulo rutas: rechaza rutas que violan la ventana del cliente».
   Mal: «cambios», «arreglos varios», «final final v2».
4. **Antes de unir, la prueba del caso conocido debe pasar**
   (ver `verificacion-caso-conocido`) y el resultado va escrito en la solicitud.
5. **Si algo se rompe, se dice de inmediato** en el grupo. Ocultar un error lo
   convierte en el problema de todos a la hora de clase.

## Lo prohibido

- Subir claves, tokens, contraseñas o archivos `.env` con secretos reales.
- Subir datos reales de empresas o personas (ver `datos-demo-unicamente`).
- Reescribir el historial de ramas ajenas o de la rama principal.
- Unir tu propio cambio sin revisión cuando el cambio toca módulos de otros.
