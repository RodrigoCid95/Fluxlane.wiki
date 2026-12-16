# Producción

Opciones de `HTTP` en `config/index.ts` para operar la app:

```ts
export const HTTP: FXLHTTP.Config = {
  accessLog: true,
  health: true,
  shutdownTimeout: 10000,
  timeouts: { request: 60000, headers: 20000, keepAlive: 5000 }
}
```

## Id de petición y registro de accesos

Cada petición tiene `req.id`: el de la cabecera `X-Request-Id` que llegue (hasta 128 letras, números, `_`, `.` o `-`) o
uno nuevo. La respuesta lo devuelve en la misma cabecera.

Con `accessLog: true` se escribe una línea JSON por petición:

```json
{"time":"2026-01-01T00:00:00.000Z","type":"access","id":"…","method":"GET","path":"/users","status":200,"ms":12}
```

La ruta va sin la consulta de la URL, para no registrar secretos. Si el cliente se va antes de la respuesta, `status` es
`null` (o el ya enviado) y aparece `"aborted": true`.

## Ruta de salud

Con `health: true`, `GET /health` responde:

```json
{ "status": "ok", "checks": { "db": "ok" } }
```

Devuelve 503 si una comprobación lanza, devuelve `false` o tarda más de 5 s. Las comprobaciones se registran desde las
bibliotecas:

```ts
healthCheck('db', () => pool.query('SELECT 1'))
```

`health: { path: '/estado', timeout: 2000 }` cambia la ruta y el plazo. La ruta es **pública**: responde antes que los
middlewares de la app. El motivo de un fallo va al registro, no a la respuesta.

## Cancelar trabajo que ya nadie espera

`req.signal` se activa si la conexión se cierra antes de responder:

```ts
const response = await fetch(url, {
  signal: AbortSignal.any([req.signal, AbortSignal.timeout(45000)])
})
```

## Plazos HTTP

`timeouts` asigna `server.requestTimeout`, `headersTimeout` y `keepAliveTimeout`. `request` limita cuánto tarda en
**llegar** la petición, no cuánto tarda la respuesta.

## Desplegar

- Requiere Node 22.
- `npm run build` genera `dist/`. Ejecútala con `node dist/main.js` desde la carpeta donde estén `.env`, las vistas y
  `node_modules`.
- El puerto sale de `HTTP.port`, de `PORT` o es 3001.
- Sin terminal (CI o hosting), `fxl` no pregunta: `fxl.mods` y `fxl.boot` deben estar en `package.json`.
- Detrás de un proxy, configura `app.set('trust proxy', …)` en `HTTP.events.beforeConfig`.
- Las sesiones y otros datos que deban sobrevivir a un reinicio no van en memoria: ver [[Base-de-datos]].
