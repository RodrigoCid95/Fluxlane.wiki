# Fluxlane

Fluxlane es un framework para Node.js y TypeScript orientado a proyectos MVC con HTTP, WebSockets y workers dentro del mismo proyecto. Usa `esbuild` para compilar y genera un runtime que carga configuraciones, librerías, servicios y controladores desde una estructura de carpetas convencional.

La forma más rápida de entenderlo es mirar el proyecto `example`: ahí conviven un servidor HTTP con vistas Liquid, un namespace de Socket.IO para chat y un worker que consulta usuarios en SQLite.

## Primeros pasos

1. Instala Fluxlane en tu proyecto:

```bash
npm i -D fluxlane
```

2. Inicializa el proyecto:

```bash
npx fxl
```

3. Selecciona los módulos que vas a usar: `HTTP`, `Sockets` y/o `Workers`.

4. Ejecuta en desarrollo:

```bash
npm start
```

5. Compila para producción:

```bash
npm run build
```

## Qué documenta esta wiki

- [[Instalacion]]: instalación, scripts y comandos del CLI.
- [[Estructura-del-proyecto]]: carpetas que Fluxlane espera encontrar.
- [[Configuracion-fxl]]: bloque `fxl` de `package.json`.
- [[Arranque]]: modo automático, modo manual y funciones `init*`.
- [[HTTP]]: controladores, rutas, vistas y middlewares.
- [[Sockets]]: namespaces, eventos y sesiones con Socket.IO.
- [[Workers]]: eventos, namespaces, `emitToWorker` y timeouts.
- [[Servicios-y-librerias]]: inyección con `@Service`, `@Model`, `@Library` y `@Config`.
- [[Tipos-TypeScript]]: declaraciones globales y tipos recomendados.
- [[Build-y-recursos]]: salida de compilación, recursos estáticos y loaders.
- [[CLI-y-flags]]: comandos y flags disponibles.
- [[Ejemplo-chat]]: recorrido del proyecto `example`.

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
main.ts          Arranque manual opcional
```

Los decoradores globales registran rutas, eventos, namespaces e inyecciones. Durante `fxl start` o `fxl build`, Fluxlane compila cada módulo, inyecta helpers globales y arma el runtime final.

