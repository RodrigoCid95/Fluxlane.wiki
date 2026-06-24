# CLI y flags

El binario principal es `fxl`.

## Comandos

```bash
fxl
```

Inicializa o actualiza la estructura del proyecto. Si faltan opciones, abre preguntas interactivas.

```bash
fxl start
```

Compila en modo desarrollo, usa `.debugger` como salida por defecto y observa cambios.

```bash
fxl build
```

Compila en modo producción y usa `dist` como salida por defecto.

## Flags del CLI

Puedes evitar preguntas pasando flags:

```bash
fxl --mods http,sockets,workers --boot manual --out-dir dist
```

Disponibles:

- `--mods` o `-m`: lista separada por comas. Valores: `http`, `sockets`, `workers`.
- `--boot` o `-b`: `auto` o `manual`.
- `--omit-auto` o `-oa`: activa `omitAuto`.
- `--single-process` o `-sp`: activa `singleProcess`.
- `--out-dir` o `-od`: directorio de salida.

## Flags de la aplicación

Fluxlane también expone `getFlag(name)` en runtime. Lee argumentos del proceso.

En el ejemplo:

```json
{
  "scripts": {
    "start": "fxl start --foo bar"
  }
}
```

Y en `main.ts`:

```ts
console.log(getFlag('foo'))
```

Eso imprime:

```text
bar
```

Si un flag no tiene valor, `getFlag` devuelve `true`.

