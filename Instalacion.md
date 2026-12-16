# Instalación

## Requisitos

- Node 22.
- `"experimentalDecorators": true` en `tsconfig.json`; sin eso, la compilación falla.

Fluxlane se instala como dependencia de desarrollo del proyecto:

```bash
npm i -D fluxlane
```

El paquete expone el binario `fxl`. Puedes ejecutarlo con `npx fxl` o agregar scripts en `package.json`.

```json
{
  "scripts": {
    "init": "fxl",
    "start": "fxl start",
    "build": "fxl build"
  }
}
```

## Inicializar un proyecto

```bash
npm run init
```

El instalador interactivo pregunta:

- qué módulos usar: `http`, `sockets`, `workers`, `cli`;
- el modo de arranque: `auto` o `manual`;
- si se omite la automatización del framework;
- si se agregan ajustes de VS Code.

También crea, cuando no existen:

```text
config/index.ts
libraries/index.ts
services/index.ts
controllers/http/index.ts
controllers/sockets/index.ts
controllers/workers/index.ts
controllers/cli/index.ts
main.ts          (arranque manual)
declarations.d.ts
tsconfig.json
```

Si el proyecto solo usa un módulo, el controlador puede generarse como `controllers/http.ts`, `controllers/sockets.ts`, `controllers/workers.ts` o `controllers/cli.ts`. Si usa varios módulos, Fluxlane usa subdirectorios por tipo. Los archivos que ya existan no se sobrescriben.

## Dependencias por módulo

Fluxlane instala o espera estas dependencias según el módulo elegido:

- HTTP: `express` y `@types/express`.
- Sockets: `socket.io`.
- Todos los proyectos TypeScript: `@types/node`.

El proyecto `example` agrega además `express-session`, `compression`, `liquidjs`, `sqlite3` y `uuid` para cubrir sesión, vistas, base de datos y usuarios.

