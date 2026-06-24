# Tipos TypeScript

Fluxlane publica declaraciones globales desde varios entrypoints:

```ts
import 'fluxlane'
import 'fluxlane/server'
import 'fluxlane/http'
import 'fluxlane/sockets'
import 'fluxlane/workers'
```

El instalador crea `declarations.d.ts` con esos imports para habilitar decoradores, helpers y namespaces de tipos.

Si tienes tipos propios en `types/`, impórtalos ahí también:

```ts
import 'types'
```

## `tsconfig.json`

La configuración generada incluye lo esencial para decoradores y aliases:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strictNullChecks": true,
    "strictFunctionTypes": false,
    "strictPropertyInitialization": false,
    "paths": {
      "config": ["./config"],
      "libraries": ["./libraries"],
      "services": ["./services"],
      "types": ["./types"]
    }
  }
}
```

Los aliases coinciden con los que Fluxlane usa al compilar.

## Tipos globales principales

Helpers y flags:

```ts
BOOT
IS_HTTP
IS_SOCKETS
IS_WORKERS
IS_RELEASE
OMIT_AUTO
SINGLE_PROCESS
getFlag(name)
getConfig(name)
```

Decoradores comunes:

```ts
@Namespace(...)
@Config(...)
@Library(...)
@Service(...)
@Model(...)
@Middlewares(...)
@Before(...)
@After(...)
```

## HTTP

Usa:

```ts
FXLHTTP.Request<SessionData>
FXLHTTP.Response
FXLHTTP.Middleware
FXLHTTP.Config
Next
```

Ejemplo:

```ts
export const verifySession: FXLHTTP.Middleware = (
  req: FXLHTTP.Request<Chat.SessionData>,
  res: FXLHTTP.Response,
  next: Next
) => {
  if (req.session.user) next()
  else res.redirect('/login')
}
```

## Sockets

Usa:

```ts
FXLSockets.Config
FXLSockets.EventArgs<T>
FXLSockets.Middleware
Socket<SessionData>
IO
```

## Workers

Usa:

```ts
FXLWorkers.EventArgs<T>
FXLWorkers.Middleware
EmitToWorker
EmitToWorkerOptions
```

## Tipos propios

El ejemplo define tipos de dominio en `types/` y los usa como globales:

```ts
declare namespace Chat {
  interface SessionData {
    user: User.Result
  }
}
```

Incluye esos `.d.ts` en el proyecto con:

```json
"include": ["**/*.ts", "**/*.d.ts"]
```
