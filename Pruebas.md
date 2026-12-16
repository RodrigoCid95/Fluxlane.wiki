# Pruebas y revisión de tipos

## Probar rutas con `createApp()`

Con el módulo `http`, `fxl build` genera `dist/app.js`:

```js
const { createApp } = require('./dist/app.js')

const { app, close } = await createApp()
const server = app.listen(0)
const response = await fetch(`http://localhost:${server.address().port}/users`)
server.close()
await close()
```

`createApp()` carga la configuración y las bibliotecas, corre `onBoot` y `onReady` y arma la app sin abrir el puerto. No
ejecuta `main.ts` ni levanta los Sockets. Cada proceso tiene una sola app.

## Revisar tipos

`esbuild` quita los tipos sin comprobarlos. Para revisarlos al compilar:

```bash
npx fxl build --typecheck
```

o en `package.json`:

```json
{ "fxl": { "typecheck": true } }
```

Necesita `typescript` en el proyecto. Si hay un error, no se compila.
