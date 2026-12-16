# HTTP

El módulo HTTP usa Express y controladores decorados.

## Configuración

Exporta `HTTP` desde `config/index.ts`:

```ts
export const HTTP: FXLHTTP.Config = {
  port: 3001,
  optionsUrlencoded: { extended: true },
  middlewares: [
    compression(),
    sessionMiddleware
  ]
}
```

Opciones principales:

- `port`: puerto HTTP. Si no se define, usa `process.env.PORT` o `3001`.
- `middlewares`: middlewares globales de Express.
- `optionsUrlencoded`: opciones para `express.urlencoded`.
- `pathsPublic`: rutas estáticas con `{ route, dir }`.
- `engineTemplates`: motor de plantillas.
- `createServer`: función para crear un servidor personalizado.
- `events`: hooks de configuración y error.
- `bodyParser`: `{ json, text, raw }`. `json` y `text` están activos; `false` los quita.
- `cors`: `true` o las opciones del paquete `cors`, que debe estar instalado.
- `security`: cabeceras de seguridad (`contentTypeNosniff`, `frameguard`, `referrerPolicy`, `hsts`, `contentSecurityPolicy`, `hidePoweredBy`).
- `dev`: `{ showExternalIp, interfaceNetwork }` para imprimir la IP de la red local.
- `accessLog`, `health`, `shutdownTimeout`, `timeouts`: ver [[Produccion]].

## Vistas

El ejemplo configura Liquid:

```ts
engineTemplates: {
  name: 'liquid',
  ext: 'liquid',
  callback: new Liquid({
    layouts: path.resolve(process.cwd(), 'views'),
    extname: 'liquid'
  }).express(),
  dirViews: path.resolve(process.cwd(), 'views')
}
```

Después un controlador puede renderizar vistas con `@View`:

```ts
export class IndexController {
  @View('/')
  public index: string = 'index'

  @View('/login', { title: 'Iniciar sesión' })
  public login: string = 'login'
}
```

`@View(path, options)` registra una ruta `GET` y ejecuta `res.render`.

## Rutas

Decoradores disponibles:

- `@Get(path?)`
- `@Post(path?)`
- `@Put(path?)`
- `@Delete(path?)`
- `@All(path?)`
- `@View(path?, options?)`
- `@Endpoint(options)` (ver [[Errores-y-validacion]])

Si omites `path`, Fluxlane usa `/${nombreDelMetodo}`.

```ts
export class IndexController {
  @Post('/register')
  public newUser(req: FXLHTTP.Request, res: FXLHTTP.Response): void {
    res.status(200).json(true)
  }
}
```

## Middlewares

Puedes aplicar middlewares por clase:

```ts
@Middlewares({ before: [verifySession] })
export class AdminController {}
```

O por ruta:

```ts
@Before([verifyNotSession])
@Post('/login')
public async logIn(req: FXLHTTP.Request, res: FXLHTTP.Response) {
  // ...
}
```

El orden entre los decoradores de ruta y de middleware no importa. Varios `@Before` o `@After` de un método corren de
arriba hacia abajo. El orden completo es: `before` de clase, `@Before`, validación, método, `after` de clase y
`@After`. Si un método tiene `@Before`, `@After` o `@Validate` sin ruta, la app no arranca.

## Namespaces HTTP

`@Namespace` agrega un prefijo a todas las rutas del controlador:

```ts
@Namespace('api', 'v1')
export class UsersController {
  @Get('/users')
  public list(req: FXLHTTP.Request, res: FXLHTTP.Response) {}
}
```

La ruta final será `/api/v1/users`.


Los errores y las rutas que no existen responden en JSON: ver [[Errores-y-validacion]].
