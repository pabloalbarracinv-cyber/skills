---
name: ficha-del-modulo
description: Úsala cuando se va a diseñar o construir un módulo del TMS (o cualquier componente con entradas y salidas), antes de escribir código, para dejar por escrito su contrato completo.
---

# Ficha del módulo

## La regla

Un módulo sin ficha es un módulo que cada quien entiende distinto. Antes de
construir, se llena la ficha y el humano la aprueba.

## La ficha (una página, sin excepción)

- **Nombre y dueño** del módulo.
- **Para qué sirve** — el problema del negocio que resuelve, en dos frases.
- **Entradas** — qué datos recibe, de quién (otro módulo, el usuario, un archivo)
  y en qué formato. Con un ejemplo de datos demo.
- **Salidas** — qué produce, quién lo consume y en qué formato. Con un ejemplo.
- **Reglas no negociables** — las condiciones que jamás puede violar
  (ej.: «una ruta nunca puede llegar después de la ventana del cliente»).
- **Qué NO hace** — los límites explícitos; lo que parece suyo pero es de otro módulo.
- **Caso de aceptación** — la prueba con respuesta conocida que debe pasar
  (la define el docente; ver `verificacion-caso-conocido`).

## Por qué en este orden

Las entradas y salidas son el **contrato** con los demás módulos del TMS: si la
ficha está bien, dos estudiantes pueden construir en paralelo sin pisarse.
Las reglas no negociables se escriben antes del código porque después del código
nadie las recuerda igual.

## Antipatrones

- Fichas con entradas como «los datos del cliente» (¿cuáles? ¿qué campos?).
- Reglas escritas como deseos («debería ser rápido») en vez de condiciones
  verificables («responde en menos de 2 segundos con 100 paradas»).
- Empezar el código «mientras se piensa la ficha».
