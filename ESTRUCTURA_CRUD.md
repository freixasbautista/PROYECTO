# StockFlow Backend

API REST para administrar productos, categorías, existencias e historial de movimientos. Está desarrollada en Python con Flask y persiste los datos en SQLite.  
**Carpeta:** `stockflow_backend/`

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

StockFlow permite crear, consultar, actualizar y desactivar productos.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/api.py`

**NUEVO** — Permite buscar productos por nombre o SKU, y filtrarlos por estado o categoría.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — Incluye gestión de categorías y asignación opcional de una categoría por producto.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/models/`, `stockflow_backend/repositories/`

StockFlow registra entradas y salidas, y permite consultar el stock actual, las alertas y el historial de movimientos.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — Incluye ajustes manuales, consultas agregadas de stock, un panel de control e informes por período y nivel de existencias.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/api.py`

Las respuestas exitosas usan el formato `{"data": ...}` y las respuestas de error usan `{"error": "Descripción del error"}`.  
**Carpeta:** `stockflow_backend/api.py`

## Estructura

El proyecto está organizado en capas; `README.md` y `CAPACIDADES.md` documentan el uso y las funcionalidades del backend.  
**Carpeta:** raíz del repositorio `stockflow_backend/`

```text
stockflow_backend/
├── README.md
├── CAPACIDADES.md
└── stockflow_backend/
    ├── api.py
    ├── app.py
    ├── database.py
    ├── exceptions.py
    ├── requirements.txt
    ├── models/
    │   ├── categoria.py
    │   ├── movimiento_stock.py
    │   ├── producto.py
    │   └── stock.py
    ├── repositories/
    │   ├── categoria_repository.py
    │   ├── movimiento_repository.py
    │   └── producto_repository.py
    ├── services/
    │   ├── dashboard_service.py
    │   ├── informe_service.py
    │   ├── inventario_service.py
    │   └── movimiento_service.py
    ├── tests/
    │   ├── test_api.py
    │   ├── test_categoria.py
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

- **`api.py`** procesa solicitudes HTTP, valida los parámetros de entrada y serializa las respuestas.  
  **Carpeta:** `stockflow_backend/`
- **`models/`** contiene las entidades y tipos de dominio, con sus validaciones.  
  **Carpeta:** `stockflow_backend/models/`
- **`services/`** implementa reglas de negocio y coordina los casos de uso.  
  **Carpeta:** `stockflow_backend/services/`
- **`repositories/`** realiza las consultas y operaciones de persistencia SQLite.  
  **Carpeta:** `stockflow_backend/repositories/`
- **`database.py`** gestiona la conexión, el esquema, las migraciones y las transacciones SQLite.  
  **Carpeta:** `stockflow_backend/`
- **`tests/`** contiene pruebas de modelos, servicios, API y persistencia.  
  **Carpeta:** `stockflow_backend/tests/`
- **`.github/`** contiene instrucciones y criterios de desarrollo del proyecto.  
  **Carpeta:** `stockflow_backend/.github/`

## Arquitectura y criterios

Las solicitudes pasan de la capa HTTP a los servicios, repositorios y finalmente a SQLite. Las rutas no contienen consultas SQL ni reglas de inventario.  
**Carpeta:** `stockflow_backend/`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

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

El proyecto usa separación por capas, validaciones explícitas, type hints, docstrings, consultas SQL parametrizadas y transacciones para operaciones relacionadas.  
**Carpeta:** `stockflow_backend/`, `stockflow_backend/models/`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

## Instalación y ejecución

Ejecuta estos comandos desde la carpeta del backend para instalar dependencias y arrancar Flask en modo desarrollo.  
**Carpeta:** `stockflow_backend/`

```powershell
py -3.14 -m pip install -r requirements.txt
py -3.14 -m flask --app "app:create_app" run --debug
```

La API queda disponible normalmente en `http://127.0.0.1:5000`. También se puede iniciar con `py -3.14 app.py`. En producción, sirve `app:create_app` con un servidor WSGI y no habilites el modo debug.  
**Carpeta:** `stockflow_backend/`

## Configuración

### Base de datos

Por defecto, SQLite usa `~/.stockflow/stockflow.db`. La ruta puede cambiarse mediante `STOCKFLOW_DB_PATH`; para pruebas se puede usar `database_path=":memory:"`.  
**Carpeta:** `stockflow_backend/database.py`

```powershell
$env:STOCKFLOW_DB_PATH = "C:\ruta\stockflow.db"
```

### CORS

Los orígenes permitidos se configuran mediante `STOCKFLOW_CORS_ORIGINS`, como una lista separada por comas. Si no se configura, CORS queda deshabilitado. CORS no reemplaza autenticación ni autorización.  
**Carpeta:** `stockflow_backend/api.py`

```powershell
$env:STOCKFLOW_CORS_ORIGINS = "http://localhost:5173,https://frontend.ejemplo.com"
```

## API REST

Todas las rutas usan el prefijo `/api/v1` y devuelven JSON.  
**Carpeta:** `stockflow_backend/api.py`

### Productos

#### Crear y consultar productos

`POST /api/v1/productos` crea un producto con `codigo`, `nombre` y `precio`. `stock_minimo` es opcional, comienza en `0` y el stock inicial siempre es `0`. Responde `201 Created`.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

```json
{
  "codigo": "SKU-001",
  "nombre": "Teclado",
  "precio": 29.99,
  "stock_minimo": 5
}
```

`GET /api/v1/productos` lista productos activos e inactivos. Se puede usar `buscar` para buscar por nombre o SKU, `activo=true|false` para filtrar por estado y `categoria_id` para filtrar por categoría.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

`GET /api/v1/productos/<producto_id>` consulta el detalle de un producto. Responde `404 Not Found` si no existe.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

#### Actualizar y desactivar productos

`PUT /api/v1/productos/<producto_id>` requiere `codigo`, `nombre` y `precio`. `stock_minimo` y `activo` son opcionales; si se omiten, se conservan. Enviar `null` para esos campos opcionales es inválido.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

`DELETE /api/v1/productos/<producto_id>` realiza una baja lógica: conserva el producto, su stock y su historial. Un producto desactivado se puede reactivar con `PUT` y `"activo": true`.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

### Categorías

**NUEVO** — `POST /api/v1/categorias` crea una categoría con `nombre` y una `descripcion` opcional. `GET /api/v1/categorias` lista todas, incluidas las desactivadas.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — `GET /api/v1/categorias/<categoria_id>` consulta una categoría; `PUT /api/v1/categorias/<categoria_id>` actualiza su nombre, descripción y estado; `DELETE /api/v1/categorias/<categoria_id>` la desactiva sin borrar su historial ni sus asociaciones.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

**NUEVO** — Cada producto puede tener una categoría opcional. Usa `PUT /api/v1/productos/<producto_id>/categoria` con `{"categoria_id": 1}` para asignarla o `{"categoria_id": null}` para quitarla. Solo se asignan categorías activas.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

### Movimientos

#### Entradas y salidas

`POST /api/v1/movimientos` registra una `ENTRADA` o `SALIDA`. Requiere `producto_id`, `tipo` y `cantidad` entera mayor que cero; el producto debe existir y estar activo. Una salida que deje stock negativo se rechaza.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — Los movimientos incluyen motivo opcional y fecha UTC.  
**Carpeta:** `stockflow_backend/models/`, `stockflow_backend/repositories/`

#### Ajustes manuales

**NUEVO** — `POST /api/v1/movimientos/ajuste` permite registrar un conteo físico. Requiere `producto_id`, `stock_nuevo` y `motivo`; la cantidad almacenada en el movimiento es la diferencia entre el stock nuevo y el actual.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/models/`

#### Consultar historial

`GET /api/v1/movimientos` lista el historial en orden de registro.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — El historial se puede filtrar por `producto_id`, `tipo`, `desde` y `hasta`; las fechas usan `AAAA-MM-DD` y los límites del período son inclusivos. Los movimientos son historial: no se editan ni eliminan.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

`GET /api/v1/movimientos/<movimiento_id>` consulta un movimiento por ID.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

### Stock

`GET /api/v1/stock/<producto_id>` consulta el producto, stock actual y mínimo. También se puede consultar el stock de un producto inactivo.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

`GET /api/v1/stock/alertas` lista productos activos cuyo stock es estrictamente menor que el mínimo. Si ambos valores son iguales, no se genera alerta.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

**NUEVO** — `GET /api/v1/stock/total` devuelve las unidades de productos activos. `GET /api/v1/stock/sin-stock` lista los productos activos con stock cero.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

### Panel de control

**NUEVO** — `GET /api/v1/dashboard` reúne cantidad de productos activos, stock total, productos sin stock, alertas bajo el mínimo, movimientos recientes, productos para reposición y productos con mayor movimiento.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

El panel muestra hasta 10 movimientos recientes y hasta 5 productos con mayor movimiento en los últimos 30 días. El ranking suma unidades de entradas y salidas, excluye ajustes y productos inactivos.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

### Informes

**NUEVO** — `GET /api/v1/informes/movimientos?desde=AAAA-MM-DD&hasta=AAAA-MM-DD` resume entradas, salidas y ajustes para un período inclusivo. Se requieren ambas fechas.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

Las entradas y salidas incluyen la cantidad de movimientos y las unidades registradas. Los ajustes incluyen cantidad, unidades incrementadas, reducidas y variación neta con signo.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — `GET /api/v1/informes/stock` agrupa productos activos en `SIN_STOCK`, `BAJO_MINIMO` y `STOCK_NORMAL`. Los productos sin stock tienen su propio grupo; para los demás, stock menor al mínimo es bajo y stock igual o superior al mínimo es normal.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

Los movimientos históricos sin fecha conocida no se incluyen en informes por período.  
**Carpeta:** `stockflow_backend/repositories/`

## Reglas del inventario

- El código/SKU del producto debe ser único y el nombre y código no pueden quedar vacíos.  
  **Carpeta:** `stockflow_backend/models/`, `stockflow_backend/repositories/`
- El precio debe ser finito y no negativo; stock y stock mínimo no pueden ser negativos.  
  **Carpeta:** `stockflow_backend/models/`, `stockflow_backend/services/`
- **NUEVO** — Cada producto tiene una categoría opcional; una categoría desactivada no se puede asignar a productos.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`
- Las entradas y salidas requieren cantidades enteras positivas y un producto activo. Una salida no puede superar el stock disponible.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/models/`
- **NUEVO** — Un ajuste establece el conteo final, registra la diferencia como cantidad firmada y requiere motivo.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/models/`
- El registro de movimientos y la actualización de existencias se ejecutan en una transacción; si falla una parte, la operación se revierte.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`, `stockflow_backend/`
- Los productos y categorías se desactivan en vez de borrarse físicamente para preservar referencias e historial.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`
- **NUEVO** — Los totales y grupos de stock de los informes incluyen solo productos activos; el stock bajo se define como actual estrictamente menor que el mínimo.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

## Persistencia

SQLite crea las tablas si no existen y aplica migraciones compatibles con los datos guardados previamente.  
**Carpeta:** `stockflow_backend/database.py`

- `productos`: código único, datos del producto, estado, existencias, mínimo y categoría opcional.  
  **Carpeta:** `stockflow_backend/database.py`
- `categorias`: nombre único, descripción y estado.  
  **Carpeta:** `stockflow_backend/database.py`
- `movimientos`: producto relacionado, tipo, cantidad, motivo y fecha UTC opcional. Los registros migrados que no tenían fecha conservan `NULL`.  
  **Carpeta:** `stockflow_backend/database.py`

La base de datos aplica claves foráneas, restricciones de integridad e índices. Las consultas usan parámetros SQL.  
**Carpeta:** `stockflow_backend/database.py`, `stockflow_backend/repositories/`

## Errores HTTP

Los errores se devuelven en JSON.  
**Carpeta:** `stockflow_backend/api.py`

| Código | Significado |
|---|---|
| `200` | Consulta, actualización o desactivación exitosa. |
| `201` | Producto, categoría o movimiento creado. |
| `400` | JSON, tipo de dato, período o regla de negocio inválidos. |
| `404` | Producto, categoría, movimiento o ruta inexistente. |
| `405` | Método HTTP no permitido para la ruta. |
| `409` | Código de producto o nombre de categoría duplicado. |
| `500` | Error interno no previsto; se registra en el log sin exponer detalles internos. |

**Carpeta para la gestión de errores:** `stockflow_backend/api.py`, `stockflow_backend/exceptions.py`

## Pruebas

Ejecuta la suite desde la carpeta interna del backend.  
**Carpeta:** `stockflow_backend/`

```powershell
py -3.14 -m pytest -q
```

La última validación ejecutada pasó **141 pruebas**, que cubren modelos, servicios, API, persistencia, filtros, informes y reglas de inventario.  
**Carpeta:** `stockflow_backend/tests/`

## Alcance actual

El backend cubre RF-01 a RF-06: productos, categorías, movimientos, control de stock, panel e informes.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

No incorpora autenticación ni autorización. CORS por sí solo no controla quién puede acceder directamente a la API.  
**Carpeta:** `stockflow_backend/api.py`

```mermaid
flowchart LR
    A[stockflow_backend/] --> B[README.md]
    A --> C[CAPACIDADES.md]
    A --> D[stockflow_backend/]

    D --> D1[api.py]
    D --> D2[app.py]
    D --> D3[database.py]
    D --> D4[exceptions.py]
    D --> D5[requirements.txt]
    D --> M[models/]
    D --> R[repositories/]
    D --> S[services/]
    D --> T[tests/]
    D --> G[.github/]

    M --> M1[categoria.py]
    M --> M2[movimiento_stock.py]
    M --> M3[producto.py]
    M --> M4[stock.py]

    R --> R1[categoria_repository.py]
    R --> R2[movimiento_repository.py]
    R --> R3[producto_repository.py]

    S --> S1[dashboard_service.py]
    S --> S2[informe_service.py]
    S --> S3[inventario_service.py]
    S --> S4[movimiento_service.py]

    T --> T1[test_api.py]
    T --> T2[test_categoria.py]
    T --> T3[test_models.py]
    T --> T4[test_persistence.py]
    T --> T5[test_services.py]

    G --> G1[copilot-instructions.md]
    G --> G2[SKILLS/]
    G2 --> G3[python-dev/]
    G3 --> G4[SKILL.md]
```

