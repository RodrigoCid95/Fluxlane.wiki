# Workers

El módulo Workers registra eventos que pueden ejecutarse en otro proceso o en el mismo proceso, según `singleProcess`.

## Controlador worker

El ejemplo define:

```ts
@Namespace('api', 'users')
@Middlewares({ before: [midd1], after: [midd4] })
export class IndexController {
  @Model('MiServicio') private model: Models<'MiServicio'>

  @Before([midd2])
  @After([midd3])
  @On('findByUserName')
  public async getUsers({ data: user_name }: FXLWorkers.EventArgs) {
    return await this.model.findUserByUserName(user_name)
  }
}
```

El nombre final del evento se forma así:

```text
namespace.con.puntos:evento
```

Para el ejemplo:

```text
api.users:findByUserName
```

## Llamar un worker

Si inicializaste workers con `initWorkerServer(true)`, puedes usar el global `emitToWorker`:

```ts
const result = await emitToWorker<User.Result | undefined>(
  'api.users:findByUserName',
  user_name
)
```

También puedes conservar el emisor:

```ts
const emit = initWorkerServer()
const user = await emit('api.users:findByUserName', 'alice')
```

## Timeouts

El timeout por defecto es de 30 segundos. Puedes cambiarlo por llamada:

```ts
await emitToWorker('api.users:findByUserName', user_name, { timeout: 5000 })
```

También se acepta un número:

```ts
await emitToWorker('api.users:findByUserName', user_name, 5000)
```

Si quieres desactivar el timeout, usa `timeout: 0`.

## Errores

Cuando el worker falla, Fluxlane rechaza la promesa con un `Error`. Algunos códigos internos:

- `FXL_WORKER_NOT_FOUND`: no existe un listener para el evento.
- `FXL_WORKER_TIMEOUT`: la petición excedió el timeout.
- `FXL_WORKER_EXIT`: el proceso worker terminó.
- `FXL_WORKER_DISCONNECT`: el proceso worker se desconectó.
- `FXL_WORKER_UNAVAILABLE`: el proceso se está relanzando.

El error que llega al proceso principal trae `message`, `stack` y `code`, no `details`.

## Si el proceso muere

Se relanza solo: la primera vez sin espera y, si vuelve a caer pronto, con esperas cada vez mayores, hasta 10 s. Las
llamadas en curso fallan; repetirlas es decisión de la app.

## Recursos

Cada proceso carga sus propias bibliotecas y cierra las suyas con `onShutdown` (ver [[Ciclo-de-vida]]). Lo que un
worker guarde en memoria no lo ve el proceso principal.

## `singleProcess`

Con `singleProcess: false`, Fluxlane usa `child_process.fork` para ejecutar el módulo de workers en un proceso hijo.

Con `singleProcess: true`, usa emitters en memoria dentro del mismo proceso. Esto simplifica despliegues donde no quieres procesos hijos, pero el trabajo ya no queda aislado del proceso principal.

## Orden de middlewares

El pipeline worker ejecuta:

1. middlewares `before` de clase;
2. middlewares `@Before` de método;
3. método del controlador;
4. middlewares `@After` de método;
5. middlewares `after` de clase.

El primer middleware o controlador que devuelve un valor distinto de `undefined` detiene el pipeline.

