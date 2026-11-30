---
description: Prueba lo construido contra el caso de aceptación de respuesta conocida
---

# Workflow /verificar

Sigue la skill `verificacion-caso-conocido` de la carpeta `skills/` del curso.

1. Toma el caso de aceptación de la ficha del módulo.
   Para el módulo de rutas: el óptimo verificado es **61 km** y la ruta de
   49 km debe ser **rechazada** (viola la ventana de Usaquén: llega 9:09).
2. Corre la construcción con exactamente esos datos de entrada.
3. Compara la salida con la respuesta esperada, valor por valor.
4. Si difiere, el error está en la construcción: búscalo, corrígelo y repite
   desde el paso 2. No ajustes el caso para que «dé».
5. Incluye al menos un caso que debe ser rechazado y confirma el rechazo.
6. Registra el resultado (caso, esperado, obtenido) en la entrega del módulo.
