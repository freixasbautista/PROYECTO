# StockFlow Backend

API REST desarrollada con Flask y SQLite para administrar productos, categorías, existencias e historial de movimientos.  
**Carpeta:** `stockflow_backend/`

Las respuestas exitosas usan el formato `{"data": ...}` y las respuestas de error usan `{"error": "mensaje"}`.  
**Carpeta:** `stockflow_backend/api.py`

## Funcionalidades implementadas

### RF-01 — Gestión de productos

Crear, consultar, actualizar y desactivar productos. El código/SKU es único; las bajas son lógicas y conservan el stock y el historial.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — Buscar por nombre o SKU y filtrar por estado y categoría. Cada producto puede tener una categoría opcional.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

### RF-02 — Gestión de categorías

**NUEVO** — Crear, listar, consultar, actualizar y desactivar categorías. Asignar o quitar una categoría de un producto; solo se pueden asignar categorías activas.  
**Carpeta:** `stockflow_backend/models/`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

### RF-03 — Gestión de movimientos

Registrar entradas y salidas, y consultar el historial. Las salidas no pueden dejar el stock negativo.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — Filtrar movimientos por producto, tipo y período. Los movimientos guardan fecha UTC y pueden incluir un motivo.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/models/`, `stockflow_backend/repositories/`

**NUEVO** — Registrar ajustes manuales enviando el stock contado y un motivo obligatorio. El movimiento guarda la diferencia entre el stock anterior y el nuevo.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/models/`

### RF-04 — Control de stock

Consultar stock actual, stock mínimo y alertas. Las alertas incluyen productos activos cuyo stock es estrictamente menor que el mínimo.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — Consultar el stock total y los productos activos sin stock. Las métricas agregadas consideran únicamente productos activos.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

### RF-05 — Panel de control

**NUEVO** — Consultar métricas del inventario, movimientos recientes, productos para reposición y productos con mayor movimiento mediante `GET /api/v1/dashboard`.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

El panel muestra hasta 10 movimientos recientes y hasta 5 productos con mayor movimiento de los últimos 30 días. El ranking suma entradas y salidas, excluye ajustes y productos inactivos.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

### RF-06 — Informes

**NUEVO** — Resumir entradas, salidas y ajustes para un período mediante `GET /api/v1/informes/movimientos`. Entradas y salidas incluyen cantidad de movimientos y unidades. Los ajustes incluyen incrementos, reducciones y variación neta.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

**NUEVO** — Agrupar productos activos por nivel de stock mediante `GET /api/v1/informes/stock`: `SIN_STOCK`, `BAJO_MINIMO` y `STOCK_NORMAL`. El stock igual al mínimo se considera normal; los productos sin stock tienen su propio grupo.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

Los informes por período requieren `desde` y `hasta` en formato `AAAA-MM-DD`, con ambas fechas inclusivas. Los movimientos históricos sin fecha conocida no se incluyen en el período.  
**Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

## Endpoints principales

| Método | Endpoint | Función |
|---|---|---|
| `POST` | `/api/v1/productos` | Crear un producto. |
| `GET` | `/api/v1/productos` | Listar y filtrar productos. |
| `GET` | `/api/v1/productos/<id>` | Consultar un producto. |
| `PUT` | `/api/v1/productos/<id>` | Actualizar o reactivar un producto. |
| `DELETE` | `/api/v1/productos/<id>` | Desactivar un producto. |
| `POST` | `/api/v1/categorias` | Crear una categoría. |
| `GET` | `/api/v1/categorias` | Listar categorías. |
| `PUT` | `/api/v1/productos/<id>/categoria` | Asignar o quitar una categoría. |
| `POST` | `/api/v1/movimientos` | Registrar una entrada o salida. |
| `POST` | `/api/v1/movimientos/ajuste` | Registrar un ajuste de stock. |
| `GET` | `/api/v1/movimientos` | Consultar y filtrar movimientos. |
| `GET` | `/api/v1/stock/<producto_id>` | Consultar stock de un producto. |
| `GET` | `/api/v1/stock/total` | Consultar stock total activo. |
| `GET` | `/api/v1/stock/sin-stock` | Listar productos activos sin stock. |
| `GET` | `/api/v1/stock/alertas` | Listar productos bajo el mínimo. |
| `GET` | `/api/v1/dashboard` | Consultar el panel de control. |
| `GET` | `/api/v1/informes/movimientos?desde=AAAA-MM-DD&hasta=AAAA-MM-DD` | Resumir movimientos del período. |
| `GET` | `/api/v1/informes/stock` | Agrupar productos por nivel de stock. |

Las rutas están definidas en la API Flask y delegan las reglas de negocio y persistencia a sus respectivas capas.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

## Paso a paso para probar la API

Ejecuta estos pasos en PowerShell. Mantén el servidor abierto en una terminal y ejecuta las solicitudes desde otra.  
**Carpeta:** `stockflow_backend/`

### 1. Instalar dependencias e iniciar el servidor

Desde la carpeta del repositorio, entra al backend, instala las dependencias e inicia Flask.  
**Carpeta:** `stockflow_backend/`

```powershell
Set-Location .\stockflow_backend
py -3.14 -m pip install -r requirements.txt
py -3.14 -m flask --app "app:create_app" run
```

La API queda disponible normalmente en `http://127.0.0.1:5000`.  
**Carpeta:** `stockflow_backend/`

### 2. Preparar la terminal para las solicitudes

Abre una segunda terminal de PowerShell y define la URL base. Ejecuta los pasos siguientes en esa misma terminal para conservar las variables.  
**Carpeta:** `stockflow_backend/`

```powershell
$base = "http://127.0.0.1:5000/api/v1"
```

### 3. Crear una categoría y productos

Crea una categoría y guarda su ID para asignarla a un producto.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

```powershell
$categoria = Invoke-RestMethod `
  -Method Post `
  -Uri "$base/categorias" `
  -ContentType "application/json" `
  -Body (@{
    nombre = "Accesorios demo"
    descripcion = "Categoría para probar la API"
  } | ConvertTo-Json)

$categoriaId = $categoria.data.id
```

Crea tres productos para probar los grupos de stock: uno que quedará bajo el mínimo, uno sin stock y uno con stock igual a su mínimo.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

```powershell
$bajo = Invoke-RestMethod `
  -Method Post `
  -Uri "$base/productos" `
  -ContentType "application/json" `
  -Body (@{
    codigo = "SKU-DEMO-BAJO"
    nombre = "Producto bajo mínimo"
    precio = 10
    stock_minimo = 5
  } | ConvertTo-Json)

$sinStock = Invoke-RestMethod `
  -Method Post `
  -Uri "$base/productos" `
  -ContentType "application/json" `
  -Body (@{
    codigo = "SKU-DEMO-CERO"
    nombre = "Producto sin stock"
    precio = 8
    stock_minimo = 0
  } | ConvertTo-Json)

$normal = Invoke-RestMethod `
  -Method Post `
  -Uri "$base/productos" `
  -ContentType "application/json" `
  -Body (@{
    codigo = "SKU-DEMO-NORMAL"
    nombre = "Producto normal"
    precio = 12
    stock_minimo = 3
  } | ConvertTo-Json)

$bajoId = $bajo.data.id
$sinStockId = $sinStock.data.id
$normalId = $normal.data.id
```

### 4. Asignar la categoría y probar búsqueda y filtros

Asigna la categoría al producto y busca por SKU filtrando por estado y categoría.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

```powershell
Invoke-RestMethod `
  -Method Put `
  -Uri "$base/productos/$bajoId/categoria" `
  -ContentType "application/json" `
  -Body (@{ categoria_id = $categoriaId } | ConvertTo-Json)

Invoke-RestMethod `
  -Method Get `
  -Uri "$base/productos?buscar=SKU-DEMO-BAJO&activo=true&categoria_id=$categoriaId"
```

### 5. Registrar entradas, salidas y ajustes

Registra movimientos para que el primer producto termine con stock `4`, inferior a su mínimo `5`, y el tercero termine exactamente en su mínimo `3`.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

```powershell
$entrada = Invoke-RestMethod `
  -Method Post `
  -Uri "$base/movimientos" `
  -ContentType "application/json" `
  -Body (@{
    producto_id = $bajoId
    tipo = "ENTRADA"
    cantidad = 8
  } | ConvertTo-Json)

Invoke-RestMethod `
  -Method Post `
  -Uri "$base/movimientos" `
  -ContentType "application/json" `
  -Body (@{
    producto_id = $bajoId
    tipo = "SALIDA"
    cantidad = 2
  } | ConvertTo-Json)

Invoke-RestMethod `
  -Method Post `
  -Uri "$base/movimientos/ajuste" `
  -ContentType "application/json" `
  -Body (@{
    producto_id = $bajoId
    stock_nuevo = 9
    motivo = "Ajuste positivo de prueba"
  } | ConvertTo-Json)

Invoke-RestMethod `
  -Method Post `
  -Uri "$base/movimientos/ajuste" `
  -ContentType "application/json" `
  -Body (@{
    producto_id = $bajoId
    stock_nuevo = 4
    motivo = "Ajuste negativo de prueba"
  } | ConvertTo-Json)

Invoke-RestMethod `
  -Method Post `
  -Uri "$base/movimientos" `
  -ContentType "application/json" `
  -Body (@{
    producto_id = $normalId
    tipo = "ENTRADA"
    cantidad = 3
  } | ConvertTo-Json)
```

### 6. Probar historial, consultas de stock y panel

Consulta los movimientos del producto durante el día en que se registraron.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

```powershell
$dia = $entrada.data.fecha.Substring(0, 10)

Invoke-RestMethod `
  -Method Get `
  -Uri "$base/movimientos?producto_id=$bajoId&desde=$dia&hasta=$dia"
```

Consulta stock total, productos sin stock, alertas y el panel. El producto bajo mínimo debe aparecer en alertas y el producto con stock `3` no debe aparecer como bajo.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

```powershell
Invoke-RestMethod -Method Get -Uri "$base/stock/total"
Invoke-RestMethod -Method Get -Uri "$base/stock/sin-stock"
Invoke-RestMethod -Method Get -Uri "$base/stock/alertas"
Invoke-RestMethod -Method Get -Uri "$base/dashboard"
```

### 7. Probar los informes

Usa el día del movimiento de entrada para consultar el resumen. Deberías ver entradas, salidas y ajustes, incluidos los incrementos, reducciones y la variación neta.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

```powershell
Invoke-RestMethod `
  -Method Get `
  -Uri "$base/informes/movimientos?desde=$dia&hasta=$dia"
```

Consulta los productos agrupados por nivel. Deberías encontrar un producto en cada grupo: `SIN_STOCK`, `BAJO_MINIMO` y `STOCK_NORMAL`.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`, `stockflow_backend/repositories/`

```powershell
Invoke-RestMethod -Method Get -Uri "$base/informes/stock"
```

### 8. Ejecutar las pruebas automáticas

Desde la carpeta interna `stockflow_backend`, ejecuta toda la suite. La última ejecución registrada pasó 141 pruebas.  
**Carpeta:** `stockflow_backend/tests/`

```powershell
Set-Location .\stockflow_backend
py -3.14 -m pytest -q
```

## Reglas del inventario

- El código/SKU debe ser único y el nombre y el código no pueden quedar vacíos.  
  **Carpeta:** `stockflow_backend/models/`, `stockflow_backend/repositories/`
- El precio debe ser finito y no negativo; el stock y el stock mínimo no pueden ser negativos.  
  **Carpeta:** `stockflow_backend/models/`, `stockflow_backend/services/`
- **NUEVO** — Cada producto puede tener una categoría opcional. No se pueden asignar categorías desactivadas.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`
- Una entrada o salida debe registrar una cantidad positiva y afectar a un producto activo. Una salida no puede superar el stock disponible.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/models/`
- **NUEVO** — Un ajuste registra el stock contado, conserva la diferencia con signo y requiere un motivo.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/models/`
- El registro del movimiento y la actualización de stock se ejecutan en una transacción. Si una parte falla, se revierte la operación.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`, `stockflow_backend/`
- Los productos y categorías se desactivan en vez de borrarse físicamente para conservar referencias e historial.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`
- **NUEVO** — El stock total, los productos sin stock y los grupos del informe de stock consideran únicamente productos activos.  
  **Carpeta:** `stockflow_backend/services/`, `stockflow_backend/repositories/`

## Persistencia

SQLite crea las tablas si no existen y aplica migraciones compatibles con los datos guardados previamente.  
**Carpeta:** `stockflow_backend/database.py`

- `productos`: código único, datos del producto, estado, stock actual, mínimo y categoría opcional.  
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

## Alcance actual

El backend cubre RF-01 a RF-06: productos, categorías, movimientos, control de stock, panel e informes.  
**Carpeta:** `stockflow_backend/api.py`, `stockflow_backend/services/`

No incorpora autenticación ni autorización. CORS por sí solo no controla quién puede acceder directamente a la API.  
**Carpeta:** `stockflow_backend/api.py`
