# Pruebas automatizadas de API con Postman

[![Pruebas de API](https://github.com/pancakecodes/api-testing-pokemon-with-postman/actions/workflows/pruebas-api.yml/badge.svg)](https://github.com/pancakecodes/api-testing-pokemon-with-postman/actions/workflows/pruebas-api.yml)

Pruebas de dos API públicas hechas con **Postman**. Se ejecutan solas con **Newman** y **GitHub Actions** en cada push, y generan reportes HTML.

| API | Para qué se usa aquí |
| --- | --- |
| [PokéAPI](https://pokeapi.co) | API principal, con datos de Pokémon. Es de solo lectura. |
| [Restful-Booker](https://restful-booker.herokuapp.com) | Reservas de hotel ficticias. Está hecha para practicar pruebas y permite crear, modificar y borrar. |

## Qué se prueba

### Métodos HTTP

| Método | PokéAPI | Restful-Booker |
| --- | --- | --- |
| `GET` | Lee Pokémon, tipos, habilidades y evoluciones | Lee la reserva y confirma cada cambio |
| `HEAD` | Devuelve las cabeceras sin cuerpo | Devuelve las cabeceras sin cuerpo |
| `OPTIONS` | Solo permite `GET` y `HEAD` | Permite leer, modificar y borrar |
| `POST` | Rechazado | Inicia sesión y crea una reserva |
| `PUT` | Rechazado | Reemplaza la reserva completa |
| `PATCH` | Rechazado | Cambia solo el nombre |
| `DELETE` | Rechazado | Borra la reserva y confirma que ya no existe |
| `TRACE` | Rechazado | No se prueba |

### PokéAPI

| Grupo | Qué comprueba | Por qué |
| --- | --- | --- |
| Paginación | Primera y segunda página, y un límite no válido | Los listados suelen fallar al repetir o perder resultados entre páginas |
| Flujo encadenado | Pokémon → tipo → habilidad → especie → evolución | Cada petición usa datos de otra anterior, como haría una aplicación real |
| Errores | Cinco recursos que no existen devuelven 404 | Una API debe fallar de forma clara, no solo funcionar cuando todo va bien |
| Seguridad | HTTP redirige a HTTPS y se envía la cabecera HSTS | Protege los datos en tránsito |
| Métodos HTTP | Los métodos de escritura se rechazan | Nadie debe poder modificar los datos de una API de solo lectura |
| Con datos | Seis Pokémon leídos de un CSV | Se añaden casos nuevos sin escribir código |

### Restful-Booker

| Grupo | Qué comprueba | Por qué |
| --- | --- | --- |
| Acceso | Una contraseña incorrecta no entrega un token y la correcta sí | El token es lo que protege los datos |
| Crear y leer | La reserva creada se puede leer después | Una respuesta correcta no garantiza que los datos se guardaran |
| Seguridad | `PUT`, `PATCH` y `DELETE` sin token se rechazan y la reserva no cambia | Nadie debe modificar datos sin permiso |
| Modificar y borrar | Cada cambio se guarda, y la reserva borrada devuelve 404 | Completa el ciclo y limpia los datos de prueba |

## Comportamientos encontrados en Restful-Booker

Su web avisa de que incluye errores a propósito para practicar. Estos aparecieron al preparar las pruebas:

| Petición | Respuesta | Lo esperable |
| --- | --- | --- |
| `POST /auth` con contraseña incorrecta | 200 con `"Bad credentials"` | 401 |
| `DELETE /booking/{id}` | 201 (Created) | 200 o 204 |
| `POST /booking` sin campos obligatorios | 500 | 400 |

Las pruebas no exigen estos códigos, para que no fallen si algún día se corrigen. El tercer caso se comprobó a mano y no está en la colección.

## Ejecutarlo

### Desde Postman

1. Importa los archivos `.json` de la carpeta [`postman`](postman).
2. Elige arriba a la derecha el entorno con el mismo nombre que la API: **PokéAPI** o **Restful-Booker**.
3. Abre la colección y pulsa **Run**. Ejecútala completa, porque unas peticiones usan datos de otras.
4. En **PokéAPI - Pruebas con datos**, selecciona además `postman/data/pokemon.csv` como archivo de datos.

### Desde la terminal

Necesitas [Node.js](https://nodejs.org) 20 o superior.

```bash
git clone https://github.com/pancakecodes/api-testing-pokemon-with-postman.git
cd api-testing-pokemon-with-postman
npm ci --ignore-scripts
npm test
```

También puedes ejecutar solo una parte:

| Comando | Qué ejecuta | Reporte |
| --- | --- | --- |
| `npm run test:api` | PokéAPI | `reports/api.html` |
| `npm run test:datos` | PokéAPI con los datos del CSV | `reports/datos.html` |
| `npm run test:reservas` | Restful-Booker | `reports/reservas.html` |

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
  pokeapi.collection.json         Pruebas funcionales de PokéAPI
  pokeapi-datos.collection.json   Prueba que se repite por cada fila del CSV
  pokeapi.environment.json        URL de la API y tiempo máximo de respuesta
  restful-booker.collection.json  Ciclo completo de una reserva
  restful-booker.environment.json URL, tiempo máximo y acceso público de demostración
  data/pokemon.csv                Datos de prueba
.github/workflows/pruebas-api.yml Ejecución automática
SECURITY.md                       Medidas de seguridad
```

## Decisiones

- **El tiempo máximo es de 5 segundos en PokéAPI y 10 en Restful-Booker.** Son API públicas y su velocidad varía. Un límite más estricto daría fallos que no son errores reales. Se cambia con `maxMs` en el entorno.
- **Se validan datos estables.** Se comprueba el id o el tipo de Pikachu, pero no el total de Pokémon, porque crece con cada juego nuevo.
- **En PokéAPI, los métodos de escritura se prueban como rechazo.** PokéAPI no permite crear, modificar ni borrar. Hoy responde 403, y la prueba acepta también 405, el código estándar para un método no permitido.
- **Cada ejecución crea su propia reserva y la borra al final.** Restful-Booker es compartida y se reinicia cada 10 minutos. Si el reinicio coincide con una ejecución, puede fallar: vuelve a lanzarla.
- **Un límite no numérico devuelve 200, no un error.** Es el comportamiento observado en la API, y la prueba avisa si cambia.
