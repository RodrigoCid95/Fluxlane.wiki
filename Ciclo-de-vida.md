# Ciclo de vida y recursos

## Arranque

Orden en el arranque automático: configuración (y `REQUIRED_ENV`), hooks `onBoot`, bibliotecas, servidores, hooks
`onReady`.

- `onBoot(hook)`: regístralo en `config`; las bibliotecas se cargan después.
- `onReady(hook)`: cuando los servidores ya están montados.

El servidor no empieza a escuchar hasta que las bibliotecas asíncronas estén listas. Si una falla, la app termina.

```ts
export async function db() {
  const connection = await connect(env('DATABASE_URL'))
  return connection
}
```

Con `boot: "manual"`, Fluxlane no llama a `onBoot` ni `onReady`: usa `emitBoot()` y `emitReady()` desde `main.ts` si los
necesitas.

## Cierre de recursos

Lo que abra la app se cierra con `onShutdown`:

```ts
const pool = mysql.createPool({ uri: env('DATABASE_URL') })
onShutdown(() => pool.end())
```

Corre al recibir `SIGTERM` o `SIGINT`, al terminar un comando de la CLI, con `close()` de `createApp()` y en cada proceso
de workers. Los hooks corren en orden inverso al registro.

## Apagado del servidor

1. Deja de aceptar conexiones y desconecta los Sockets.
2. Espera las peticiones en curso hasta `HTTP.shutdownTimeout` (10 s por defecto) y corta las que queden.
3. Corre los demás hooks `onShutdown` y pide a los workers que cierren (espera hasta 5 s).
4. Si algo se queda colgado, el proceso termina de todos modos 5 s después del plazo.

En Windows, si el proceso principal muere de golpe, el sistema corta también a los workers sin ejecutar sus hooks.
