# Errores y validación

## Respuesta de error en HTTP

Todos los errores, y las rutas que no existen, responden con la misma forma:

```json
{ "error": { "code": "FXL_VALIDATION", "message": "Validación fallida", "details": [] } }
```

| Código | Estado | Cuándo |
|---|---|---|
| `FXL_NOT_FOUND` | 404 | Ninguna ruta atendió la petición |
| `FXL_VALIDATION` | 400 | `@Validate` rechazó el cuerpo |
| `FXL_INVALID_BODY` | 400 | JSON mal formado |
| `FXL_BODY_TOO_LARGE` | 413 | Cuerpo más grande que el límite |
| `FXL_REQUEST` | 4xx | Otro error 4xx sin código propio |
| `FXL_INTERNAL` | 500 | Error no controlado |

En una compilación (`fxl build`), un error 5xx no muestra el mensaje ni la traza: responde «Error interno» y el detalle
queda en el registro, con el id de la petición. Con `fxl start` sí se muestran.

## `FluxError`

Clase global para lanzar errores con código y estado:

```ts
throw new FluxError('Sin saldo', { code: 'NO_BALANCE', status: 402, details: { balance: 0 } })
```

Si `status` es menor que 500, el cliente recibe `code`, `message` y `details`. Si no se indica, es 500.

`HTTP.events.onError` corre antes que este manejo; si llama a `next(err)`, sigue el formato anterior.

## `@Validate`

```ts
@Validate(schema)
@Post('/users')
public create(req: FXLHTTP.Request, res: FXLHTTP.Response) {
  res.json(req.body) // ya validado
}
```

El validador puede ser:

- un esquema de Zod (`safeParse`);
- un esquema de Joi o Yup (`validate`);
- una función que devuelve `true` o `undefined` si el dato es válido, y `false` o los errores si no. Puede ser `async`.

En HTTP se valida `req.body` y el handler recibe el resultado del validador. La validación corre después de los
`@Before`, así que una petición sin permiso no llega a validarse. En Sockets y Workers se valida `data`.

## `@Endpoint`

Declara en un solo decorador la ruta, sus middlewares y la validación:

```ts
@Endpoint({ method: 'post', path: '/users', before: [verifySession], validate: schema })
public create(req: FXLHTTP.Request, res: FXLHTTP.Response) {}
```

`method` puede ser `get` (por defecto), `post`, `put`, `delete` o `all`.

## `@Listener`

Lo mismo para un evento de Sockets o Workers. `name` es obligatorio:

```ts
@Listener({ name: 'message', before: [verifySession], validate: schema })
public message({ data }: FXLSockets.EventArgs<string>) {}
```

También se pueden combinar `@On` y `@Validate`. En la versión 1.7.0 este decorador se llamaba `@Event`.

## Errores de Sockets

La respuesta de un evento que falla es `{ error: { code, message, details? } }`, con las mismas reglas que en HTTP: un
`FluxError` con estado 4xx llega completo; un error interno, en una compilación, responde «Error interno» sin traza.
