# Comandos CLI

El módulo `cli` sirve para tareas que no son peticiones: migraciones, purgas, altas. Actívalo con `"cli"` en `fxl.mods`.

## Controlador

En `controllers/cli/index.ts` (o `controllers/cli.ts`):

```ts
const listSchema = {
  all: { type: 'boolean', alias: 'a', description: 'Incluye las vencidas' },
  limit: { type: 'number', default: 20 }
} satisfies FXLCli.Schema

@CommandGroup('sessions', 'Sesiones')
export class Sessions {
  @Library('db') private db: any

  @Command('list', listSchema, 'Lista sesiones')
  async list(args: FXLCli.Args<typeof listSchema>) {
    logger.info(`Límite: ${args.limit}`)
  }
}
```

Sin `@CommandGroup`, el grupo es el nombre de la clase.

## Ejecutar

```bash
node dist/cli.js sessions list --all --limit 5
npx fxl sessions list
node dist/cli.js help
```

Los campos del esquema admiten `type` (`string`, `number`, `boolean`), `required`, `default`, `alias`, `enum`,
`pattern`, `array` y `description`. Lo que no es una opción llega en `args.arguments`.

El comando espera a las bibliotecas asíncronas y al terminar corre los hooks `onShutdown`. Sale con 0 si fue bien y con 1
si falló. En la CLI no hay `emitToWorker`.
