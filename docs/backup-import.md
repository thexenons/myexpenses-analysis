# Importación de copias de seguridad de MyExpenses

## Contrato soportado

El importador busca por defecto en `data/` el ZIP de MyExpenses con el timestamp
válido más reciente en su nombre y genera un único `data/app-dataset.json`. La
copia original, la base SQLite y las preferencias no se publican ni se extraen
al disco.

La implementación admite los esquemas SQLite `189`, `190`, `191`, `192` y `193`, conservando
la versión real de la copia en `source.schemaVersion`. El esquema `189` se
verificó con MyExpenses `4.1.0.2` (`versionCode 871`) y el `190` con `4.1.2`
(`versionCode 880`). El `191` se contrastó contra la migración oficial y la
suite sintética. Cualquier otra versión falla antes de consultar datos
financieros; las tablas y columnas requeridas se validan para las tres
versiones.

La migración oficial `189 → 190` únicamente reclasifica `XAU`, `XAG`, `XPT` y
`XPD` como `COMMODITY` en `currency.commodity_type`. No cambia las tablas ni las
consultas financieras usadas. Se reutiliza el adaptador de `v189`, aceptando el
nuevo tipo de materia prima sin alterar importes, categorías, splits ni
transferencias. La migración `190 → 191` tampoco altera tablas ni consultas:
rellena `currency.fraction_digits` sólo para monedas usadas por cuentas que aún
no lo tenían. El importador ya exige de forma explícita una precisión válida
para cada moneda usada. No se migra ni se modifica la base original.

Las versiones `192` y `193` se contrastaron únicamente contra el esquema real de un backup 193:
las tablas y columnas del contrato 189 se conservan y solo aparecen las tablas auxiliares
`transactions_fts*` (búsqueda de texto), que el importador no lee.

```sh
pnpm data:import-backup -- \
  --input-directory data
```

Sin opciones basta con `pnpm data:import-backup`. La selección usa exclusivamente
`myexpenses-backup-AAAAMMDD-HHMMSS.zip`, valida la fecha civil y no desciende a
subdirectorios. `--input` permite fijar una copia concreta y es incompatible con
`--input-directory`.

La salida predeterminada es `data/app-dataset.json`; `--output` permite elegir
otra ruta. La zona predeterminada es siempre `Europe/Madrid`; `--time-zone`
queda disponible como override explícito.

Este JSON es una entrada privada, no un asset web. Antes de iniciar o construir
la aplicación hay que ejecutar `pnpm data:encrypt`; consulta
[protección de la build estática](static-authentication.md).

Para un proceso no interactivo, `data:encrypt` recibe la frase fija desde un
fichero privado:

```sh
pnpm data:encrypt -- --passphrase-file /ruta/privada/vault.passphrase
```

El worker pCloud no invoca el prompt: selecciona el backup remoto más reciente
y recibe `MYEXPENSES_VAULT_PASSPHRASE` del entorno para su pipeline completo.
El CLI `pnpm deploy:sync-pcloud` sólo descarga el ZIP en `data/`; no importa ni
cifra y no requiere esa frase. En local, estos pasos se ejecutan por separado.

La relación entre la versión y el esquema está declarada en el código oficial:

- [BaseTransactionDatabase.kt, esquema 189](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/provider/BaseTransactionDatabase.kt#L25-L37)
- [Migración oficial al esquema 190](https://github.com/mtotschnig/MyExpenses/commit/ca26771f8a0dd42e846b10995a0cdd2cf9d8e4cc)
- [Versión 191 y migración oficial](https://github.com/mtotschnig/MyExpenses/blob/31246c3576ac0668d2e00f7a5fc69f05306c941a/myExpenses/src/main/java/org/totschnig/myexpenses/provider/BaseTransactionDatabase.kt#L36)
- [Despacho de la migración 191](https://github.com/mtotschnig/MyExpenses/blob/31246c3576ac0668d2e00f7a5fc69f05306c941a/myExpenses/src/main/java/org/totschnig/myexpenses/provider/TransactionDatabase.java#L2129-L2135)
- [Versión 4.1.2 verificada el 9 de septiembre de 2026](https://github.com/mtotschnig/MyExpenses/blob/da6bec0ec9db140a49c7b386d19f60cf1bd98e4d/build.gradle#L15-L16)
- [Tipos de moneda, incluido COMMODITY](https://github.com/mtotschnig/MyExpenses/blob/da6bec0ec9db140a49c7b386d19f60cf1bd98e4d/myExpenses/src/main/java/org/totschnig/myexpenses/model/CurrencyUnit.kt#L14-L21)
- [BackupUtils.kt, nombres de las entradas](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/provider/BackupUtils.kt#L22-L43)
- [ZipUtils.kt, contenido del ZIP y adjuntos](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/util/ZipUtils.kt#L28-L82)

## Tratamiento seguro y portable

El proceso usa `yauzl` y `sql.js`; no necesita `unzip`, `sqlite3`, Python ni una
versión concreta de SQLite instalada en Ubuntu. La base se lee en memoria y se
cierra siempre al terminar.

Antes de consultar datos se comprueba:

- que la entrada `BACKUP` sea una SQLite válida y que `PRAGMA quick_check`
  devuelva `ok`;
- que no existan violaciones de claves foráneas;
- que `PRAGMA user_version` sea `189`, `190`, `191`, `192` o `193` y estén presentes las tablas
  y columnas usadas;
- que el ZIP no contenga cifrado, enlaces simbólicos, rutas atravesables,
  duplicados, métodos de compresión inesperados o tamaños/ratios superiores a
  los límites configurados;
- que sólo aparezcan `BACKUP`, `BACKUP_PREF`, el DataStore opcional y adjuntos
  bajo `Pictures/`.

`BACKUP_PREF` se procesa mediante una lista cerrada. Sólo se leen políticas
financieras no sensibles: moneda doméstica, comienzo de mes/semana,
transferencias en histórico, fecha/hora y proveedor de cambio. Claves de
licencia, correo, contraseñas, tokens, destinos cloud, IBAN y BIC nunca se
copian al dataset ni se muestran en logs. Del DataStore protobuf sólo se
materializan las claves exactas `budgetFilter_<id>` y
`budgetAggregateNeutral_<id>` de presupuestos existentes; se eliminan sus
labels y se resuelven IDs a UUID. El resto permanece opaco. Los adjuntos
tampoco se publican.

El wire se valida contra el
[proto oficial de AndroidX DataStore](https://android.googlesource.com/platform/frameworks/support/+/f2e05c341382db64d127118a13451dcaa554b702/datastore/datastore-preferences-core/datastore-preferences-proto/src/main/proto/preferences.proto),
y la persistencia JSON contra
[FilterPersistence de r871](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/provider/filter/FilterPersistence.kt#L22-L55).

Las copias `data/myexpenses-backup-*.zip`, `data/app-dataset.json` y la bóveda
generada están ignoradas por Git. Vite sólo permite solicitar bajo `/data/` la
bóveda cifrada. El dataset claro sirve como entrada local de `data:encrypt` y no
entra en `dist/`.

## Semántica financiera

El adaptador toma como referencia las consultas de MyExpenses r871:

- [agrupación de movimientos y archivos](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/provider/DbConstants.kt#L845-L939)
- [sumas y saldos de cuentas](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/provider/DbConstants.kt#L595-L711)
- [tipos de categoría](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/db2/RepositoryCategory.kt#L40-L48)
- [conversión a moneda doméstica y prorrateo de splits](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/provider/DbConstants.kt#L957-L974)
- [fechas en la zona horaria del dispositivo](https://github.com/mtotschnig/MyExpenses/blob/2552049968fd00c3d52f92cb78b39e899cd0f059/myExpenses/src/main/java/org/totschnig/myexpenses/util/DateUtils.kt#L25-L58)

Las reglas fijadas son:

- «excluir del total» (`exclude_from_totals`) se conserva como dato de origen,
  pero no excluye ninguna cuenta de los análisis: participan todas las cuentas
  raíz (`parent_id IS NULL`), incluidas las de deuda. Las cuentas hijas siguen
  fuera de los totales para evitar doble conteo; por esta decisión, los totales
  de la aplicación pueden diferir del total nativo que respeta ese flag;
- se excluye el padre técnico de un split y se conserva cada parte con toda su
  procedencia;
- en datos archivados se excluye la envoltura y se conserva su contenido, para
  no contar dos veces;
- `VOID` permanece visible para auditoría, pero aporta cero a métricas y saldos;
- gasto e ingreso respetan el tipo raíz de categoría; una categoría neutral se
  clasifica por el signo;
- cualquier categoría de tipo transferencia se contabiliza como transferencia,
  exista o no un enlace real entre cuentas;
- los importes permanecen como enteros en unidades menores y usan los dígitos
  fraccionarios de su moneda;
- EUR usa identidad; las cuentas extranjeras estáticas usan
  `account_exchangerates`; las dinámicas usan su equivalente almacenado y los
  splits se prorratean desde el equivalente del padre;
- una tasa necesaria ausente aborta la importación; nunca se supone paridad con
  EUR.

`DEBT` es una vista propia definida exclusivamente por el tipo nativo de cuenta
`_LIABILITY_` (`accounts.type = 5`). `REAL_CASH` contiene el resto. Ambas parten
de los mismos apuntes que `ALL` y el importador verifica para cada subtotal:

```text
ALL = DEBT + REAL_CASH
```

## Oráculo de la copia de referencia

La copia `myexpenses-backup-20260822-210453.zip` tiene SHA-256
`ec6e298ea1075e089770ac678603500f5f71f8e5f894b190fda1e5f06e435ab4`; su
entrada SQLite tiene SHA-256
`85527ceade3f436927a56f881723ba8b78f3d1d5f59d5e93d150787552210742`.
Procesada con `Europe/Madrid`, produce 39 cuentas, 81 categorías reales y
13.022 apuntes canónicos:

| Métrica | Total | Sólo `_LIABILITY_` | Flujo real |
|---|---:|---:|---:|
| Apertura | 39.210,91 € | 23.540,62 € | 15.670,29 € |
| Ingresos | 87.634,05 € | 0,10 € | 87.633,95 € |
| Gastos firmados | -50.016,52 € | 50.866,27 € | -100.882,79 € |
| Transferencias | 1.820,96 € | 121,31 € | 1.699,65 € |
| Movimiento | 39.438,49 € | 50.987,68 € | -11.549,19 € |
| Saldo histórico | 78.649,40 € | 74.528,30 € | 4.121,10 € |
| Valoración por cuenta | 78.649,39 € | 74.528,30 € | 4.121,09 € |

Los gastos de `_LIABILITY_` son positivos porque MyExpenses mantiene la
clasificación de la categoría aunque el importe tenga signo inverso. El neto y
la partición siguen cuadrando; no se fuerza artificialmente el signo.
