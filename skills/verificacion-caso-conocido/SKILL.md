---
name: verificacion-caso-conocido
description: Úsala para probar cualquier construcción — módulo, función, cálculo, optimización — antes de darla por terminada, comparándola contra un caso cuya respuesta correcta ya fue verificada por el docente.
---

# Verificación contra caso conocido

## La regla

«Se ve funcionando» no es una prueba. Todo lo que se construye se prueba contra
un **caso de aceptación**: un ejemplo completo cuya respuesta correcta ya se
conoce y fue verificada por un camino independiente (a mano, por fuerza bruta o
con otra herramienta). Si el resultado no coincide, la construcción está mal,
aunque por dentro «se vea» lógica.

## El caso de aceptación del módulo de rutas (Sesión 7)

- El problema de ruteo trabajado en las Sesiones 4 y 5 tiene un **óptimo
  verificado de 61 km**, confirmado por tres caminos distintos (fuerza bruta
  sobre todas las permutaciones, el evaluador de rutas y el modelo de optimización).
- La ruta «obvia» de **49 km es INVÁLIDA**: llega a Usaquén a las 9:09, fuera de
  su ventana. Un módulo que la devuelva como válida está mal, aunque el número
  sea menor.
- Por tanto, el módulo de optimización de rutas está bien **solo si** reproduce
  los 61 km y rechaza la ruta de 49 km explicando la violación de la ventana.

## Cómo se verifica cualquier construcción

1. Toma el caso de aceptación de la ficha del módulo.
2. Corre la construcción con **exactamente** esos datos de entrada.
3. Compara salida contra respuesta esperada: valor por valor, no «parecido».
4. Si difiere: el error está en la construcción, no en el caso. Se busca, se
   corrige y se repite desde el paso 2.
5. Registra el resultado en la entrega (ver `entrega-documentada`): caso usado,
   resultado esperado, resultado obtenido.

## Lo prohibido

- Ajustar el caso para que «dé» con lo que salió.
- Probar solo con el ejemplo feliz: incluye al menos un caso que debe ser
  **rechazado** (como la ruta de 49 km) y verifica que lo rechaza.
- Declarar terminado algo cuya prueba no corrió.
