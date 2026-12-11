# Pruebas de API · Restful Booker (Postman + Newman)

[![API tests](https://github.com/dnbravo04/api-testing-postman/actions/workflows/api-tests.yml/badge.svg)](https://github.com/dnbravo04/api-testing-postman/actions/workflows/api-tests.yml)

Suite de pruebas de API sobre [Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html), una API pública de reservas hecha para practicar QA. La colección se diseña en **Postman** y corre en **GitHub Actions** con **Newman**, con reporte HTML como artefacto.

**Resultado:** 22 requests, 50 verificaciones y **7 defectos reportados**.

## Qué cubre

| Carpeta | Casos | Qué valida |
|---|---|---|
| 01 · Salud del servicio | TC-01 | Smoke test: la API responde. |
| 02 · Autenticación | TC-02 – TC-03 | Token con credenciales válidas; sin token con credenciales inválidas. |
| 03 · Flujo CRUD | TC-04 – TC-10 | Camino feliz encadenado con variables: crear → consultar → filtrar → PUT → PATCH → borrar → confirmar 404. Validación de **contrato con JSON Schema**. |
| 04 · Seguridad y negativos | TC-11 – TC-14 | PUT, PATCH y DELETE sin token o con token falso → 403. ID inexistente → 404. |
| 05 · Defectos conocidos | BUG-01 – BUG-07 | Documentan el comportamiento actual de cada defecto (ver abajo). |
| 06 · Data-driven | TC-15 | Una iteración por fila de [`data/reservas.csv`](data/reservas.csv), incluido el valor límite precio = 0. |

Además, todas las respuestas deben llegar en menos de 5 s. Cada prueba que crea una reserva la borra al final para no dejar basura en el ambiente.

## Defectos encontrados

| ID | Severidad | Pasos | Esperado | Obtenido |
|---|---|---|---|---|
| BUG-01 | Media | `POST /auth` con contraseña incorrecta | `401 Unauthorized` | `200 OK` con `{"reason":"Bad credentials"}` |
| BUG-02 | Media | `POST /booking` solo con `firstname` | `400` indicando los campos faltantes | `500 Internal Server Error` |
| BUG-03 | Alta | `POST /booking` con `checkout` anterior a `checkin` | `400`, reserva rechazada | `200`, la reserva se crea |
| BUG-04 | Alta | `POST /booking` con `totalprice: -50` | `400` | `200`, se guarda precio negativo |
| BUG-05 | Alta | `POST /booking` con `checkin: "no-es-una-fecha"` | `400` | `200`, se guarda `"0NaN-aN-aN"` |
| BUG-06 | Media | `POST /booking` con `totalprice: "cien"` | `400` | `200`, se guarda `totalprice: null` |
| BUG-07 | Baja | `DELETE /booking/999999999` con token válido | `404 Not Found` | `405 Method Not Allowed` |

> **Por qué las pruebas de defectos pasan en verde:** verifican el comportamiento *actual*. Si la API se corrige, la prueba falla y avisa que hay que cerrar el reporte. Así la suite no queda roja de forma permanente y sigue sirviendo como prueba de regresión.

Observaciones de diseño, no defectos: `GET /ping` responde `201` y `DELETE` responde `201`. Están documentados así por la API y las pruebas lo asumen.

## Cómo correrlo

```bash
npm install
npm test            # suite principal + reporte en reports/reporte.html
npm run test:data   # suite data-driven con el CSV
```

También puedes importar `collections/*.json` en Postman y usar el Collection Runner.

En CI, la suite corre con cada push, cada pull request y cada lunes, para detectar cambios en la API. Los reportes HTML quedan como artefacto en cada ejecución.

## Estructura

```
collections/
  restful-booker.postman_collection.json   # 22 requests con scripts de prueba
  restful-booker.postman_environment.json  # baseUrl y credenciales públicas de práctica
data/reservas.csv                          # datos para la suite data-driven
.github/workflows/api-tests.yml            # CI con Newman + reporte htmlextra
```

---
Autor: **Diego Bravo Arias**, QA Analyst · [Portafolio](https://dnbravo.web.app) · [LinkedIn](https://www.linkedin.com/in/dnbravo04/)
