# Servicios y librerías

Fluxlane permite inyectar configuraciones, librerías y servicios en clases mediante decoradores.

## Configuraciones

Exporta configuraciones desde `config/index.ts`:

```ts
export const database: Database.Config = {
  path: path.resolve(process.cwd(), 'data.db')
}
```

Obtén la configuración directamente:

```ts
const db = getConfig('database')
```

O inyéctala:

```ts
export class DatabaseLibrary {
  @Config('database')
  private config!: Database.Config
}
```

## Librerías

Las librerías se exportan desde `libraries/index.ts`.

```ts
export * from './database'
```

El ejemplo implementa `Database` extendiendo `sqlite3.Database`:

```ts
import sqlite3 from 'sqlite3'
import usersQuery from './users.sql'

export class Database extends sqlite3.Database {
  constructor() {
    const { path }: Database.Config = getConfig('database')
    super(path)
    this.run(usersQuery)
  }
}
```

Como el proyecto configura `".sql": "text"` en `fxl.loader`, `users.sql` se importa como texto y se ejecuta al crear la conexión.

Luego pueden inyectarse con `@Library`:

```ts
import type { Database } from 'sqlite3'

export class MiServicio {
  @Library('Database')
  private database!: Database
}
```

Si el export es una función, se llama una vez; si es una clase, se instancia; si devuelve una promesa, la app espera a que
esté lista antes de escuchar. Lo que abran se cierra con `onShutdown` (ver [[Ciclo-de-vida]]).

Son una buena capa para recursos técnicos: base de datos, clientes de APIs, sistemas de archivos, colas, caches o loggers.

## Servicios y modelos

Los servicios se exportan desde `services/index.ts`:

```ts
export class MiServicio {
  public createUser(newUser: User.New): void {
    // ...
  }
}
```

En controladores se inyectan con `@Service` o `@Model`:

```ts
export class IndexController {
  @Model('MiServicio')
  private model!: Models<'MiServicio'>
}
```

`@Model` es un alias de `@Service`. Úsalo si te ayuda a expresar una capa tipo MVC.

## Tipado de inyecciones

Fluxlane declara tipos globales derivados de tus módulos:

```ts
type ServicesModule = typeof import('services')
type Services<T extends keyof ServicesModule> = InstanceType<ServicesModule[T]>
type Models<T extends keyof ServicesModule> = Services<T>
```

Por eso esta forma conserva autocompletado:

```ts
@Service('MiServicio')
private service!: Services<'MiServicio'>
```

## Ciclo de vida

Fluxlane crea instancias de servicios y librerías desde los módulos compilados. Las propiedades decoradas se definen como getters, así que se resuelven al acceder a ellas.

Esto evita pasar dependencias manualmente al constructor de cada controlador y mantiene los controladores centrados en rutas o eventos.
