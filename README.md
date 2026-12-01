# FleetProof-mock-platform

## Estado del repositorio — Sprint 4

Este repositorio conserva la Fake RESTful API de TB1/Sprint 2. La aplicación vigente utiliza [fleetproof-platform](https://github.com/upc-pre-202620-1asi0730-8088-blip/fleetproof-platform), desarrollado en C# con PostgreSQL, y su [API en Render](https://fleetproof-platform.onrender.com/api/v1/health).

El [frontend actual](https://zesty-sorbet-f6d433.netlify.app/) debe consumir ese backend real. El mock se conserva para reproducir el incremento histórico y no ofrece información oficial ni pagos reales. La normalización de main y develop conserva sus cinco commits históricos; no reconstruye participaciones del equipo.

Fake RESTful API del curso Aplicaciones Web. Reutiliza el JSON Server del frontend y los datos ficticios de demostracion; no sustituye al backend real.

## Ejecucion

Node.js 24.21.0. Ejecutar `npm ci` y `npm start`.
Base local: `http://127.0.0.1:3000/api/v1`.
Health check: `/api/v1/health`.

## Render

Web Service, plan Free. Build: `npm ci`. Start: `npm start`.
Variables: `HOST=0.0.0.0`, `NODE_VERSION=24.21.0`.
Render proporciona `PORT`. Health check: `/api/v1/health`.
Para reproducir únicamente el Sprint 2, configurar `VITE_FLEETPROOF_API_URL` con la URL HTTPS del mock seguida de `/api/v1`. Para la aplicación vigente, usar la API real de fleetproof-platform; no reemplazar esa configuración por el mock.

Los registros se filtran por usuario en el servidor. Las cuentas nuevas comienzan vacias; los registros de ejemplo sin propietario se asignan al administrador de demostracion `etepepe`. El registro publico siempre crea un usuario normal. La cuenta administradora conserva exclusivamente sus propios datos, no los de otros usuarios.

Los tokens aleatorios vencen en 24 horas y se invalidan al reiniciar el servidor. La API sigue siendo una simulacion academica: contrasenas en texto plano y sin controles de produccion. No ingresar informacion personal ni reutilizar contrasenas reales. El almacenamiento gratuito es efimero: cambios pueden perderse al reiniciar o desplegar.
