# Guía de pruebas de StockFlow con Thunder Client

Esta guía recorre las operaciones principales de productos, movimientos, stock y alertas. En cada práctica se indica qué enviar, qué respuesta esperar y qué ocurre en las capas del backend.

## 1. Preparar el entorno

### Iniciar el backend

Desde la carpeta del backend:

```powershell
py -3.14 -m flask --app "app:create_app" run --debug
```

La API estará disponible en:

```text
http://127.0.0.1:5000
```

En Thunder Client puedes crear un Environment con esta variable:

| Variable | Valor |
|---|---|
| `baseUrl` | `http://127.0.0.1:5000` |

Así, en las solicitudes puedes usar `{{baseUrl}}/api/v1/productos`. También puedes escribir la URL completa en cada request.

### Antes de empezar

- Los IDs de productos y movimientos los genera SQLite. Guarda el ID devuelto por cada creación; **no supongas que empieza en 1**.
- Los IDs de productos y movimientos son independientes entre sí.
- Usa códigos únicos para los productos. Si repites las pruebas con la misma base, cambia el sufijo, por ejemplo, de `SKU-TC-001` a `SKU-TC-002`.
- En `GET /productos`, la respuesta incluye productos activos e inactivos.
- Las alertas pueden incluir otros productos de la base. Busca el producto de prueba por su `id` o `codigo` en vez de asumir que la lista tendrá una sola fila.

## 2. Crear un producto para las pruebas

### Solicitud

- Método: `POST`
- URL: `{{baseUrl}}/api/v1/productos`
- Body: `JSON`

```json
{
  "codigo": "SKU-TC-001",
  "nombre": "Teclado de prueba",
  "precio": 29.99,
  "stock_minimo": 5
}
```

### Resultado esperado

- Estado: `201 Created`.
- La respuesta contiene el producto y un ID generado:

```json
{
  "data": {
    "id": 1,
    "codigo": "SKU-TC-001",
    "nombre": "Teclado de prueba",
    "precio": 29.99,
    "activo": true
  }
}
```

El ID del ejemplo es ilustrativo: usa el ID que te devuelva Thunder Client.

### Qué ocurre en el backend

La ruta comprueba que el cuerpo sea un objeto JSON y que estén `codigo`, `nombre` y `precio`. El servicio valida y construye el producto; el repositorio comprueba que el código no esté repetido y SQLite lo guarda. El stock empieza en cero.

La respuesta de producto no incluye `stock_minimo` ni `stock_actual`; esos valores se consultan en los endpoints de stock.

Guarda el ID como **`PRODUCTO_ID`** y reemplaza ese texto en las solicitudes siguientes.

## 3. Consultar productos

### 3.1 Listar todos

- Método: `GET`
- URL: `{{baseUrl}}/api/v1/productos`

Esperado: `200 OK` con una lista dentro de `data`.

Comprueba que aparezca el producto creado. Si la lista está vacía, confirma que la URL y el puerto son correctos.

### 3.2 Consultar uno por ID

- Método: `GET`
- URL: `{{baseUrl}}/api/v1/productos/PRODUCTO_ID`

Reemplaza `PRODUCTO_ID` por el número real, por ejemplo:

```text
http://127.0.0.1:5000/api/v1/productos/7
```

Esperado: `200 OK` y los datos del producto. Si el ID no existe, la API responde `404 Not Found`.

### Qué ocurre en el backend

Las rutas delegan en el servicio de inventario. El repositorio consulta SQLite y la API convierte el modelo a JSON. La lista se ordena por ID y, por diseño, incluye también productos inactivos.

## 4. Consultar el stock inicial y las alertas

### 4.1 Consultar stock

- Método: `GET`
- URL: `{{baseUrl}}/api/v1/stock/PRODUCTO_ID`

Esperado: `200 OK`. Para el producto recién creado, normalmente verás:

```json
{
  "data": {
    "producto": {
      "id": 1,
      "codigo": "SKU-TC-001",
      "nombre": "Teclado de prueba",
      "precio": 29.99,
      "activo": true
    },
    "stock_actual": 0,
    "stock_minimo": 5
  }
}
```

### 4.2 Consultar alertas

- Método: `GET`
- URL: `{{baseUrl}}/api/v1/stock/alertas`

Esperado: `200 OK`. Como el stock actual es `0` y el mínimo es `5`, el producto activo debe aparecer entre las alertas.

### Qué ocurre en el backend

El servicio compara el stock actual con el mínimo. Una alerta aparece cuando el producto está activo y `stock_actual < stock_minimo`. Las alertas no incluyen productos inactivos.

## 5. Registrar una entrada

- Método: `POST`
- URL: `{{baseUrl}}/api/v1/movimientos`
- Body: `JSON`

```json
{
  "producto_id": PRODUCTO_ID,
  "tipo": "ENTRADA",
  "cantidad": 10
}
```

En Thunder Client, `PRODUCTO_ID` debe ser un número, no texto. Ejemplo si el ID es `7`:

```json
{
  "producto_id": 7,
  "tipo": "ENTRADA",
  "cantidad": 10
}
```

Esperado: `201 Created`, con un movimiento similar a:

```json
{
  "data": {
    "id": 1,
    "producto_id": 7,
    "tipo": "ENTRADA",
    "cantidad": 10
  }
}
```

Guarda el ID devuelto como **`MOVIMIENTO_ID`**.

Después, vuelve a consultar `GET /api/v1/stock/PRODUCTO_ID`. El stock debe ser `10`. El producto ya no debería aparecer en alertas porque `10` no es menor que `5`.

### Qué ocurre en el backend

El servicio valida el producto, el tipo y la cantidad. Dentro de una transacción, actualiza el stock y guarda el movimiento. Si falla una de estas operaciones, la transacción revierte los cambios.

## 6. Registrar una salida válida

- Método: `POST`
- URL: `{{baseUrl}}/api/v1/movimientos`
- Body:

```json
{
  "producto_id": 7,
  "tipo": "SALIDA",
  "cantidad": 3
}
```

Usa el ID real de tu producto.

Esperado: `201 Created`. El stock debe cambiar de `10` a `7`. Como `7` sigue siendo mayor que el mínimo `5`, el producto no debería generar alerta.

### Qué ocurre en el backend

El servicio convierte `SALIDA` en un cambio negativo de stock y verifica que el resultado no quede por debajo de cero. Después registra el movimiento dentro de la misma transacción.

## 7. Consultar el historial de movimientos

### 7.1 Listar el historial

- Método: `GET`
- URL: `{{baseUrl}}/api/v1/movimientos`

Esperado: `200 OK`. Debes encontrar la entrada de `10` y la salida de `3`, ordenadas por ID de registro. Si aún no hay movimientos, la respuesta es una lista vacía:

```json
{
  "data": []
}
```

### 7.2 Consultar un movimiento

- Método: `GET`
- URL: `{{baseUrl}}/api/v1/movimientos/MOVIMIENTO_ID`

Usa el ID devuelto por el `POST` correspondiente.

Esperado: `200 OK` con ese movimiento. Si el ID no existe, responde `404 Not Found`.

### Qué ocurre en el backend

El repositorio obtiene los movimientos ordenados por ID. Los movimientos son historial: la API no permite editarlos ni eliminarlos. Para corregir una operación, se registra un movimiento compensatorio.

## 8. Actualizar un producto

`PUT` requiere siempre `codigo`, `nombre` y `precio`. `stock_minimo` y `activo` son opcionales.

- Método: `PUT`
- URL: `{{baseUrl}}/api/v1/productos/PRODUCTO_ID`
- Body:

```json
{
  "codigo": "SKU-TC-001-ACT",
  "nombre": "Teclado actualizado",
  "precio": 34.5,
  "stock_minimo": 8,
  "activo": true
}
```

Esperado: `200 OK`. El código, nombre, precio y mínimo deben quedar actualizados. El stock actual debe seguir en `7`: actualizar un producto no altera sus existencias.

Vuelve a consultar:

- `GET /api/v1/productos/PRODUCTO_ID`: verifica los datos del producto.
- `GET /api/v1/stock/PRODUCTO_ID`: verifica que el stock siga en `7` y el mínimo sea `8`.
- `GET /api/v1/stock/alertas`: el producto debe aparecer porque `7 < 8`.

### 8.1 Comprobar que los campos opcionales se conservan

Envía otro `PUT` con los tres campos requeridos, pero sin `stock_minimo` ni `activo`:

```json
{
  "codigo": "SKU-TC-001-ACT",
  "nombre": "Teclado con precio actualizado",
  "precio": 35
}
```

Esperado: `200 OK`. El mínimo debe seguir en `8` y el estado debe seguir en `true`.

### 8.2 Comprobar el límite exacto de alerta

Actualiza el mínimo para que coincida con el stock actual:

```json
{
  "codigo": "SKU-TC-001-ACT",
  "nombre": "Teclado con precio actualizado",
  "precio": 35,
  "stock_minimo": 7,
  "activo": true
}
```

Con stock `7` y mínimo `7`, el producto **no** debe generar alerta, porque la condición es estrictamente menor. Si vuelves a cambiar el mínimo a `8`, debe reaparecer.

## 9. Probar errores de validación

### 9.1 Crear producto con campos faltantes

```http
POST /api/v1/productos
```

Body:

```json
{
  "codigo": "SKU-INCOMPLETO"
}
```

Esperado: `400 Bad Request`. La respuesta indica que faltan campos obligatorios.

### 9.2 Crear producto con precio negativo

```json
{
  "codigo": "SKU-PRECIO-INVALIDO",
  "nombre": "Producto inválido",
  "precio": -1
}
```

Esperado: `400 Bad Request`. El precio no puede ser negativo.

### 9.3 Enviar un objeto que no sea producto

```json
[
  "SKU-001",
  "Teclado"
]
```

Esperado: `400 Bad Request`, porque la API espera un objeto JSON.

### 9.4 Actualizar sin un campo requerido

Envía un `PUT` al producto con este body:

```json
{
  "codigo": "SKU-TC-001-ACT",
  "nombre": "Teclado sin precio"
}
```

Esperado: `400 Bad Request`, porque falta `precio`.

### 9.5 Enviar `null` en un campo opcional

```json
{
  "codigo": "SKU-TC-001-ACT",
  "nombre": "Teclado actualizado",
  "precio": 35,
  "stock_minimo": null
}
```

Esperado: `400 Bad Request`. Para conservar el mínimo, omite la propiedad en lugar de enviarla como `null`.

### Qué ocurre en el backend

Los errores de tipo y las violaciones de reglas de negocio se devuelven como `400`. Las reglas también se validan en los modelos y servicios, no solo en la ruta HTTP.

## 10. Probar códigos duplicados

Primero crea un segundo producto con un código diferente:

```json
{
  "codigo": "SKU-TC-002",
  "nombre": "Mouse de prueba",
  "precio": 15
}
```

Guarda el ID del segundo producto.

### 10.1 Crear otro producto con el mismo código

Repite el `POST /api/v1/productos` con `"codigo": "SKU-TC-002"`.

Esperado: `409 Conflict`.

### 10.2 Actualizar el primer producto con el código del segundo

Envía un `PUT` al primer producto:

```json
{
  "codigo": "SKU-TC-002",
  "nombre": "Intento de duplicado",
  "precio": 40
}
```

Esperado: `409 Conflict`. Luego consulta el primer producto con `GET` y verifica que sus datos originales sigan intactos.

### Qué ocurre en el backend

El repositorio detecta el código repetido y lanza una excepción de dominio. La API la traduce a `409 Conflict`, tanto al crear como al actualizar.

## 11. Probar una salida que excede el stock

Con stock `7`, intenta retirar más de lo disponible:

```json
{
  "producto_id": 7,
  "tipo": "SALIDA",
  "cantidad": 99
}
```

Esperado: `400 Bad Request` por stock insuficiente.

Después verifica:

1. `GET /api/v1/stock/PRODUCTO_ID`: el stock debe seguir en `7`.
2. `GET /api/v1/movimientos`: no debe aparecer la salida rechazada.

Esto comprueba que una operación inválida no deja un movimiento parcial ni cambia el stock.

## 12. Probar entradas y salidas inválidas

Prueba por separado estos cuerpos en `POST /api/v1/movimientos`:

### Tipo no admitido

```json
{
  "producto_id": 7,
  "tipo": "AJUSTE",
  "cantidad": 1
}
```

Esperado: `400 Bad Request`. Los tipos admitidos son `ENTRADA` y `SALIDA`.

### Cantidad cero

```json
{
  "producto_id": 7,
  "tipo": "ENTRADA",
  "cantidad": 0
}
```

Esperado: `400 Bad Request`. La cantidad debe ser mayor que cero.

### Producto inexistente

```json
{
  "producto_id": 999999,
  "tipo": "ENTRADA",
  "cantidad": 1
}
```

Esperado: `400 Bad Request`, porque no se encontró ese producto. Usa un ID que no exista en tu base.

## 13. Desactivar un producto sin perder su historial

- Método: `DELETE`
- URL: `{{baseUrl}}/api/v1/productos/PRODUCTO_ID`

Esperado: `200 OK`. El producto devuelto debe tener `"activo": false`.

Comprueba después:

1. `GET /api/v1/productos/PRODUCTO_ID`: el producto sigue existiendo y figura inactivo.
2. `GET /api/v1/productos`: el producto sigue listado.
3. `GET /api/v1/stock/PRODUCTO_ID`: el stock y el mínimo siguen disponibles.
4. `GET /api/v1/movimientos`: sus movimientos anteriores se conservan.
5. `GET /api/v1/stock/alertas`: el producto inactivo no debe generar alertas.

### Intentar mover stock de un producto inactivo

Envía una entrada o salida para el producto desactivado:

```json
{
  "producto_id": 7,
  "tipo": "ENTRADA",
  "cantidad": 1
}
```

Esperado: `400 Bad Request`. No se registrará el movimiento ni se actualizará el stock.

### Reactivar el producto

Envía un `PUT` con los campos obligatorios y `"activo": true`:

```json
{
  "codigo": "SKU-TC-001-ACT",
  "nombre": "Teclado actualizado",
  "precio": 35,
  "activo": true
}
```

Esperado: `200 OK`. Como se omitió `stock_minimo`, se conserva el mínimo anterior. Una vez activo, el producto puede volver a aparecer en alertas y aceptar movimientos.

### Qué ocurre en el backend

`DELETE` es una baja lógica: cambia el estado, no elimina físicamente el producto. La base conserva las referencias desde los movimientos. El servicio rechaza nuevos movimientos mientras el producto esté inactivo.

## 14. Probar recursos inexistentes y método HTTP incorrecto

### Producto inexistente

```http
GET /api/v1/productos/999999
```

Esperado: `404 Not Found`.

### Movimiento inexistente

```http
GET /api/v1/movimientos/999999
```

Esperado: `404 Not Found`.

Usa IDs que confirmes que no existen.

### Método no permitido

Envía `POST` a:

```text
{{baseUrl}}/api/v1/stock/alertas
```

Esperado: `405 Method Not Allowed`, porque esa ruta solo admite `GET`.

Los errores HTTP también se devuelven como JSON:

```json
{
  "error": "..."
}
```

## 15. Probar CORS (opcional)

CORS se configura al iniciar la aplicación. Para permitir un frontend local en el puerto `5173`, antes de iniciar el backend ejecuta en PowerShell:

```powershell
$env:STOCKFLOW_CORS_ORIGINS = "http://localhost:5173"
py -3.14 -m flask --app "app:create_app" run
```

En Thunder Client:

1. Envía un `GET /api/v1/productos`.
2. Agrega el header `Origin` con valor `http://localhost:5173`.
3. Revisa la respuesta: debe incluir `Access-Control-Allow-Origin: http://localhost:5173`.
4. Cambia `Origin` a `http://localhost:3000`. Ese origen no debe aparecer en `Access-Control-Allow-Origin`.

Thunder Client puede mostrar la respuesta aunque el origen no esté permitido; la restricción CORS la aplica el navegador. Si cambias la variable de entorno, reinicia el backend.

## 16. Comprobar persistencia

Con la configuración predeterminada, los datos se guardan en SQLite y permanecen después de reiniciar el backend:

1. Crea un producto y guarda su ID.
2. Detén el servidor.
3. Inícialo otra vez.
4. Ejecuta `GET /api/v1/productos/PRODUCTO_ID`.

El producto debería seguir ahí. Si configuraste la base como `:memory:`, los datos se pierden al detener el proceso.

## Resumen de operaciones

| Función | Método | Ruta |
|---|---|---|
| Crear producto | `POST` | `/api/v1/productos` |
| Listar productos | `GET` | `/api/v1/productos` |
| Consultar producto | `GET` | `/api/v1/productos/<producto_id>` |
| Actualizar producto | `PUT` | `/api/v1/productos/<producto_id>` |
| Desactivar producto | `DELETE` | `/api/v1/productos/<producto_id>` |
| Registrar movimiento | `POST` | `/api/v1/movimientos` |
| Listar movimientos | `GET` | `/api/v1/movimientos` |
| Consultar movimiento | `GET` | `/api/v1/movimientos/<movimiento_id>` |
| Consultar stock | `GET` | `/api/v1/stock/<producto_id>` |
| Consultar alertas | `GET` | `/api/v1/stock/alertas` |

## Códigos de respuesta principales

| Código | Uso |
|---|---|
| `200` | Consulta, actualización o desactivación exitosa. |
| `201` | Producto o movimiento creado. |
| `400` | Datos inválidos o regla de negocio incumplida. |
| `404` | Recurso inexistente. |
| `405` | Método HTTP no permitido para la ruta. |
| `409` | Código de producto duplicado. |
| `500` | Error interno no previsto. |
