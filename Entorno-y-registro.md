# Entorno y registro

## Variables de entorno

Si existe `.env` en la carpeta desde la que corre la app, se carga al arrancar. Las variables que ya estén definidas en el
entorno tienen prioridad. `FXL_ENV_FILE` cambia el nombre del archivo.

`env(nombre, valorPorDefecto)` está disponible en todos los módulos:

```ts
const url = env('DATABASE_URL')
const limit = Number(env('LIMIT', '10'))
```

No subas `.env` al repositorio.

## Variables obligatorias

En `config/index.ts`:

```ts
export const REQUIRED_ENV = ['DATABASE_URL', 'SESSION_SECRET']
```

Si falta alguna (o está vacía), el servidor, `createApp()` y la CLI terminan diciendo cuáles faltan, antes de cargar las
bibliotecas.

## `logger`

```ts
logger.debug('…')
logger.info('…')
logger.warn('…')
logger.error('…')
```

`LOG_LEVEL` admite `debug`, `info`, `warn`, `error` y `silent`. Por defecto es `info` en una compilación y `debug` en
desarrollo.
