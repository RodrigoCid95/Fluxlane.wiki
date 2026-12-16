# Sockets

El módulo Sockets usa Socket.IO y controladores decorados con `@On`.

## Configuración

Exporta `WS` desde `config/index.ts`:

```ts
export const WS: FXLSockets.Config = {
  serveClient: true,
  events: {
    onBeforeConfig(io) {
      io.engine.use(sessionMiddleware)
    }
  }
}
```

`FXLSockets.Config` extiende las opciones de `socket.io`. Además acepta:

- `port`: puerto si Socket.IO no se monta sobre HTTP.
- `events.onBeforeConfig`: hook antes de cargar controladores.
- `events.onConnect`: hook global al conectar.
- `events.onANewRequest`: hook global antes del controlador.
- `events.onBeforeToResponse`: hook antes de responder acknowledgements.
- `events.onDisconnect`: hook global al desconectar.

## Controlador básico

```ts
@Namespace('chat')
@Middlewares({ before: [verifySession] })
export class IndexController {
  constructor(private namespace: IO) {}

  @On('connect')
  public join({ socket }: FXLSockets.EventArgs): void {
    socket.broadcast.emit('join', socket.request.session.user)
  }

  @On('message')
  public message({ data, socket }: FXLSockets.EventArgs<string>): void {
    this.namespace.emit('message', { user_name: socket.request.session.user.user_name, message: data })
  }

  @On('disconnect')
  public leave({ socket }: FXLSockets.EventArgs): void {
    socket.broadcast.emit('leave', socket.request.session.user)
  }
}
```

Con `@Namespace('chat')`, el cliente se conecta a:

```ts
io('/chat')
```

## Validación

`@Validate` funciona como en HTTP, sobre `data` (ver [[Errores-y-validacion]]). También puedes declarar el
evento con `@Listener`.

## Constructor

Fluxlane instancia controladores socket con:

```ts
new Controller(namespace.value, io)
```

Por eso puedes recibir:

```ts
constructor(private namespace: IO, private io: IO) {}
```

`namespace` apunta al namespace específico del controlador. `io` apunta al servidor completo.

## Eventos y respuestas

Un método decorado con `@On('evento')` recibe:

```ts
{
  eventName: string
  data: T
  socket: Socket
}
```

Si el cliente envía un acknowledgement, Fluxlane responde con:

```ts
{ data: resultado }
```

Si ocurre un error, responde:

```ts
{ error: { code, message, details } }
```

Un `FluxError` con estado 4xx llega con su código, mensaje y detalles. Cualquier otro error es interno: en una compilación
responde `FXL_INTERNAL` con «Error interno», sin traza, y el detalle queda en el registro.

## Middlewares

Los middlewares pueden detener el pipeline devolviendo cualquier valor distinto de `undefined`. En `connect`, devolver `false` o lanzar un error desconecta al cliente.

Los eventos que el cliente envíe mientras `connect` sigue en curso esperan y se atienden al aceptar la conexión; si se rechaza, se descartan. `disconnect` solo corre en conexiones aceptadas.

```ts
export const verifySession: FXLSockets.Middleware = ({ socket }) => {
  if (!socket.request.session) {
    console.error('No hay sesión!')
    return false
  }
}
```

