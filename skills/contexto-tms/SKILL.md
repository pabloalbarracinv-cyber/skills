---
name: contexto-tms
description: Úsala al iniciar cualquier trabajo en este proyecto, o cuando el agente necesite recordar qué es el TMS Colombia del diplomado, su stack, su arquitectura de módulos y sus reglas generales.
---

# Contexto del proyecto — TMS Colombia

## Qué estamos construyendo

Un **TMS (Transportation Management System)** pensado para la operación real de
transporte en Colombia: empresas que mueven carga y pasajeros con flotas propias
o de terceros, con conductores, rutas, ventanas de entrega y costos por kilómetro.

El curso construye el TMS **por módulos**: cada estudiante es dueño de un módulo
(01 a 10) y responde por él. Los módulos se comunican por interfaces claras:
un módulo consume lo que otro produce sin meterse en su interior.

## Stack fijo (no proponer otro)

- **GitHub** — código, ramas por estudiante, revisión antes de unir.
- **Vercel** — despliegue de la aplicación web.
- **Supabase** — base de datos PostgreSQL, autenticación y almacenamiento.

## El método del curso (en este orden)

1. Entender el problema real antes de abrir la herramienta.
2. Plan aprobado por el humano → `plan-antes-de-codigo`.
3. Ficha del módulo (entradas, salidas, reglas) → `ficha-del-modulo`.
4. Construir en la rama propia → `disciplina-git`.
5. Probar contra el caso conocido del docente → `verificacion-caso-conocido`.
6. Documentar la entrega → `entrega-documentada`.

## Realidades de Colombia que el diseño debe respetar

- La geografía encarece el transporte interno: tres cordilleras; los tiempos se
  estiman por ruta real, no por distancia en línea recta.
- Operación mixta: flota propia, terceros y conductores independientes.
- La información llega incompleta y por canales desordenados (llamadas, WhatsApp,
  fotos). El sistema debe tolerar datos parciales sin inventar el resto.

## Lo que este contexto NO autoriza

- Cambiar el stack o la arquitectura sin plan aprobado.
- Usar datos reales de ninguna empresa (ver `datos-demo-unicamente`).
- Dar por terminado un módulo sin su prueba contra el caso conocido.
