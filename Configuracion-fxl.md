# Configuración `fxl`

Fluxlane lee la configuración desde el bloque `fxl` de `package.json`.

```json
{
  "fxl": {
    "mods": ["http", "sockets", "workers"],
    "boot": "manual",
    "resources": ["views"],
    "loader": {
      ".sql": "text"
    },
    "omitAuto": false,
    "outDir": "dist",
    "singleProcess": false,
    "typecheck": false
  }
}
```

## `mods`

Lista de módulos activos:

- `http`: compila y registra controladores HTTP.
- `sockets`: compila y registra controladores Socket.IO.
- `workers`: compila y registra controladores worker.
- `cli`: compila los comandos de terminal.

`mods` y `boot` son obligatorios cuando no hay terminal que responda preguntas.

## `boot`

Define cómo arranca la aplicación:

- `auto`: Fluxlane inicia automáticamente los módulos activos.
- `manual`: Fluxlane compila `main.ts` y tú llamas `initHttpServer`, `initSocketsServer` e `initWorkerServer`.

El ejemplo usa `manual` para iniciar workers, HTTP y sockets en un orden explícito.

## `resources`

Archivos o carpetas que se copian al directorio de salida al compilar.

```json
"resources": ["views"]
```

Es útil para vistas, archivos estáticos, bases SQLite, plantillas, certificados o assets necesarios en runtime.

## `loader`

Configuración de loaders de `esbuild`.

```json
"loader": {
  ".sql": "text"
}
```

En el ejemplo permite importar archivos `.sql` como texto desde la librería de base de datos.

## `omitAuto`

Cuando es `false`, Fluxlane genera automatización de arranque y un `package.json` de salida durante `fxl build`.

Cuando es `true`, Fluxlane omite esa automatización y expone helpers para que tu runtime controle más detalles.

## `outDir`

Directorio de salida. Por defecto:

- `.debugger` durante `fxl start`;
- `dist` durante `fxl build`.

## `singleProcess`

Afecta al módulo de workers. Si es `true`, los workers se ejecutan dentro del mismo proceso usando emitters internos. Si es `false`, Fluxlane crea un proceso hijo con `child_process.fork`.


## `typecheck`

Si es `true`, `fxl build` revisa los tipos antes de compilar (ver [[Pruebas]]).
