# StockFlow Backend

API REST para administrar productos, existencias y movimientos de inventario. Está desarrollada en Python con Flask y persiste los datos en SQLite.

## Contenido

- [Descripción general](#descripción-general)
- [Estructura](#estructura)
- [Arquitectura y criterios](#arquitectura-y-criterios)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Configuración](#configuración)
- [API REST](#api-rest)
- [Reglas del inventario](#reglas-del-inventario)
- [Persistencia](#persistencia)
- [Errores HTTP](#errores-http)
- [Pruebas](#pruebas)
- [Alcance actual](#alcance-actual)

## Descripción general

StockFlow permite:

- Crear, consultar, actualizar y desactivar productos.
- Registrar entradas y salidas de stock.
- Consultar el historial de movimientos.
- Consultar existencias por producto.
- Obtener alertas para productos activos cuyo stock está por debajo del mínimo configurado.

Las respuestas de la API usan JSON. Las respuestas exitosas siguen el formato:

```json
{
  "data": {}
}
```

Las respuestas de error siguen este formato:

```json
{
  "error": "Descripción del error"
}
```

## Estructura

```text
stockflow_backend/
├── api.py
├── app.py
├── database.py
├── exceptions.py
├── requirements.txt
├── models/
│   ├── init.py
│   ├── producto.py
│   ├── movimiento_stock.py
│   └── stock.py
├── repositories/
│   ├── init.py
│   ├── producto_repository.py
│   └── movimiento_repository.py
├── services/
│   ├── init.py
│   ├── inventario_service.py
│   └── movimiento_service.py
├── tests/
│   ├── init.py
│   ├── test_api.py
│   ├── test_models.py
│   ├── test_persistence.py
│   └── test_services.py
└── .github/
    ├── copilot-instructions.md
    └── SKILLS/
        └── python-dev/
            └── SKILL.md
```

### Responsabilidad de cada parte

- **`api.py`**: define las rutas, procesa solicitudes HTTP, valida la forma de los cuerpos JSON y convierte los resultados en respuestas HTTP.
- **`app.py`**: punto de entrada alternativo para iniciar la aplicación.
- **`models/`**: entidades y tipos de dominio, con validaciones propias.
- **`services/`**: reglas de negocio y coordinación de los casos de uso.
- **`repositories/`**: consultas y operaciones de persistencia SQLite.
- **`database.py`**: conexión, esquema, índices y transacciones de SQLite.
- **`exceptions.py`**: excepciones compartidas entre capas.
- **`tests/`**: pruebas de modelos, servicios, API y persistencia.
- **`.github/`**: instrucciones y criterios de desarrollo del proyecto.

## Arquitectura y criterios

El código separa las responsabilidades para que las rutas HTTP no contengan consultas SQL ni reglas de inventario:

```text
Cliente HTTP
    ↓
api.py (rutas Flask y JSON)
    ↓
services/ (casos de uso y reglas de negocio)
    ↓
repositories/ (persistencia)
    ↓
database.py (SQLite)
```

Los modelos representan los conceptos del negocio, como `Producto`, `MovimientoStock` y `Stock`.

El proyecto aplica estos criterios:

- **Separación por capas:** cada componente tiene una responsabilidad específica.
- **Programación orientada a objetos:** los modelos agrupan datos y validaciones.
- **Validación explícita:** los datos inválidos generan errores en vez de continuar con valores incorrectos.
- **Type hints y docstrings:** documentan los tipos y el propósito de las funciones principales.
- **SQL parametrizado:** los valores se enlazan a las consultas, en lugar de concatenarse.
- **Transacciones:** operaciones relacionadas sobre stock e historial se confirman o revierten juntas.
- **Pruebas con pytest:** cubren comportamiento de API, reglas, validaciones y persistencia.

## Instalación y ejecución

Desde la carpeta `stockflow_backend`:

```powershell
py -3.14 -m pip install -r requirements.txt
```

Para desarrollo local con Flask y modo debug:

```powershell
py -3.14 -m flask --app "app:create_app" run --debug
```

La API queda disponible normalmente en:

```text
http://127.0.0.1:5000
```

También se puede iniciar directamente sin modo debug:

```powershell
py -3.14 app.py
```

Para producción, debe servirse la fábrica `app:create_app` mediante un servidor WSGI. No se debe habilitar el modo debug en producción.

## Configuración

### Base de datos

Por defecto, SQLite crea la base en:

```text
~/.stockflow/stockflow.db
```

Se puede cambiar la ubicación con `STOCKFLOW_DB_PATH`. Para usar una base temporal en memoria durante pruebas, se puede pasar `database_path=":memory:"` a `create_app`.

Ejemplo en PowerShell:

```powershell
$env:STOCKFLOW_DB_PATH = "C:\ruta\stockflow.db"
```

### CORS

Los orígenes permitidos se configuran mediante `STOCKFLOW_CORS_ORIGINS`, con una lista separada por comas. Deben incluir esquema, dominio y puerto cuando corresponda.

```powershell
$env:STOCKFLOW_CORS_ORIGINS = "http://localhost:5173,https://frontend.ejemplo.com"
```

Si la variable no está definida o queda vacía, CORS no se habilita. Configura aquí los orígenes reales del frontend antes de conectarlo. CORS no reemplaza autenticación ni autorización.

## API REST

Todas las rutas usan el prefijo:

```text
/api/v1
```

### Productos

#### Crear producto

```http
POST /api/v1/productos
```

Campos requeridos: `codigo`, `nombre` y `precio`. `stock_minimo` es opcional y, si se omite, comienza en `0`. El stock inicial es `0`.

Ejemplo:

```json
{
  "codigo": "SKU-001",
  "nombre": "Teclado",
  "precio": 29.99,
  "stock_minimo": 5
}
```

Responde `201 Created`. El identificador lo genera SQLite. La respuesta incluye el ID, código, nombre, precio y estado `activo`; no incluye el stock ni el mínimo.

#### Listar productos

```http
GET /api/v1/productos
```

Responde `200 OK` con una lista. Incluye productos activos e inactivos.

#### Consultar un producto

```http
GET /api/v1/productos/<producto_id>
```

Responde `200 OK` si existe o `404 Not Found` si no existe.

#### Actualizar producto

```http
PUT /api/v1/productos/<producto_id>
```

`codigo`, `nombre` y `precio` son obligatorios. `stock_minimo` y `activo` son opcionales: si se omiten, se conservan sus valores actuales. Enviar `null` para estos campos opcionales es inválido.

Ejemplo:

```json
{
  "codigo": "SKU-001-A",
  "nombre": "Teclado actualizado",
  "precio": 32.5,
  "stock_minimo": 8,
  "activo": true
}
```

Responde `200 OK`, `404 Not Found` si el producto no existe o `409 Conflict` si el código ya pertenece a otro producto.

#### Desactivar producto

```http
DELETE /api/v1/productos/<producto_id>
```

Es una **baja lógica**: no borra el registro ni su stock o movimientos; establece `activo` en `false`. Responde `200 OK` con el producto desactivado o `404 Not Found` si no existe.

Se puede reactivar mediante `PUT` con `"activo": true`.

### Movimientos

#### Registrar una entrada o salida

```http
POST /api/v1/movimientos
```

Campos requeridos:

- `producto_id`: ID de un producto existente y activo.
- `tipo`: `ENTRADA` o `SALIDA`.
- `cantidad`: entero mayor que cero.

Ejemplo de entrada:

```json
{
  "producto_id": 1,
  "tipo": "ENTRADA",
  "cantidad": 10
}
```

Ejemplo de salida:

```json
{
  "producto_id": 1,
  "tipo": "SALIDA",
  "cantidad": 3
}
```

Responde `201 Created`. Una salida que deje el stock en negativo se rechaza.

#### Consultar historial

```http
GET /api/v1/movimientos
```

Responde `200 OK` con todos los movimientos en orden de registro. Si no existen movimientos, devuelve una lista vacía.

Cada registro contiene el ID del movimiento, el ID del producto, el tipo y la cantidad.

#### Consultar un movimiento

```http
GET /api/v1/movimientos/<movimiento_id>
```

Responde `200 OK` si existe o `404 Not Found` si no existe.

Los movimientos son historial: la API no ofrece edición ni eliminación. Para corregir una operación, se registra un movimiento compensatorio.

### Stock

#### Consultar stock de un producto

```http
GET /api/v1/stock/<producto_id>
```

Responde con el producto, su stock actual y su mínimo configurado. También se puede consultar el stock de un producto inactivo.

Ejemplo de respuesta:

```json
{
  "data": {
    "producto": {
      "id": 1,
      "codigo": "SKU-001",
      "nombre": "Teclado",
      "precio": 29.99,
      "activo": true
    },
    "stock_actual": 7,
    "stock_minimo": 5
  }
}
```

#### Consultar alertas

```http
GET /api/v1/stock/alertas
```

Devuelve los productos **activos** cuyo stock actual es estrictamente menor que el mínimo. Si el stock es igual al mínimo, no se genera alerta. Los productos inactivos quedan excluidos.

## Reglas del inventario

- El código del producto debe ser único.
- El código y el nombre no pueden quedar vacíos.
- El precio no puede ser negativo ni no finito.
- El stock y el mínimo no pueden ser negativos.
- Un movimiento debe tener tipo válido y cantidad positiva.
- No se puede registrar un movimiento para un producto inexistente o inactivo.
- Una salida no puede superar el stock disponible.
- El registro del movimiento y la actualización del stock ocurren dentro de una transacción. Si falla una parte, se revierte la operación.
- Los productos se desactivan en vez de borrarse físicamente para conservar referencias e historial.

## Persistencia

SQLite crea las tablas si aún no existen:

- `productos`: ID autoincremental, código único, nombre, precio, estado, stock actual y stock mínimo.
- `movimientos`: ID autoincremental, producto relacionado, tipo y cantidad.

La base aplica restricciones de integridad, incluida la prohibición de stock negativo y la protección de productos referenciados por movimientos. Las consultas de datos usan parámetros SQL.

## Errores HTTP

| Código | Significado |
|---|---|
| `200` | Consulta, actualización o desactivación exitosa. |
| `201` | Producto o movimiento creado. |
| `400` | JSON, tipo de dato o regla de negocio inválidos. |
| `404` | Producto, movimiento o ruta inexistente. |
| `405` | Método HTTP no permitido para la ruta. |
| `409` | Código de producto duplicado. |
| `500` | Error interno no previsto; se registra en el log sin exponer detalles internos. |

Los errores se devuelven en JSON, por ejemplo:

```json
{
  "error": "Stock insuficiente para registrar la salida."
}
```

## Pruebas

Ejecutar la suite desde la carpeta del backend:

```powershell
py -3.14 -m pytest -q
```

Las pruebas cubren modelos, servicios, persistencia, rutas HTTP, CORS, validaciones, transacciones y rollback.

## Alcance actual

El backend ofrece CRUD de productos con desactivación lógica, registro y consulta de movimientos, consulta de stock y alertas. No incorpora autenticación o autorización; CORS por sí solo no controla quién puede acceder directamente a la API.
