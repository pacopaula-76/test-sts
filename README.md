# Test STS – práctica

Test para preparar la **revalidación del certificado teórico STS de piloto de drones** (AESA, España), con más de 300 preguntas, explicaciones y temario.

👉 **Abrir el test:** https://pacopaula-76.github.io/test-sts/

> Material de estudio personal. No es un examen oficial de AESA y las respuestas pueden contener errores: ante la duda, consulta la normativa (Reglamentos UE 2019/947 y 2019/945) y la web de AESA.

---

## Instalarlo en el móvil

Funciona en cualquier navegador y, una vez instalado, **también sin conexión**.

- **iPhone / iPad (Safari):** abre el enlace → botón **Compartir** → **Añadir a pantalla de inicio**.
- **Android (Chrome):** abre el enlace → menú **⋮** → **Instalar aplicación** o **Añadir a pantalla de inicio**.
- **Ordenador:** basta con abrir el enlace. En Chrome/Edge puedes instalarlo con el icono de la barra de direcciones.

Ábrelo una vez con internet; a partir de ahí funciona en modo avión.

## Modos de test

| Modo | Qué hace |
|---|---|
| **Examen reciente (diciembre 2026)** | Preguntas aparecidas en los exámenes de revalidación de diciembre de 2026. |
| **Simulacro de revalidación (52)** | 52 preguntas, como el examen de revalidación. Para aprobar hace falta un 75 % (39 aciertos). |
| **Preguntas del examen real** | Preguntas recogidas de exámenes reales. |
| **Simulacro STS (40)** | 40 preguntas del bloque STS. |
| **Práctica A1/A3, A2 y STS** | Preguntas de un solo bloque, para repasar un tema concreto. |
| **Repasar las falladas** | Solo las preguntas que has fallado. Se activa cuando tienes alguna. |
| **Empezar de cero** | Borra el progreso guardado. |

## Cómo funciona

- **Las respuestas se barajan** cada vez, para que no te las aprendas por posición.
- **Al contestar** ves si has acertado y una **explicación** de la respuesta correcta.
- **El test prioriza las preguntas que menos has visto** y, después, las de exámenes recientes y reales.
- **Tu progreso se guarda en tu propio dispositivo** (en el navegador). No hay cuentas ni se envía nada a ningún sitio. Si borras los datos del navegador o cambias de móvil, el progreso empieza de cero.
- La pestaña **Temario** resume la normativa: categorías, clases C0–C6, escenarios STS-01 y STS-02, SORA, etc.

## Archivos del repositorio

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El test completo, con preguntas, explicaciones y temario. |
| `manifest.webmanifest` | Permite instalarlo como app, con su nombre e icono. |
| `sw.js` | Guarda la web en el móvil para que funcione sin conexión. |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Iconos de la app. |

## Actualizar las preguntas

1. Sube el nuevo `index.html` encima del anterior (**Add file → Upload files**).
2. Edita `sw.js` y cambia `test-sts-v1` por `test-sts-v2`, y así sucesivamente en cada actualización, para que los móviles descarguen la versión nueva.
3. Pulsa **Commit changes**. En un par de minutos estará actualizado.
