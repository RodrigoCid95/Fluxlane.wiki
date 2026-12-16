# Fluxlane

Fluxlane es un framework para Node.js y TypeScript orientado a proyectos MVC con HTTP, WebSockets, workers y comandos de terminal dentro del mismo proyecto. Usa `esbuild` para compilar y genera un runtime que carga configuraciones, librerías, servicios y controladores desde una estructura de carpetas convencional.

La forma más rápida de entenderlo es mirar el proyecto `example`: ahí conviven un servidor HTTP con vistas Liquid, un namespace de Socket.IO para chat y un worker que consulta usuarios en SQLite.

## Primeros pasos

Requiere Node 22.

1. Instala Fluxlane en tu proyecto:

```bash
npm i -D fluxlane
```

2. Inicializa el proyecto:

```bash
npx fxl
```

3. Selecciona los módulos que vas a usar: `HTTP`, `Sockets`, `Workers` y/o `CLI`.

4. Ejecuta en desarrollo:

```bash
npm start
```

5. Compila para producción:

```bash
npm run build
```

## Qué documenta esta wiki

- [[Instalacion]]: requisitos, instalación y primer proyecto.
- [[Estructura-del-proyecto]]: carpetas que Fluxlane espera encontrar.
- [[Configuracion-fxl]]: bloque `fxl` de `package.json`.
- [[Arranque]]: modo automático, modo manual y funciones `init*`.
- [[HTTP]]: controladores, rutas, vistas y middlewares.
- [[Sockets]]: namespaces, eventos y sesiones con Socket.IO.
- [[Workers]]: eventos, `emitToWorker` y el proceso hijo.
- [[Comandos-CLI]]: tareas de terminal y cron.
- [[Servicios-y-librerias]]: inyección con `@Service`, `@Model`, `@Library` y `@Config`.
- [[Errores-y-validacion]]: formato de error, `FluxError`, `@Validate`, `@Endpoint` y `@Listener`.
- [[Entorno-y-registro]]: `.env`, variables obligatorias y `logger`.
- [[Ciclo-de-vida]]: arranque, cierre de recursos y apagado.
- [[Base-de-datos]]: MySQL, sesiones, migraciones y purga.
- [[Produccion]]: registro de accesos, salud, cancelación, plazos y despliegue.
- [[Pruebas]]: `createApp()` y revisión de tipos.
- [[Tipos-TypeScript]]: declaraciones globales y tipos recomendados.
- [[Build-y-recursos]]: salida de compilación, recursos estáticos y loaders.
- [[CLI-y-flags]]: comandos y flags de `fxl`.
- [[Ejemplo-chat]]: recorrido del proyecto `example`.

Los cambios de cada versión, incluidos los que pueden romper, están en el
[CHANGELOG](https://github.com/RodrigoCid95/Fluxlane/blob/main/package/CHANGELOG.md).

## Idea central

Fluxlane separa el código en módulos:

```text
config/          Configuración exportada por nombre
libraries/       Adaptadores y recursos compartidos
services/        Lógica de negocio
controllers/
  http/          Rutas Express
  sockets/       Eventos Socket.IO
  workers/       Eventos ejecutados en worker
  cli/           Comandos de terminal
main.ts          Arranque manual opcional
```

Los decoradores globales registran rutas, eventos, namespaces e inyecciones. Durante `fxl start` o `fxl build`, Fluxlane compila cada módulo, inyecta helpers globales y arma el runtime final.

