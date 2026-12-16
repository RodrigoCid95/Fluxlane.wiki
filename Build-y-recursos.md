# Build y recursos

Fluxlane compila con `esbuild`.

```bash
npm run build
```

El comando ejecuta `fxl build`, crea los bundles del runtime y copia los recursos configurados.

## Salida

Por defecto, la salida de producción es `dist`.

Estructura típica:

```text
dist/
├── main.js
├── app.js          (con http: createApp)
├── cli.js          (con cli)
├── modules/
│   ├── configs.js
│   ├── libs.js
│   ├── services.js
│   ├── http.js
│   ├── sockets.js
│   ├── workers.js
│   └── cli.js
├── package.json
└── ...
```

Los módulos dependen de `fxl.mods`. Si no usas sockets, por ejemplo, no se genera `modules/sockets.js`.

## Recursos

Configura recursos en `package.json`:

```json
{
  "fxl": {
    "resources": ["views"]
  }
}
```

Durante `fxl build`, Fluxlane copia cada recurso desde la raíz del proyecto al directorio de salida.

En el ejemplo se copia `views`, con las plantillas Liquid. No copies bases de datos: cada compilación las reemplazaría.

## Loaders

`loader` se pasa a `esbuild`.

```json
{
  "fxl": {
    "loader": {
      ".sql": "text"
    }
  }
}
```

Esto permite importar SQL como texto:

```ts
import usersSQL from './users.sql'
```

## `package.json` de salida

Si `omitAuto` es `false`, Fluxlane genera un `package.json` dentro de `outDir`. Ajusta:

- `main` a `main.js`;
- `bin` al nombre del paquete;
- `scripts.start` a `node .`;
- elimina `devDependencies`;
- elimina el bloque `fxl`.

Así el artefacto compilado puede instalar dependencias de producción y ejecutarse con:

```bash
node .
```

