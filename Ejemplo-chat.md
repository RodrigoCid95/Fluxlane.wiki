# Ejemplo chat

El proyecto `example` demuestra una aplicación con:

- HTTP para login, registro, logout y vistas Liquid.
- Socket.IO para un chat en namespace `/chat`.
- Workers para consultar usuarios.
- SQLite como librería compartida.
- Un servicio `MiServicio` con lógica de usuarios.

## Configuración

`package.json` activa todos los módulos:

```json
{
  "fxl": {
    "mods": ["http", "sockets", "workers", "cli"],
    "boot": "manual",
    "resources": ["views"],
    "loader": {
      ".sql": "text"
    },
    "omitAuto": false
  }
}
```

## Arranque

`main.ts`:

```ts
initWorkerServer(true)

const { http } = initHttpServer({ onMessage: console.log })

initSocketsServer({ onError: console.log, http })

console.log(getFlag('foo'))
```

Este arranque comparte el mismo servidor HTTP entre Express y Socket.IO.

## Flujo de login

El controlador HTTP recibe `POST /login`:

```ts
const result = await emitToWorker<User.Result | undefined>(
  'api.users:findByUserName',
  user_name
)
```

El worker `api.users:findByUserName` consulta el servicio `MiServicio`, que a su vez usa la librería `Database`.

Si la contraseña coincide, el controlador guarda el usuario en `req.session.user`.

## Flujo de chat

El controlador socket usa:

```ts
@Namespace('chat')
@Middlewares({ before: [verifySession] })
```

Cuando un usuario conecta:

- `connect`: avisa a los demás con `join`.
- `message`: emite el mensaje a todo el namespace.
- `disconnect`: avisa a los demás con `leave`.

La sesión se comparte con Socket.IO desde la configuración `WS`:

```ts
events: {
  onBeforeConfig(io) {
    io.engine.use(sessionMiddleware)
  }
}
```

## Registro de usuarios

`POST /register` crea un UUID, calcula un hash con `uuid.v5` y llama:

```ts
this.model.createUser({
  uuid,
  user_name,
  full_name,
  hash_password
})
```

Aquí `this.model` se inyecta con:

```ts
@Model('MiServicio')
private model: Models<'MiServicio'>
```

## Qué copiar para un proyecto nuevo

Para una app con HTTP, sockets y workers:

1. Define `fxl.mods` con los tres módulos.
2. Usa `boot: "manual"` si necesitas controlar el orden de arranque.
3. Inicializa workers antes de llamar controladores HTTP que usen `emitToWorker`.
4. Monta Socket.IO sobre el `http` devuelto por `initHttpServer`.
5. Comparte sesión en `HTTP.middlewares` y `WS.events.onBeforeConfig`.


Para una app con MySQL, migraciones y purga, ver [[Base-de-datos]].
