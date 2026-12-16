# Estructura del proyecto

Una aplicación Fluxlane típica se organiza así:

```text
.
├── config/
│   └── index.ts
├── libraries/
│   └── index.ts
├── services/
│   └── index.ts
├── controllers/
│   ├── http/
│   │   ├── index.ts
│   │   └── middlewares/
│   │       └── index.ts
│   ├── sockets/
│   │   ├── index.ts
│   │   └── middlewares/
│   │       └── index.ts
│   ├── workers/
│   │   ├── index.ts
│   │   └── middlewares/
│   │       └── index.ts
│   └── cli/
│       └── index.ts
├── types/
│   └── index.d.ts
├── declarations.d.ts
├── main.ts
├── package.json
└── tsconfig.json
```

## `config`

Exporta configuraciones por nombre. Fluxlane las resuelve con `getConfig('NOMBRE')` o con el decorador `@Config('NOMBRE')`.

En el ejemplo:

```ts
export const HTTP: FXLHTTP.Config = { /* Express */ }
export const WS: FXLSockets.Config = { /* Socket.IO */ }
export const database: Database.Config = { /* SQLite */ }
```

## `libraries`

Exporta librerías o adaptadores compartidos. Son útiles para conexiones a bases de datos, clientes HTTP, colas, caches o cualquier recurso que quieras inyectar.

El ejemplo exporta una librería `Database` desde `libraries/database`.

## `services`

Exporta clases con lógica de negocio. Se instancian e inyectan con `@Service` o `@Model`.

```ts
export class MiServicio {
  public findUserByUserName(user_name: string) {
    // ...
  }
}
```

## `controllers`

Contiene controladores por módulo:

- `controllers/http`: rutas Express.
- `controllers/sockets`: eventos Socket.IO.
- `controllers/workers`: eventos atendidos por el worker.
- `controllers/cli`: comandos de terminal (ver [[Comandos-CLI]]).

Fluxlane importa todos los exports del `index.ts` correspondiente y registra las clases exportadas como controladores.

## `main.ts`

Solo es necesario cuando `fxl.boot` es `manual`. Ahí decides el orden de arranque de HTTP, sockets y workers.

