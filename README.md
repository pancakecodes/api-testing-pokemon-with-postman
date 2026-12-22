# Pruebas automatizadas de API con Postman

[![Pruebas de API](https://github.com/pancakecodes/api-testing-pokemon-with-postman/actions/workflows/pruebas-api.yml/badge.svg)](https://github.com/pancakecodes/api-testing-pokemon-with-postman/actions/workflows/pruebas-api.yml)

Pruebas de [PokéAPI](https://pokeapi.co), una API pública de Pokémon, hechas con **Postman**. Se ejecutan solas con **Newman** y **GitHub Actions** en cada push, y generan un reporte HTML.

## Qué se prueba

| Grupo | Qué comprueba | Por qué |
| --- | --- | --- |
| Paginación | Primera y segunda página, y un límite no válido | Los listados suelen fallar al repetir o perder resultados entre páginas |
| Flujo encadenado | Pokémon → tipo → habilidad → especie → evolución | Cada petición usa datos de otra anterior, como haría una aplicación real |
| Errores | Cinco recursos que no existen devuelven 404 | Una API debe fallar de forma clara, no solo funcionar cuando todo va bien |
| Seguridad | HTTP redirige a HTTPS y se envía la cabecera HSTS | Protege los datos en tránsito |
| Métodos HTTP | GET, HEAD y OPTIONS funcionan; POST, PUT, PATCH, DELETE y TRACE se rechazan | La API es de solo lectura y nadie debe poder modificar sus datos |
| Con datos | Seis Pokémon leídos de un CSV | Se añaden casos nuevos sin escribir código |

Todas las peticiones comprueban además el tiempo de respuesta. Las `GET`, salvo la redirección, comprueban también que el contenido sea JSON.

## Ejecutarlo

### Desde Postman

1. Importa los archivos `.json` de la carpeta [`postman`](postman).
2. Elige el entorno **PokéAPI** arriba a la derecha.
3. Abre **PokéAPI - Pruebas funcionales** y pulsa **Run**.
4. Para **PokéAPI - Pruebas con datos**, pulsa **Run** y selecciona `postman/data/pokemon.csv` como archivo de datos.

### Desde la terminal

Necesitas [Node.js](https://nodejs.org) 20 o superior.

```bash
git clone https://github.com/pancakecodes/api-testing-pokemon-with-postman.git
cd api-testing-pokemon-with-postman
npm ci --ignore-scripts
npm test
```

Los reportes quedan en `reports/api.html` y `reports/datos.html`.

### En GitHub

En la pestaña **Actions**, abre una ejecución y descarga **reportes-html** al final de la página.

## Añadir un caso

Agrega una fila a `postman/data/pokemon.csv`:

```csv
nombre,id,tipo,habilidad
eevee,133,normal,adaptability
```

## Estructura

```
postman/
  pokeapi.collection.json         Pruebas funcionales
  pokeapi-datos.collection.json   Prueba que se repite por cada fila del CSV
  pokeapi.environment.json        URL de la API y tiempo máximo de respuesta
  data/pokemon.csv                Datos de prueba
.github/workflows/pruebas-api.yml Ejecución automática
SECURITY.md                       Medidas de seguridad
```

## Decisiones

- **El tiempo máximo es de 5 segundos.** La API es pública y su velocidad varía. Un límite más estricto daría fallos que no son errores reales. Se cambia con `maxMs` en el entorno.
- **Se validan datos estables.** Se comprueba el id o el tipo de Pikachu, pero no el total de Pokémon, porque crece con cada juego nuevo.
- **Los métodos de escritura se prueban como rechazo.** PokéAPI no permite crear, modificar ni borrar. Hoy responde 403, y la prueba acepta también 405, el código estándar para un método no permitido.
- **Un límite no numérico devuelve 200, no un error.** Es el comportamiento observado en la API, y la prueba avisa si cambia.
