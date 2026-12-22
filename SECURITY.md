# Seguridad

## Cómo está protegido este repositorio

| Riesgo | Medida |
| --- | --- |
| Subir una contraseña o token por error | PokéAPI es pública y no pide credenciales, así que aquí no hay ninguna. `.gitignore` excluye `.env`, claves y archivos `*.local.json`. |
| Que un cambio malicioso use el workflow para modificar el repo | El workflow solo tiene permiso de lectura y no usa secretos. |
| Que alguien altere una acción de GitHub que usamos | Cada acción está fijada a un commit exacto, no a una versión que se pueda mover. |
| Que una dependencia instale código inesperado | `npm ci` instala las versiones exactas de `package-lock.json`, sin ejecutar scripts de instalación. |
| Dependencias con vulnerabilidades | Dependabot propone actualizaciones cada mes y el workflow falla si hay una vulnerabilidad crítica. |

## Riesgo conocido

Newman todavía depende de versiones antiguas de `@faker-js/faker` y `csv-parse`, y `npm audit` las marca. Sus versiones corregidas cambian de forma incompatible con Newman. Aquí solo procesan las colecciones y el CSV de este repositorio, así que **no ejecutes colecciones ni archivos CSV de origen desconocido**.

El resto de dependencias señaladas se corrigió con `overrides` en `package.json`.

## Uso responsable de PokéAPI

Las pruebas hacen pocas peticiones y no buscan forzar ni saturar el servicio. Las de escritura (`POST`, `PUT`, `PATCH` y `DELETE`) son una por método, con datos inofensivos, y solo comprueban que la API las rechaza. No uses este proyecto para pruebas de carga ni de ataque contra PokéAPI.

## Avisar de un problema

Usa la pestaña **Security** del repositorio si está disponible. Si no, abre un issue pidiendo un contacto privado, sin incluir los detalles.
