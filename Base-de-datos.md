# Base de datos

Fluxlane no incluye cliente de base de datos: se usa como una biblioteca. El proyecto
[`example-mysql`](https://github.com/RodrigoCid95/Fluxlane/tree/main/example-mysql) muestra MySQL o MariaDB con:

- un pool creado en `config` y cerrado con `onShutdown`;
- sesiones de `express-session` guardadas en la base;
- `db migrate`, que aplica las migraciones pendientes una sola vez;
- `db purge`, que borra las sesiones vencidas;
- ruta de salud con la comprobación de la base.

## Purga con cron

Las tareas periódicas son [[Comandos-CLI]] que ejecuta el cron del servidor:

```
0 4 * * * cd /ruta/a/la/app && node dist/cli.js db purge
```

## MySQL 8 sin TLS

Si al conectar aparece `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED`, conecta con TLS. Solo si la base está en el mismo equipo o en
una red de confianza, se puede agregar `?allowPublicKeyRetrieval=true` a la URL: en una red ajena, quien esté en medio
podría obtener la contraseña. MariaDB no lo necesita.
