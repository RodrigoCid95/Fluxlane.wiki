# Arranque

Fluxlane puede arrancar en modo automático o manual.

## Arranque automático

Con `boot: "auto"`, Fluxlane arranca los módulos activos sin `main.ts`.

Si `mods` incluye `workers`, primero ejecuta:

```ts
initWorkerServer(true)
```

Después inicia HTTP y, si sockets está activo, monta Socket.IO sobre el servidor HTTP cuando ambos módulos existen.

Este modo es cómodo para aplicaciones convencionales. En cualquier modo, el servidor no escucha hasta que las bibliotecas
asíncronas estén listas (ver [[Ciclo-de-vida]]).

## Arranque manual

Con `boot: "manual"`, Fluxlane compila `main.ts`. El proyecto `example` usa:

```ts
initWorkerServer(true)

const { http } = initHttpServer({ onMessage: console.log })

initSocketsServer({ onError: console.log, http })

console.log(getFlag('foo'))
```

El orden importa:

1. `initWorkerServer(true)` registra `emitToWorker` como global.
2. `initHttpServer()` crea la app Express y devuelve `{ http, app }`.
3. `initSocketsServer({ http })` monta Socket.IO sobre el mismo servidor HTTP.

## `initHttpServer`

```ts
const { http, app } = initHttpServer({
  onMessage: console.log
})
```

Devuelve:

- `http`: instancia de `node:http` o del servidor creado con `HTTP.createServer`;
- `app`: instancia Express.

La configuración se toma de `getConfig('HTTP')`.

## `initSocketsServer`

```ts
const io = initSocketsServer({
  http,
  onError: console.error
})
```

Si recibe `http`, Socket.IO se monta sobre ese servidor. Si no recibe `http`, abre su propio puerto usando `WS.port` o `PORT`.

## `initWorkerServer`

```ts
const emit = initWorkerServer(true)
```

Si el argumento es `true`, Fluxlane define `emitToWorker` como global.

```ts
const user = await emitToWorker<User.Result | undefined>(
  'api.users:findByUserName',
  user_name
)
```

