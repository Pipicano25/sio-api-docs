# Business Reporting API

> **Autor:** pipicano25 Anderson Daniel Pipicano Ruiz

[← Índice](../index.md) · [Autenticación](../guias/autenticacion.md) · [Permisos](../guias/permisos.md) · [Errores](../guias/errores.md) · [Parámetros](../parametros/README.md)

## Introducción

Business Reporting genera, **bajo demanda y solo en lectura**, cuatro reportes de negocio por empresa o por sucursal: productos más vendidos, ventas por sucursal, compras del período y evolución de existencias. Cada reporte existe en dos rutas (empresa y sucursal) y puede devolverse en JSON o descargarse en CSV. Además tiene reportes solo por empresa: ventas, compras y ventas por empleado mes a mes, vencimientos por lote y cinco contratos analíticos en JSON (rendimiento de ventas, rentabilidad, salud de inventario, mermas e insumos de precios; fichas 15 a 19). No almacena datos propios: consulta Sales, Purchase, Inventory, Commercial Relationship, Product Catalog y Operational Context en cada solicitud.

## Responsabilidad

- Autorizar el alcance con Operational Context (membresía `ACTIVE`, sucursales de la empresa) antes de consultar cualquier otro servicio.
- Agregar la información de los servicios propietarios **con el token del usuario**: el usuario necesita el permiso del reporte y el permiso de lectura del servicio propietario.
- Entregar reportes consistentes: nunca parciales; si una dependencia falla, responde `503`.

## Datos del servicio

| Campo | Valor |
|---|---|
| URL base | `https://sio-business-reporting-dev.onrender.com/api/v1` |
| Salud | `https://sio-business-reporting-dev.onrender.com/health/live`, `/health/ready` |
| Swagger / OpenAPI | [/docs](https://sio-business-reporting-dev.onrender.com/docs) · [/openapi.json](https://sio-business-reporting-dev.onrender.com/openapi.json) |
| Formato de error | Problem Details con `code` `BUSINESS_REPORTING.*` y `trace_id` |
| Operaciones en el contrato desplegado | 10 (8 reportes + 2 de salud) |
| Verificación | OpenAPI de Render del 2026-10-19 cruzado con `services/business-reporting-service` |

## Autenticación y permisos

Todas las rutas salvo `/health/*` exigen `Authorization: Bearer <ACCESS_TOKEN>`. Cada reporte exige **dos permisos**: el del reporte (lo evalúa Business Reporting) y el de lectura del servicio propietario (lo evalúa ese servicio cuando Business Reporting le reenvía el token del usuario). Si falta el segundo, la respuesta también es `403 BUSINESS_REPORTING.FORBIDDEN`.

| Reporte | Permiso del reporte | Permiso del propietario | Grupos de la plantilla que tienen ambos |
|---|---|---|---|
| Productos más vendidos | `perm:business-reporting:top_selling_products:read` | `perm:sales:sales:read` (Sales) | `superadmin`, `admin`, `Ventas` |
| Ventas por sucursal | `perm:business-reporting:sales_by_branch:read` | `perm:sales:sales:read` | `superadmin`, `admin`, `Ventas` |
| Compras | `perm:business-reporting:purchases:read` | `perm:purchase:purchases:read` (Purchase) | `superadmin`, `admin`, `Compras` |
| Evolución de existencias | `perm:business-reporting:stock_evolution:read` | `perm:inventory:stock_evolution:read` (Inventory) | `superadmin`, `admin`, `Inventario` |
| Ventas mes a mes | `perm:business-reporting:top_selling_products:read` | `perm:sales:sales:read` | `superadmin`, `admin`, `Ventas` |
| Compras mes a mes | `perm:business-reporting:purchases:read` | `perm:purchase:purchases:read` | `superadmin`, `admin`, `Compras` |
| Ventas por empleado mes a mes | `perm:business-reporting:sales_by_employee:read` | `perm:sales:sales:read` | `superadmin`, `admin` (solo administración) |
| Vencimientos por lote | `perm:business-reporting:stock_evolution:read` | `perm:inventory:balances:read` (Inventory) | `superadmin`, `admin`, `Inventario` |
| Rendimiento de ventas | `perm:business-reporting:sales_by_employee:read` | `perm:sales:sales:read` | `superadmin`, `admin` (solo administración) |
| Rentabilidad | `perm:business-reporting:sales_by_employee:read` | `perm:sales:sales:read` + `perm:sales:sales:read-profitability` | `superadmin`, `admin` (solo administración) |
| Salud de inventario | `perm:business-reporting:stock_evolution:read` | `perm:inventory:stock_evolution:read` | `superadmin`, `admin`, `Inventario` |
| Mermas (ajustes negativos) | `perm:business-reporting:stock_evolution:read` | `perm:inventory:adjustments:read` (costos con `perm:inventory:valuation:read`) | `superadmin`, `admin`, `Inventario` |
| Insumos de precios | `perm:business-reporting:sales_by_employee:read` | Lectura de `company_products`, `company_product_presentations`, `price_lists` y `price_list_items` (Commercial Relationship), `perm:product-catalog:products:read`, `perm:inventory:balances:read` (costos con `perm:inventory:valuation:read`) y `perm:sales:sales:read-profitability` | `superadmin`, `admin` (solo administración) |

`Ventas` tiene los dos reportes de ventas: productos más vendidos y ventas por sucursal (este último desde 2026-12-06). Los reportes mes a mes de ventas y de compras reutilizan los permisos de productos más vendidos y de compras. Ventas por empleado tiene permiso propio (2026-12-12) porque muestra el desempeño de cada persona: solo lo tiene el grupo `admin` (y el superadministrador, que tiene todos). Los contratos de rendimiento, rentabilidad e insumos de precios reutilizan ese permiso: también son solo de administración. Los de salud de inventario y mermas reutilizan el de evolución de existencias.

## Alcance de datos

| Regla | Detalle |
|---|---|
| Empresa | El usuario debe tener membresía `ACTIVE` en `company_id`; si no, o si la empresa no existe, `404 BUSINESS_REPORTING.NOT_FOUND` (sin distinguir el caso) |
| Sucursales en rutas de empresa | Sin `branch_id`: todas las sucursales `ACTIVE` de la empresa (en compras y existencias también las inactivas, que pueden conservar datos). Con `branch_id` (repetible, máx. 100): esas sucursales, que deben pertenecer a la empresa (`404` si alguna no) |
| Rutas por sucursal | `branch_id` va en la ruta; debe ser de la empresa (`404` si no). No se admite `branch_id` por consulta (`422`) |
| Asignación a la sucursal | **No se exige** que el usuario tenga asignada la sucursal: con membresía y permisos puede consultar cualquier sucursal de la empresa |

## Parámetros comunes a todos los reportes

| Parámetro | Dónde | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | Membresía `ACTIVE` | [company_id](../parametros/company-id.md) |
| `branch_id` | ruta (rutas por sucursal) o query repetible (rutas de empresa; máx. 100) | UUID | Según la ruta | De la empresa | [branch_id](../parametros/branch-id.md) |
| `date_from` | query | date `YYYY-MM-DD` | Sí | — | — |
| `date_to` | query | date `YYYY-MM-DD` | Sí | ≥ `date_from` (`INVALID_DATE_RANGE`); período ≤ 1 096 días (`PERIOD_TOO_LONG`); no posterior a hoy en la zona horaria de la empresa (`DATE_IN_FUTURE`) | — |
| `format` | query | `json` \| `csv` | No (`json`) | — | — |
| `bom` | query | boolean | No (`true`) | Solo afecta a CSV: antepone la marca de orden de bytes UTF-8 para Excel | — |

Todos los `422` de período llegan como `BUSINESS_REPORTING.VALIDATION_ERROR` con `errors[]` (`field`, `message`, `code`).

### Respuesta JSON común

Todos los reportes incluyen: `report` (nombre del reporte), `company_id`, `date_from`, `date_to`, `generated_at` (date-time), `criteria` (objeto con los parámetros aplicados; verificado en el código: productos más vendidos `{sales_status: "CONFIRMED", date_basis: "operation_date", rank_by}`, ventas por sucursal `{sales_status: "CONFIRMED", date_basis: "operation_date"}`, compras `{date_basis: "operation_date", categories: [...]}`, evolución de existencias `{date_basis: "created_at", from, to, consolidation: "by_product"}`, ventas mes a mes `{sales_status: "CONFIRMED", date_basis: "operation_date", rank_by, limit}`, compras mes a mes `{purchases_status: "CONFIRMED", date_basis: "operation_date", rank_by, limit}`) y, según la ruta, `branch_ids` (empresa) o `branch_id`, `branch_code`, `branch_name` (sucursal). Los importes y cantidades son **cadenas decimales** (por ejemplo `"1250000.00"`), nunca números flotantes.

### Descarga CSV

Con `format=csv` la respuesta es `text/csv; charset=utf-8` con cabecera `Content-Disposition: attachment; filename="<reporte>-<company_id>-<date_from>-<date_to>.csv"` (las rutas por sucursal añaden el `branch_id` al nombre). Separador coma, fin de línea CRLF, misma información que el JSON. En compras y existencias el CSV incluye **todas las páginas**, con un máximo de 50 000 filas (si se supera, `422`). El servidor dedica hasta 120 s a un CSV y 10 s a un JSON; si una dependencia no responde a tiempo, `503`.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/purchases?date_from=2026-10-01&date_to=2026-10-19&format=csv' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -o compras.csv
```

## Tabla de endpoints

| # | Método | Ruta relativa | Descripción | Permiso del reporte | Clase | Ficha |
|---|---|---|---|---|---|---|
| 1 | `GET` | `/health/live` (sin prefijo) | Proceso vivo | Ninguno | `READ` | [Ver](#1-get-healthlive) |
| 2 | `GET` | `/health/ready` (sin prefijo) | Configuración válida y JWKS disponible | Ninguno | `READ` | [Ver](#2-get-healthready) |
| 3 | `GET` | `/companies/{company_id}/reports/top-selling-products` | Productos más vendidos de la empresa | `perm:business-reporting:top_selling_products:read` | `READ` | [Ver](#3-get-companiescompany_idreportstop-selling-products) |
| 4 | `GET` | `/companies/{company_id}/branches/{branch_id}/reports/top-selling-products` | Productos más vendidos de una sucursal | ídem | `READ` | [Ver](#4-get-companiescompany_idbranchesbranch_idreportstop-selling-products) |
| 5 | `GET` | `/companies/{company_id}/reports/sales-by-branch` | Ventas por sucursal (comparativo) | `perm:business-reporting:sales_by_branch:read` | `READ` | [Ver](#5-get-companiescompany_idreportssales-by-branch) |
| 6 | `GET` | `/companies/{company_id}/branches/{branch_id}/reports/sales-by-branch` | Ventas de una sucursal | ídem | `READ` | [Ver](#6-get-companiescompany_idbranchesbranch_idreportssales-by-branch) |
| 7 | `GET` | `/companies/{company_id}/reports/purchases` | Compras del período (empresa) | `perm:business-reporting:purchases:read` | `READ` | [Ver](#7-get-companiescompany_idreportspurchases) |
| 8 | `GET` | `/companies/{company_id}/branches/{branch_id}/reports/purchases` | Compras del período (sucursal) | ídem | `READ` | [Ver](#8-get-companiescompany_idbranchesbranch_idreportspurchases) |
| 9 | `GET` | `/companies/{company_id}/reports/stock-evolution` | Evolución de existencias consolidada | `perm:business-reporting:stock_evolution:read` | `READ` | [Ver](#9-get-companiescompany_idreportsstock-evolution) |
| 10 | `GET` | `/companies/{company_id}/branches/{branch_id}/reports/stock-evolution` | Evolución de existencias de una sucursal | ídem | `READ` | [Ver](#10-get-companiescompany_idbranchesbranch_idreportsstock-evolution) |
| 11 | `GET` | `/companies/{company_id}/reports/sales-by-month` | Ventas mes a mes con los productos más vendidos de cada mes | `perm:business-reporting:top_selling_products:read` | `READ` | [Ver](#11-get-companiescompany_idreportssales-by-month) |
| 12 | `GET` | `/companies/{company_id}/reports/purchases-by-month` | Compras mes a mes con los productos más comprados de cada mes | `perm:business-reporting:purchases:read` | `READ` | [Ver](#12-get-companiescompany_idreportspurchases-by-month) |
| 13 | `GET` | `/companies/{company_id}/reports/sales-by-employee` | Ventas por empleado mes a mes con los productos que más vende cada uno | `perm:business-reporting:sales_by_employee:read` | `READ` | [Ver](#13-get-companiescompany_idreportssales-by-employee) |
| 14 | `GET` | `/companies/{company_id}/reports/inventory-expiry` | Vencimientos por lote: vencidos, próximos a vencer y vigentes con su cantidad | `perm:business-reporting:stock_evolution:read` | `READ` | [Ver](#14-get-companiescompany_idreportsinventory-expiry) |
| 15 | `GET` | `/companies/{company_id}/reports/sales-performance` | Rendimiento de ventas y ticket promedio por vendedor, sucursal o cajero | `perm:business-reporting:sales_by_employee:read` | `READ` | [Ver](#15-get-companiescompany_idreportssales-performance) |
| 16 | `GET` | `/companies/{company_id}/reports/profitability` | Rentabilidad y margen bruto por producto, categoría o empresa | `perm:business-reporting:sales_by_employee:read` | `READ` | [Ver](#16-get-companiescompany_idreportsprofitability) |
| 17 | `GET` | `/companies/{company_id}/reports/inventory-health` | Salud de inventario: quiebres, días en cero y reposiciones por sucursal y producto | `perm:business-reporting:stock_evolution:read` | `READ` | [Ver](#17-get-companiescompany_idreportsinventory-health) |
| 18 | `GET` | `/companies/{company_id}/reports/inventory-shrinkage` | Ajustes negativos candidatos a merma, con su motivo | `perm:business-reporting:stock_evolution:read` | `READ` | [Ver](#18-get-companiescompany_idreportsinventory-shrinkage) |
| 19 | `GET` | `/companies/{company_id}/reports/pricing-inputs` | Insumos para analizar precios: precio vigente e historial, costo, stock y demanda | `perm:business-reporting:sales_by_employee:read` | `READ` | [Ver](#19-get-companiescompany_idreportspricing-inputs) |

## Operaciones

### 1. `GET /health/live`

`READ`, sin autenticación. `https://sio-business-reporting-dev.onrender.com/health/live` → `200` `{"status": "ok"}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/health/live'
```

### 2. `GET /health/ready`

`READ`, sin autenticación. `https://sio-business-reporting-dev.onrender.com/health/ready` → `200` `{"status": "ok"}` si la configuración es válida y el JWKS de Keycloak responde; `503` si no. Este servicio no tiene base de datos propia.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/health/ready'
```

### 3. `GET /companies/{company_id}/reports/top-selling-products`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/top-selling-products` |
| Permisos | `perm:business-reporting:top_selling_products:read` + `perm:sales:sales:read` |
| Alcance | Empresa; `branch_id` repetible como filtro |

Parámetros propios (además de los comunes):

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `rank_by` | `quantity` \| `amount` | No (`quantity`) | Ranking por cantidad en unidad base o por importe |
| `limit` | integer | No (20) | 1–100 filas |
| `category_name` | string (1–120) | No | Inicio de palabra: solo los productos de las categorías en cuyo nombre ese texto empieza una palabra y de sus subcategorías, sin distinguir tildes ni mayúsculas (`medic` encuentra «Medicamento» y «Dispositivo médico»; `tos` no encuentra «Alimentos»); `totals` pasa a ser el de esos productos |
| `include_presentations` | boolean | No | **Obsoleto**: se acepta pero se ignora; el desglose por presentación viene siempre |
| `include_branches` | boolean | No (**`true`**) | `branches[]` de cada producto: lo vendido en cada sucursal (`branch_code`, `branch_name`, cantidad, importe, ventas y `share_percentage` sobre el importe del producto), de mayor a menor importe; `false` lo quita |
| `include_employees` | boolean | No (**`true`**) | `employees[]` de cada producto: lo vendido por cada empleado (nombre y documento guardados en la venta, cantidad, importe, ventas), de más a menos ventas; `false` lo quita |
| `branch_id` | UUID, repetible | No | Máx. 100 |

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/top-selling-products?date_from=2026-10-01&date_to=2026-10-19&rank_by=amount&limit=10&category_name=Medicamento' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`TopProductsOut`; valores ilustrativos):

```json
{
  "report": "top-selling-products",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:30:00Z",
  "criteria": {},
  "branch_ids": ["7c9e6679-7425-40de-944b-e07fc1f90ae7"],
  "mixed_base_units": false,
  "items": [
    {
      "rank": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code": "PRD-0001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {"id": "d1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e", "code": "UN", "name": "Unidad"},
      "quantity_base": "1200",
      "currency_code": "COP",
      "amount": "960000.00",
      "sales_count": 85,
      "presentations": [
        {
          "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
          "code": "PRD-0001-U",
          "name": "Unidad",
          "quantity": "1200",
          "quantity_base": "1200",
          "amount": "960000.00",
          "sales_count": 85,
          "branches": [
            {
              "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "branch_code": "PPAL", "branch_name": "Sede principal",
              "quantity": "1200.0000", "quantity_base": "1200.0000", "amount": "960000.00", "sales_count": 85, "share_percentage": "100.0000",
              "employees": [
                {"application_user_id": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c", "name": "Ana Pérez", "document": "1010101010", "quantity": "700.0000", "quantity_base": "700.0000", "amount": "560000.00", "sales_count": 50},
                {"application_user_id": null, "name": "Luis Gómez", "document": "2020202020", "quantity": "500.0000", "quantity_base": "500.0000", "amount": "400000.00", "sales_count": 35}
              ]
            }
          ]
        }
      ],
      "brand_name": "Genfar",
      "barcode": "7702605100018",
      "categories": [
        {"id": "0a1a164d-b834-4ea1-8413-d5b6fc5b5ef3", "code": "MEDICAMENTO-VENTA-LIBRE", "name": "Medicamento de venta libre", "is_primary": true},
        {"id": "6b3d2a1c-9e8f-4a7b-8c6d-5e4f3a2b1c0d", "code": "NEC-DOLOR-Y-FIEBRE", "name": "Dolor y fiebre", "is_primary": false}
      ],
      "share_percentage": "22.0690",
      "average_unit_price": "800.00",
      "first_sale_date": "2026-10-01",
      "last_sale_date": "2026-10-19",
      "customers_count": 64,
      "returned_quantity_base": "12.0000",
      "branches": [
        {"branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "branch_code": "PPAL", "branch_name": "Sede principal", "quantity_base": "1200.0000", "amount": "960000.00", "sales_count": 85, "share_percentage": "100.0000"}
      ],
      "employees": [
        {"application_user_id": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c", "name": "Ana Pérez", "document": "1010101010", "quantity_base": "700.0000", "amount": "560000.00", "sales_count": 50},
        {"application_user_id": null, "name": "Luis Gómez", "document": "2020202020", "quantity_base": "500.0000", "amount": "400000.00", "sales_count": 35}
      ]
    }
  ],
  "totals": [
    {"currency_code": "COP", "amount": "4350000.00", "sales_count": 310}
  ]
}
```

Reglas de negocio: solo ventas `CONFIRMED` por `operation_date`; las anuladas se excluyen. Nunca se suman cantidades de productos distintos; `mixed_base_units: true` avisa de que el ranking compara productos con unidades base distintas. Los importes se agrupan por moneda. `presentations` viene siempre. Para analizar, cada producto trae además `brand_name`, `barcode` (código de barras principal) y `categories[]` (todas sus categorías del catálogo, la principal primero: incluye las de «Grupo terapéutico» y «Necesidad»), `share_percentage` (importe del producto ÷ `totals.amount` de su moneda × 100), `average_unit_price` (importe ÷ cantidad en unidad base), `first_sale_date` y `last_sale_date` (primera y última venta en el período), `customers_count` (clientes distintos) y `returned_quantity_base` (unidades base devueltas en el período, ya descontadas de `quantity_base`). Cada presentación de `presentations[]` trae también sus propios `branches[]` (con `share_percentage` sobre el importe de la presentación) y, dentro de cada sucursal, sus `employees[]`: quién vendió esa presentación en esa sede. Todo con `quantity` en la unidad de la presentación (cuántas cajas, unidades…). Cada presentación trae también su `sales_count` (ventas que la incluyeron). Con `include_employees=false` no vienen empleados y con `include_branches=false` no viene el desglose por sede de las presentaciones (los empleados del producto siguen en `items[].employees[]`). El CSV agrega esas columnas después de `ID producto`, con las sucursales y los empleados resumidos en una celda cada uno (`Nombre: importe (ventas)`) y dos celdas más por presentación: sedes (`Presentación [Sede: cantidad (ventas); …]`) y empleados por sede (`Presentación [Sede / Empleado: cantidad (ventas); …]`). Con `category_name` solo entran los productos vendidos cuya ficha global está en una categoría que contiene ese texto o en una de sus subcategorías (`criteria.category_name` repite el nombre pedido); un nombre sin coincidencias devuelve `items` y `totals` vacíos. Las categorías de cada producto se guardan 10 minutos en Sales: un producto recién asociado puede tardar ese tiempo en aparecer. Dependencias: Operational Context, Sales, Commercial Relationship y Product Catalog (nombres, códigos y unidades).

### 4. `GET /companies/{company_id}/branches/{branch_id}/reports/top-selling-products`

Igual que la operación 3 pero **solo** para la sucursal de la ruta (`branch_id` obligatorio en la ruta; debe ser de la empresa, si no `404`). Mismos parámetros propios salvo `branch_id` por consulta, que no se admite. Misma respuesta `TopProductsOut` con `branch_ids` de un solo elemento.

URL: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/top-selling-products`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/top-selling-products?date_from=2026-10-01&date_to=2026-10-19' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`TopProductsOut`; valores ilustrativos):

```json
{
  "report": "top-selling-products",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:04:05Z",
  "criteria": {
    "status": "CONFIRMED"
  },
  "branch_ids": [
    "7c9e6679-7425-40de-944b-e07fc1f90ae7"
  ],
  "mixed_base_units": false,
  "items": [
    {
      "rank": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code": "PRD-0001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {
        "id": "d1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
        "code": "UN",
        "name": "Unidad"
      },
      "quantity_base": "2.0000",
      "currency_code": "COP",
      "amount": "1600.00",
      "sales_count": 5,
      "presentations": [
        {
          "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
          "code": "CJ100",
          "name": "Caja x 100",
          "quantity": "2",
          "quantity_base": "2.0000",
          "amount": "1600.00"
        }
      ]
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "amount": "1600.00",
      "sales_count": 5
    }
  ]
}
```

### 5. `GET /companies/{company_id}/reports/sales-by-branch`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-branch` |
| Permisos | `perm:business-reporting:sales_by_branch:read` + `perm:sales:sales:read` |
| Parámetros propios | `branch_id` (UUID, repetible, máx. 100), `include_products`, `products_rank_by`, `products_limit` |

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `include_products` | boolean | No (`false`) | Añade a cada sucursal sus productos más vendidos del período |
| `products_rank_by` | `quantity` \| `amount` | No (`amount`) | Orden de los productos: cantidad en unidad base o importe |
| `products_limit` | integer 1–100 | No (`20`) | Máximo de productos por sucursal |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`SalesByBranchOut`; valores ilustrativos):

```json
{
  "report": "sales-by-branch",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:30:00Z",
  "criteria": {},
  "branch_ids": ["7c9e6679-7425-40de-944b-e07fc1f90ae7", "9b2f5c1d-3e4a-4f6b-8c7d-2a1b3c4d5e6f"],
  "items": [
    {
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "SUC-001",
      "branch_name": "Sucursal Centro",
      "currency_code": "COP",
      "sales_count": 210,
      "total_amount": "3100000.00",
      "share_percentage": "71.26"
    },
    {
      "branch_id": "9b2f5c1d-3e4a-4f6b-8c7d-2a1b3c4d5e6f",
      "branch_code": "SUC-002",
      "branch_name": "Sucursal Norte",
      "currency_code": "COP",
      "sales_count": 100,
      "total_amount": "1250000.00",
      "share_percentage": "28.74"
    }
  ],
  "totals": [
    {"currency_code": "COP", "sales_count": 310, "total_amount": "4350000.00"}
  ]
}
```

Reglas: compara sucursales; las del alcance sin ventas aparecen con cero. `share_percentage` = total de la sucursal ÷ suma de los totales de **las sucursales de la respuesta** en la misma moneda × 100 (con un solo `branch_id` con ventas da `100`). Solo ventas `CONFIRMED` por `operation_date`.

Con `include_products=true`, cada fila trae además `products` y `other_products_amount`. Sin la opción, esos campos no aparecen:

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19&include_products=true&products_limit=10' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Fragmento de una fila (valores ilustrativos):

```json
{
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "SUC-001",
  "branch_name": "Sucursal Centro",
  "currency_code": "COP",
  "sales_count": 210,
  "total_amount": "3100000.00",
  "share_percentage": "71.26",
  "products": [
    {
      "rank": 1,
      "company_product_id": "3f2a1b4c-5d6e-4f70-8a9b-0c1d2e3f4a5b",
      "product_code": "A-001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {"id": "6a7b8c9d-0e1f-4a2b-9c3d-4e5f6a7b8c9d", "code": "TAB", "name": "Tableta"},
      "quantity_base": "1250.0000",
      "currency_code": "COP",
      "amount": "625000.00",
      "sales_count": 84,
      "presentations": [
        {"company_product_presentation_id": "1b2c3d4e-5f60-4718-8293-a4b5c6d7e8f9", "code": "CJ10", "name": "Caja x 10", "quantity": "100.0000", "quantity_base": "1000.0000", "amount": "500000.00"},
        {"company_product_presentation_id": "2c3d4e5f-6071-4829-93a4-b5c6d7e8f9a0", "code": "UND", "name": "Unidad", "quantity": "250.0000", "quantity_base": "250.0000", "amount": "125000.00"}
      ]
    }
  ],
  "other_products_amount": "2475000.00"
}
```

Cada producto trae la cantidad vendida en unidad base, el importe, en cuántas ventas apareció y el desglose por presentación (cantidad en la presentación y en unidad base, e importe). `other_products_amount` es el importe de los productos que quedaron fuera de `products_limit`; es `0.00` si están todos. Una sucursal sin ventas trae `products: []`. En `format=csv` sale una fila por sucursal y producto, una fila «Otros productos» por sucursal y las filas `TOTAL` por moneda. Para ver venta por venta con sus líneas, use `GET /companies/{company_id}/sales?include_lines=true` de Sales.

### 6. `GET /companies/{company_id}/branches/{branch_id}/reports/sales-by-branch`

Número de ventas y total vendido **solo** de la sucursal de la ruta, por moneda, también con cero ventas. Sin `share_percentage`. `branch_id` por consulta produce `422`.

URL: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/sales-by-branch`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`BranchSalesReportOut`): campos comunes + `branch_id`, `branch_code`, `branch_name` e `items[]` con `currency_code`, `sales_count`, `total_amount`.

```json
{
  "report": "sales-by-branch",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:30:00Z",
  "criteria": {},
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "SUC-001",
  "branch_name": "Sucursal Centro",
  "items": [
    {"currency_code": "COP", "sales_count": 210, "total_amount": "3100000.00"}
  ]
}
```

### 7. `GET /companies/{company_id}/reports/purchases`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/purchases` |
| Permisos | `perm:business-reporting:purchases:read` + `perm:purchase:purchases:read` |
| Alcance | Empresa; sin `branch_id` incluye también sucursales inactivas |

Parámetros propios:

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `category` | repetible, máx. 3 | No (todas) | `RECEIVED` (recibida), `PENDING_RECEIPT` (pendiente de recepción), `CANCELLED` (anulada) |
| `page` | integer | No (1) | ≥ 1 |
| `page_size` | integer | No (**50**) | 1–100 |
| `branch_id` | UUID, repetible | No | Máx. 100 |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/purchases?date_from=2026-10-01&date_to=2026-10-19&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`PurchasesOut`; paginada; valores ilustrativos):

```json
{
  "report": "purchases",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:30:00Z",
  "criteria": {},
  "branch_ids": ["7c9e6679-7425-40de-944b-e07fc1f90ae7"],
  "items": [
    {
      "purchase_id": "4a5b6c7d-8e9f-4a0b-9c1d-2e3f4a5b6c7d",
      "operation_date": "2026-10-05",
      "received_at": "2026-10-06T14:00:00Z",
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_name": "Sucursal Centro",
      "supplier_name": "Distribuidora Ejemplo S.A.S.",
      "supplier_identification": "900123456-8",
      "number": "C-000045",
      "supplier_document_number": "FV-8891",
      "status": "CONFIRMED",
      "category": "RECEIVED",
      "receipt_status": "RECEIVED",
      "currency_code": "COP",
      "total": "2500000.00"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "received_count": 12,
      "received_total": "18500000.00",
      "pending_receipt_count": 2,
      "pending_receipt_total": "3100000.00",
      "cancelled_count": 1,
      "cancelled_total": "400000.00",
      "effective_total": "21600000.00"
    }
  ],
  "page": 1,
  "page_size": 50,
  "total_records": 15,
  "total_pages": 1
}
```

Reglas: compras **no borrador** por `operation_date`. `totals` es del período completo por moneda (no de la página): `effective_total` = recibidas + pendientes; las anuladas se informan y nunca suman. `received_at` es informativa. Los valores de `status` y `receipt_status` son los de Purchase (ver su ficha); los mostrados son ilustrativos. El CSV descarga todas las páginas (máx. 50 000 filas).

### 8. `GET /companies/{company_id}/branches/{branch_id}/reports/purchases`

Igual que la operación 7 para una sola sucursal (en la ruta). Mismos parámetros propios salvo `branch_id` por consulta. Misma respuesta `PurchasesOut`.

URL: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/purchases`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/purchases?date_from=2026-10-01&date_to=2026-10-19&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PurchasesOut`; valores ilustrativos):

```json
{
  "report": "purchases",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:04:05Z",
  "criteria": {
    "status": "CONFIRMED"
  },
  "branch_ids": [
    "7c9e6679-7425-40de-944b-e07fc1f90ae7"
  ],
  "items": [
    {
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "operation_date": "2026-10-19",
      "received_at": "2026-10-19T15:04:05Z",
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_name": "Sucursal Centro",
      "supplier_name": "Distribuidora Farma S.A.S.",
      "supplier_identification": "NIT 900123456-8",
      "number": null,
      "supplier_document_number": null,
      "status": "CONFIRMED",
      "category": "RECEIVED",
      "receipt_status": "RECEIVED",
      "currency_code": "COP",
      "total": "1600.00"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "received_count": 1,
      "received_total": "1600.00",
      "pending_receipt_count": 0,
      "pending_receipt_total": "0.00",
      "cancelled_count": 0,
      "cancelled_total": "0.00",
      "effective_total": "1600.00"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 9. `GET /companies/{company_id}/reports/stock-evolution`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/stock-evolution` |
| Permisos | `perm:business-reporting:stock_evolution:read` + `perm:inventory:stock_evolution:read` |
| Alcance | Empresa; consolida las sucursales del alcance (todas, incluidas inactivas, o las de `branch_id`). Máximo 100 sucursales consolidables (`422` si la empresa tiene más y no se filtra) |

Parámetros propios:

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `company_product_id` | UUID, repetible, máx. 100 | No | Limita a esos productos ([company_product_id](../parametros/company-product-id.md)) |
| `page` | integer | No (1) | ≥ 1 |
| `page_size` | integer | No (50) | 1–100 |
| `branch_id` | UUID, repetible, máx. 100 | No | — |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/stock-evolution?date_from=2026-10-01&date_to=2026-10-19&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`CompanyStockEvolutionOut`; valores ilustrativos):

```json
{
  "report": "stock-evolution",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:30:00Z",
  "criteria": {},
  "branch_ids": ["7c9e6679-7425-40de-944b-e07fc1f90ae7", "9b2f5c1d-3e4a-4f6b-8c7d-2a1b3c4d5e6f"],
  "timezone": "America/Bogota",
  "items": [
    {
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code": "PRD-0001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {"id": "d1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e", "code": "UN", "name": "Unidad"},
      "opening_quantity": "500",
      "entries": "1500",
      "outputs": "1200",
      "entry_reversals": "0",
      "output_reversals": "10",
      "positive_adjustments": "5",
      "negative_adjustments": "15",
      "closing_quantity": "800",
      "movement_count": 97,
      "branch_count": 2
    }
  ],
  "page": 1,
  "page_size": 50,
  "total_records": 1,
  "total_pages": 1
}
```

Reglas: por producto, en su unidad base, existencias y movimientos **sumados** sobre las sucursales del alcance; `branch_count` = sucursales que aportan. Los días se cuentan en la zona horaria de la empresa (`timezone`). Se verifica la identidad `closing = opening + entries − outputs − entry_reversals + output_reversals + positive_adjustments − negative_adjustments`; si no cuadra, `503` (incidente de integridad). **Sin costos.** La consolidación la calcula Inventory.

### 10. `GET /companies/{company_id}/branches/{branch_id}/reports/stock-evolution`

Igual que la operación 9 para la sucursal de la ruta, sin `branch_count`, con `branch_id`, `branch_code`, `branch_name` y `timezone` de la sucursal. Parámetros propios: `company_product_id` (repetible), `page`, `page_size`.

URL: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/stock-evolution`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/stock-evolution?date_from=2026-10-01&date_to=2026-10-19&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`StockEvolutionReportOut`): `items[]` con `company_product_id`, `product_code`, `product_name`, `base_unit`, `opening_quantity`, `entries`, `outputs`, `entry_reversals`, `output_reversals`, `positive_adjustments`, `negative_adjustments`, `closing_quantity`, `movement_count`, más `page`, `page_size`, `total_records`, `total_pages`.

Ejemplo de respuesta `200` (`StockEvolutionReportOut`; valores ilustrativos):

```json
{
  "report": "stock-evolution",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-19T15:04:05Z",
  "criteria": {
    "status": "CONFIRMED"
  },
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "SUC-01",
  "branch_name": "Sucursal Centro",
  "timezone": "America/Bogota",
  "items": [
    {
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code": "PRD-0001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {
        "id": "d1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
        "code": "UN",
        "name": "Unidad"
      },
      "opening_quantity": "0.0000",
      "entries": "120.0000",
      "outputs": "80.0000",
      "entry_reversals": "0.0000",
      "output_reversals": "0.0000",
      "positive_adjustments": "0.0000",
      "negative_adjustments": "0.0000",
      "closing_quantity": "40.0000",
      "movement_count": 3
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 11. `GET /companies/{company_id}/reports/sales-by-month`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-month` |
| Permisos | `perm:business-reporting:top_selling_products:read` + `perm:sales:sales:read` |
| Alcance | Empresa; con `branch_id`, esas sucursales |

Parte el período en meses calendario (el primero y el último se recortan a `date_from` y `date_to`) y, por cada mes, devuelve cuántas ventas hubo, cuánto dinero y los productos más vendidos, con sus presentaciones y los vendedores que los vendieron. Además trae en `products` los más vendidos del **período completo**. Por cada mes (y una vez para el período) pide a Sales la agregación por producto (SAL-R1, con `include_sellers`) y la de sucursales (SAL-R2), en paralelo; las unidades base se completan con un solo lote a Commercial Relationship y a Product Catalog. Por hacer una llamada por mes, en JSON tiene un presupuesto propio de 30 s (`BRS_MONTHLY_BUDGET_SECONDS`) en lugar de 10 s.

Parámetros propios:

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `branch_id` | UUID, repetible | No | Máx. 100 |
| `rank_by` | `count` \| `amount` \| `quantity` | No (**`count`**) | Orden de los productos: `count` = en cuántos documentos aparece (veces que se vendió o compró; en empate, por importe), `amount` = importe, `quantity` = cantidad en unidad base |
| `limit` | integer | No (**50**) | 1–100 productos por mes |
| `include_presentations` | boolean | No (**`true`**) | Desglose por presentación de cada producto; `false` lo quita |
| `include_employees` | boolean | No (**`true`**) | Vendedores de cada producto en `employees[]`; `false` lo quita |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-month?date_from=2026-01-01&date_to=2026-02-28&limit=50' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`SalesByMonthOut`; valores ilustrativos, un producto por mes para abreviar):

```json
{
  "report": "sales-by-month",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-01-01",
  "date_to": "2026-02-28",
  "generated_at": "2026-03-01T15:30:00Z",
  "criteria": {"sales_status": "CONFIRMED", "date_basis": "operation_date", "rank_by": "count", "limit": 50},
  "branch_ids": [],
  "months": [
    {
      "month": "2026-01",
      "date_from": "2026-01-01",
      "date_to": "2026-01-31",
      "totals": [
        {"currency_code": "COP", "sales_count": 2480, "amount": "62939063.34", "total_amount": "64741125.85"}
      ],
      "products": [
        {
          "rank": 1,
          "company_product_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
          "product_code": "A-001",
          "product_name": "Acetaminofén 500 mg",
          "base_unit": {"id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d", "code": "TAB", "name": "Tableta"},
          "quantity_base": "18300.0000",
          "currency_code": "COP",
          "amount": "955777.50",
          "sales_count": 410,
          "presentations": [
            {"company_product_presentation_id": "b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e", "code": "CJ10", "name": "Caja x 10", "quantity": "1830.0000", "quantity_base": "18300.0000", "amount": "955777.50"}
          ],
          "employees": [
            {"application_user_id": "c2d3e4f5-a6b7-4c8d-9e0f-1a2b3c4d5e6f", "name": "ANA PÉREZ", "document": "1061000001", "quantity_base": "9000.0000", "amount": "470000.00", "sales_count": 200},
            {"application_user_id": null, "name": "PUNTO VENTA 2", "document": null, "quantity_base": "9300.0000", "amount": "485777.50", "sales_count": 210}
          ]
        }
      ]
    },
    {
      "month": "2026-02",
      "date_from": "2026-02-01",
      "date_to": "2026-02-28",
      "totals": [],
      "products": []
    }
  ],
  "totals": [
    {"currency_code": "COP", "sales_count": 2480, "amount": "62939063.34", "total_amount": "64741125.85"}
  ],
  "products": []
}
```

| Campo | Significado |
|---|---|
| `months[]` | Un bloque por mes calendario del período, en orden; un mes sin ventas trae `totals` y `products` vacíos |
| `months[].totals[]` | Por moneda: `sales_count` (ventas confirmadas), `amount` (importe neto de las líneas, sin impuestos, como en el reporte 3) y `total_amount` (total de las facturas, con impuestos, como en el reporte 5) |
| `months[].products[]` | Los `limit` productos principales del mes, con los mismos campos que el reporte 3 (`sales_count` = ventas en que aparece el producto), `presentations[]` y `employees[]` |
| `…products[].employees[]` | Vendedores del producto: `application_user_id` (`null` si la venta no tiene usuario en SIO), `name` y `document` guardados en la venta, `quantity_base`, `amount` y `sales_count`; de más a menos ventas. En ventas hechas en SIO sin vendedor, quien la registró |
| `totals[]` | Suma de los meses por moneda |
| `products[]` | Los `limit` productos principales del **período completo** (en el ejemplo, vacío para abreviar), con los mismos campos; no es la suma de los tops mensuales |

Reglas: solo ventas `CONFIRMED` por `operation_date`; las devoluciones restan en el mes en que ocurren. CSV: una fila por mes y producto (`Mes`, `Puesto`, `Código`, `Producto`, `Unidad base`, `Cantidad (unidad base)`, `Importe neto`, `Total con impuestos`, `Moneda`, `Ventas`, `Vendedores` —«Nombre (ventas)» separados por `; `—, `ID producto`), las filas del top del período con `Mes` = `PERÍODO`, una fila `TOTAL MES` por mes y moneda y una `TOTAL` por moneda.

### 12. `GET /companies/{company_id}/reports/purchases-by-month`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/purchases-by-month` |
| Permisos | `perm:business-reporting:purchases:read` + `perm:purchase:purchases:read` |
| Alcance | Empresa; con `branch_id`, esas sucursales |

Mismo formato y parámetros que la operación 11, con compras: por cada mes pide a Purchase las compras por producto (`purchase-aggregates/by-product`, operación 28 de [Purchase](purchase.md#28-get-companiescompany_idpurchase-aggregatesby-product)). Los totales traen `purchases_count` en lugar de `sales_count`, y cada producto `purchases_count` (compras en que aparece). `employees[]` son quienes registraron las compras del producto (`registered_by` o, si falta, quien la creó), con `purchases_count`.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/purchases-by-month?date_from=2026-01-01&date_to=2026-06-30&rank_by=quantity' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Fragmento de un mes de la respuesta `200` (`PurchasesByMonthOut`; valores ilustrativos):

```json
{
  "month": "2026-01",
  "date_from": "2026-01-01",
  "date_to": "2026-01-31",
  "totals": [
    {"currency_code": "COP", "purchases_count": 50, "amount": "71714724.20", "total_amount": "74220809.04"}
  ],
  "products": [
    {
      "rank": 1,
      "company_product_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
      "product_code": "A-001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {"id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d", "code": "TAB", "name": "Tableta"},
      "quantity_base": "7000.0000",
      "currency_code": "COP",
      "amount": "1550000.00",
      "purchases_count": 3,
      "presentations": [
        {"company_product_presentation_id": "b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e", "code": "CJ10", "name": "Caja x 10", "quantity": "700.0000", "quantity_base": "7000.0000", "amount": "1550000.00"}
      ],
      "employees": [
        {"application_user_id": null, "name": "PUNTO VENTA LA SEPTIMA", "document": null, "quantity_base": "7000.0000", "amount": "1550000.00", "purchases_count": 3}
      ]
    }
  ]
}
```

Reglas: solo compras `CONFIRMED` (recibidas y pendientes de recepción, como `effective_total` del reporte 7) por `operation_date`; las anuladas y los borradores nunca cuentan. `amount` es el neto de las líneas (subtotal menos descuento, sin impuestos) y `total_amount` el total de las compras con impuestos. El CSV tiene las mismas columnas que el de la operación 11, con `Compras` en lugar de `Ventas` y `Registraron` en lugar de `Vendedores`.

### 13. `GET /companies/{company_id}/reports/sales-by-employee`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-employee` |
| Permisos | `perm:business-reporting:sales_by_employee:read` + `perm:sales:sales:read` (solo `admin` y `superadmin`) |
| Alcance | Empresa; con `branch_id`, esas sucursales |

Ranking de empleados por **número de ventas** (en empate, por importe neto), un bloque por mes calendario (el primero y el último se recortan a `date_from` y `date_to`) y, al final, el ranking del período completo (no la suma de los meses). Por cada mes y para el período pide a Sales las ventas por vendedor (`sales-aggregates/by-seller`, operación 26 de [Sales](sales.md#26-get-companiescompany_idsales-aggregatesby-seller)), en paralelo. El empleado es el vendedor de la venta o, si no tiene, quien la registró; sin ninguno de los dos se agrupa por el nombre guardado en la venta. Las devoluciones restan al vendedor de la venta original en el mes en que ocurren.

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Período por `operation_date` (máximo 1 096 días; `date_to` no posterior a hoy) |
| `branch_id` | UUID (repetible, máx. 100) | No | Solo esas sucursales |
| `limit` | integer | No (**50**) | 1–100 empleados por mes y del período |
| `products_limit` | integer | No (**10**) | 0–100 productos de cada empleado (`0` no los trae) |
| `include_presentations` | boolean | No (**`true`**) | `false` quita el desglose por presentación de esos productos |
| `include_branch_products` | boolean | No (**`true`**) | Cada sucursal del empleado trae los `products_limit` productos que él más vendió allí (sin presentaciones); `false` los quita |
| `format`, `bom` | — | No | Como en todos los reportes |

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-employee?date_from=2026-01-01&date_to=2026-12-12' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`SalesByEmployeeOut`): encabezado común con `criteria` `{"sales_status": "CONFIRMED", "date_basis": "operation_date", "rank_by": "count", "limit": 50, "products_limit": 10}`, `branch_ids`, `months[]`, `totals[]` y `employees[]` (del período completo). Fragmento de un mes (valores ilustrativos):

```json
{
  "month": "2026-10",
  "date_from": "2026-10-01",
  "date_to": "2026-10-31",
  "totals": [
    {
      "currency_code": "COP",
      "sales_count": 20749,
      "amount": "496496979.49",
      "total_amount": "512911425.03",
      "employees_count": 30
    }
  ],
  "employees": [
    {
      "rank": 1,
      "application_user_id": "9b2c4e6a-1d3f-4a5b-8c7d-0e1f2a3b4c5d",
      "name": "ANA GÓMEZ",
      "document": "1000000001",
      "currency_code": "COP",
      "sales_count": 1336,
      "amount": "20179505.08",
      "total_amount": "21008719.00",
      "average_ticket": "15725.09",
      "share_percentage": "6.4389",
      "products_count": 711,
      "branches": [
        {
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "branch_code": "PV03",
          "branch_name": "Sede centro",
          "sales_count": 1336,
          "total_amount": "21008719.00",
          "products": [
            {
              "rank": 1,
              "company_product_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
              "product_code": "A-001",
              "product_name": "Agua sin gas 620 ml",
              "base_unit": {
                "id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d",
                "code": "UND",
                "name": "Unidad"
              },
              "quantity_base": "120.0000",
              "currency_code": "COP",
              "amount": "168067.20",
              "sales_count": 85,
              "presentations": null
            }
          ]
        }
      ],
      "products": [
        {
          "rank": 1,
          "company_product_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
          "product_code": "A-001",
          "product_name": "Agua sin gas 620 ml",
          "base_unit": {
            "id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d",
            "code": "UND",
            "name": "Unidad"
          },
          "quantity_base": "120.0000",
          "currency_code": "COP",
          "amount": "168067.20",
          "sales_count": 85,
          "presentations": [
            {
              "company_product_presentation_id": "b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
              "code": "UNIT",
              "name": "Unidad",
              "quantity": "120.0000",
              "quantity_base": "120.0000",
              "amount": "168067.20"
            }
          ]
        }
      ]
    }
  ]
}
```

| Campo | Significado |
|---|---|
| `totals[].employees_count` | Empleados distintos con ventas en el mes (o en el período) |
| `employees[].sales_count` | Ventas confirmadas del empleado |
| `employees[].amount` / `total_amount` | Importe neto (sin impuestos) y total con impuestos, netos de devoluciones |
| `employees[].average_ticket` | `total_amount ÷ sales_count` |
| `employees[].share_percentage` | Ventas del empleado ÷ ventas de la moneda en el mes × 100 (4 decimales) |
| `employees[].products_count` | Productos distintos que vendió |
| `employees[].branches[]` | Ventas por sucursal, de más a menos; `branch_code` y `branch_name` vienen `null` si la sucursal no está en el alcance (inactiva y no pedida) |
| `employees[].branches[].products[]` | Los productos que el empleado más vendió en esa sucursal, de más a menos ventas; `presentations` viene `null` (están en el top general) |
| `employees[].products[]` | Sus productos más vendidos, de más a menos ventas, con unidad base, cantidad, importe, `sales_count` y `presentations` |

CSV: columnas `Mes`, `Puesto`, `Empleado`, `Documento`, `Sucursal`, `Puesto producto`, `Código`, `Producto`, `Ventas`, `Importe neto`, `Total con impuestos`, `Ticket promedio`, `Participación (%)`, `Moneda`, `Sucursales / Cantidad` e `ID`. Una fila por mes y empleado (con sus sucursales en `Sucursales / Cantidad`) seguida de una por cada uno de sus productos generales (`Sucursal` = `TODAS`) y de cada sucursal (`Sucursal` = su código), con la cantidad y la unidad base en `Sucursales / Cantidad`; `Mes` = `PERÍODO` para el ranking del período, una fila `TOTAL MES` por mes y moneda y una `TOTAL` por moneda.

Tiempos: los reportes mes a mes tienen 30 s de presupuesto en JSON (`BRS_MONTHLY_BUDGET_SECONDS`) y cada llamada a Sales puede usar todo ese tiempo; un año completo tarda unos 14 s (9 MB) con datos reales de una droguería (227 000 ventas), y unos 8 s (2,8 MB) con `include_branch_products=false`.

### 14. `GET /companies/{company_id}/reports/inventory-expiry`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/inventory-expiry` |
| Permisos | `perm:business-reporting:stock_evolution:read` + `perm:inventory:balances:read` |
| Alcance | Empresa. Sin `branch_id`: todas las sucursales, también las inactivas (pueden conservar lotes). Con `branch_id`: esas |

Contrato analítico P0 («Inventario por lote y vencimiento»). Este reporte **no** usa los parámetros comunes `date_from`, `date_to`, `format` ni `bom`: no tiene período, responde solo JSON y rechaza con `422` cualquier parámetro desconocido.

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `reference_date` | date | No (hoy en la zona horaria de la empresa) | Fecha contra la que se cuentan los días al vencimiento |
| `expires_within_days` | integer | No (90) | 0–3650. Ventana de «próximo a vencer» |
| `status` | repetible, máx. 4 | No (todos) | `EXPIRED`, `EXPIRING`, `VALID`, `NO_EXPIRY_DATE` |
| `branch_id` | UUID, repetible, máx. 100 | No | Sucursales de la empresa (`404` si alguna no lo es) |
| `company_product_id` | UUID, repetible, máx. 100 | No | Limita a esos productos ([company_product_id](../parametros/company-product-id.md)) |
| `expiry_from`, `expiry_to` | date | No | Rango de vencimiento, ambos incluidos; deja fuera los lotes sin vencimiento. `expiry_from` posterior a `expiry_to` es `422 INVALID_DATE_RANGE` |
| `page` | integer | No (1) | ≥ 1 |
| `page_size` | integer | No (50) | 1–100 |
| `cursor` | string | No | El `next_cursor` de la respuesta anterior: trae la página siguiente. No se combina con `page` ni `page_size` distintos de los valores por defecto (`422`) |

Nombres del contrato P0: también se aceptan y filtran igual. Si llegan los dos nombres de un filtro con valores distintos, la respuesta es `422`.

| Nombre P0 | Equivale a |
|---|---|
| `as_of` | `reference_date` |
| `date_from`, `date_to` | `expiry_from`, `expiry_to` |
| `product_id` | `company_product_id` |
| `warehouse_id` | `branch_id` (SIO no tiene bodegas: el inventario se lleva por sucursal) |

Ejemplo de solicitud (sin cuerpo): los lotes vencidos y los que vencen en los próximos 30 días.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/inventory-expiry?status=EXPIRED&status=EXPIRING&expires_within_days=30&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`InventoryExpiryOut`; valores ilustrativos):

```json
{
  "schema_version": "1.0",
  "report": "inventory-expiry",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "generated_at": "2026-12-21T15:30:00Z",
  "as_of": "2026-12-10T04:59:59Z",
  "reference_date": "2026-12-21",
  "expires_within_days": 30,
  "timezone": "America/Bogota",
  "criteria": {
    "quantity_basis": "erp_lot_snapshot",
    "order": "expiration_date_asc_nulls_last",
    "status": ["EXPIRED", "EXPIRING"],
    "branch_id": [],
    "company_product_id": [],
    "expiry_from": null,
    "expiry_to": null
  },
  "source_status": {"status": "complete", "missing_sources": []},
  "snapshots": [
    {
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "PV01",
      "branch_name": "Sede Centro",
      "as_of": "2026-12-10T04:59:59Z",
      "source": "ERPFIVE",
      "lots_count": 1995,
      "loaded_at": "2026-12-20T16:12:03Z",
      "movements_after_as_of": 0
    }
  ],
  "totals": [
    {"status": "EXPIRED", "lots_count": 5, "products_count": 4, "available_quantity": "63.0000"},
    {"status": "EXPIRING", "lots_count": 12, "products_count": 9, "available_quantity": "410.0000"},
    {"status": "VALID", "lots_count": 0, "products_count": 0, "available_quantity": "0.0000"},
    {"status": "NO_EXPIRY_DATE", "lots_count": 0, "products_count": 0, "available_quantity": "0.0000"}
  ],
  "items": [
    {
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "PV01",
      "branch_name": "Sede Centro",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code": "PRD-0001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {"id": "d1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e", "code": "UN", "name": "Unidad"},
      "lot_id": "0b1c2d3e-4f5a-4b6c-8d7e-9f0a1b2c3d4e",
      "lot_code": "6014635",
      "barcode": null,
      "expiration_date": "2026-11-30",
      "days_to_expiry": -21,
      "status": "EXPIRED",
      "available_quantity": "30.0000",
      "as_of": "2026-12-10T04:59:59Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "next_cursor": null,
  "total_records": 17,
  "total_pages": 1
}
```

Reglas:

- **Una fila por lote y sucursal**, nunca agregada por producto. Orden: vencimiento ascendente; los lotes sin vencimiento van al final.
- `status` según `reference_date` (en adelante, «hoy»):

  | `status` | Significado |
  |---|---|
  | `EXPIRED` | Venció antes de hoy |
  | `EXPIRING` | Vence entre hoy y hoy + `expires_within_days`, ambos incluidos |
  | `VALID` | Vence después de esa ventana |
  | `NO_EXPIRY_DATE` | El ERP no informó una fecha válida. `expiration_date` y `days_to_expiry` van en `null`, nunca en cero |

- `days_to_expiry` es negativo si el lote ya venció.
- `totals` trae siempre los cuatro estados (en cero si no hay filas) y se calcula sobre **todo el filtro**, no solo sobre la página. Su `available_quantity` suma productos distintos, así que solo orienta.
- La cantidad sale de la **foto del ERP** de cada sucursal a su fecha de corte (`snapshots[].as_of`), en unidad base. Las compras, ventas y ajustes de SIO todavía no la mueven, y nunca se infiere del stock agregado del producto.
- `source_status` resume si los datos están completos:

  | `status` | Cuándo |
  |---|---|
  | `complete` | Toda sucursal activa (o nombrada) tiene foto y no tiene movimientos posteriores al corte |
  | `partial` | Alguna sucursal aparece en `missing_sources` con `reason`: `NO_SNAPSHOT` (no tiene foto) o `MOVEMENTS_AFTER_AS_OF` (SIO registró movimientos después del corte, que se cuentan en `movements_after_as_of`) |
  | `unavailable` | Ninguna sucursal del alcance tiene foto; `as_of` va en `null` |

- `as_of` es el corte más antiguo entre las fotos del alcance.
- Sin reservas, porque SIO no reserva existencias. Sin costos.
- Un lote de una sucursal fuera del alcance, o de un producto que Commercial Relationship no reconoce, se trata como incidente de integridad y responde `503`.

### 15. `GET /companies/{company_id}/reports/sales-performance`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-performance` |
| Permisos | `perm:business-reporting:sales_by_employee:read` + `perm:sales:sales:read` (solo `admin` y `superadmin`) |
| Alcance | Empresa. Sin `branch_id`: todas las sucursales, también las inactivas. Con `branch_id`: esas |

Contrato analítico P1 («Rendimiento de ventas y ticket promedio»). Por grupo y por moneda: ventas válidas (confirmadas), ventas brutas, descuentos, devoluciones (por la fecha de la devolución), ventas netas sin impuestos, impuestos, total con impuestos, unidades base, productos distintos y ticket promedio. Las métricas las calcula Sales (`sales-aggregates/performance`); Business Reporting solo completa el código y el nombre de la sucursal y pagina en memoria, ordenado por ventas válidas. Solo JSON: no admite `format` ni `bom` y rechaza con `422` cualquier parámetro desconocido.

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Período por `operation_date` (máximo 1 096 días; `date_to` no posterior a hoy) |
| `group_by` | enum | No (**`seller`**) | `seller` (vendedor), `branch` (sucursal), `seller_branch` (vendedor y sucursal), `cashier` (cajero), `cashier_branch` (cajero y sucursal). `pos` y `seller_pos` responden **`422`** con `missing_sources` (SIO no registra la terminal POS) |
| `seller_user_id` | UUID, repetible, máx. 100 | No | Solo las ventas de ese vendedor (el `seller_user_id` de las filas; si la venta no tiene vendedor, quien la registró) y las devoluciones de esas ventas. Las ventas importadas que solo traen el nombre del vendedor no coinciden |
| `cashier_user_id` | UUID, repetible, máx. 100 | No | Solo las ventas de ese cajero (el `cashier_user_id` de las filas) y las devoluciones de esas ventas. Con `seller_user_id`, las que cumplen los dos |
| `branch_id` | UUID, repetible, máx. 100 | No | Sucursales de la empresa (`404` si alguna no lo es) |
| `page` | integer | No (1) | ≥ 1 |
| `page_size` | integer | No (50) | 1–100 |
| `cursor` | string | No | El `next_cursor` de la respuesta anterior, para pedir la página siguiente. Ya lleva la página y su tamaño: con `page` o `page_size` distintos de sus valores por defecto, o alterado, `422`. `next_cursor: null` = no hay más páginas |

Ejemplo de solicitud (sin cuerpo): rendimiento por vendedor y sucursal del 1 al 18 de octubre.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-performance?date_from=2026-10-01&date_to=2026-10-18&group_by=seller_branch' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`SalesPerformanceOut`; valores ilustrativos):

```json
{
  "schema_version": "1.0",
  "report": "sales-performance",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-18",
  "generated_at": "2026-10-18T15:00:00Z",
  "as_of": "2026-10-18T15:00:00Z",
  "criteria": {
    "sales_status": "CONFIRMED",
    "date_basis": "operation_date",
    "group_by": "seller_branch",
    "seller_user_id": [],
    "cashier_user_id": [],
    "branch_id": [],
    "timezone": "America/Bogota",
    "date_range": "inclusive"
  },
  "definitions": {
    "valid_transaction_count": "Ventas CONFIRMED con operation_date en el período; las anuladas y los borradores no cuentan.",
    "gross_sales": "Σ subtotal de las líneas vendidas (antes de descuentos, sin impuestos).",
    "discounts": "Σ discount_amount de las líneas vendidas.",
    "returns_amount": "Neto sin impuestos de lo devuelto en el período (por la fecha de la devolución), prorrateado de la línea vendida: (subtotal − discount_amount) × cantidad devuelta / cantidad. Se atribuye al vendedor y al cajero de la venta original y a la sucursal de la devolución.",
    "net_sales": "gross_sales − discounts − returns_amount (sin impuestos).",
    "tax_amount": "Σ tax_amount de las líneas vendidas menos el impuesto prorrateado de lo devuelto (tax_amount × cantidad devuelta / cantidad).",
    "total_amount": "Σ total de las ventas menos Σ total de las devoluciones del período (con impuestos).",
    "units_sold_base": "Unidades base vendidas (quantity × base_quantity_factor_snapshot) menos las devueltas.",
    "products_count": "Productos distintos vendidos en el período.",
    "average_ticket": "net_sales / valid_transaction_count (null sin ventas). Las devoluciones restan importe pero no transacciones.",
    "average_ticket_with_tax": "total_amount / valid_transaction_count (null sin ventas)."
  },
  "source_status": {
    "status": "partial",
    "missing_sources": [
      {
        "source": "sales.pos_terminal",
        "reason": "NOT_CAPTURED",
        "detail": "SIO no registra la terminal POS de la venta; agrupar por cajero es lo más cercano."
      }
    ]
  },
  "page": 1,
  "page_size": 50,
  "next_cursor": null,
  "total_records": 2,
  "total_pages": 1,
  "group_by": "seller_branch",
  "items": [
    {
      "currency_code": "COP",
      "valid_transaction_count": 80,
      "returns_count": 1,
      "gross_sales": "1250000.00",
      "discounts": "25000.00",
      "returns_amount": "15000.00",
      "net_sales": "1210000.00",
      "tax_amount": "61000.00",
      "total_amount": "1271000.00",
      "units_sold_base": "412.0000",
      "products_count": 57,
      "average_ticket": "15125.00",
      "average_ticket_with_tax": "15887.50",
      "seller_user_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
      "seller_name": "ANA GÓMEZ",
      "seller_document": "1000000001",
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "PPAL",
      "branch_name": "Principal",
      "cashier_user_id": null,
      "cashier_name": null,
      "cashier_document": null
    },
    {
      "currency_code": "COP",
      "valid_transaction_count": 52,
      "returns_count": 1,
      "gross_sales": "780000.00",
      "discounts": "15000.00",
      "returns_amount": "10000.00",
      "net_sales": "755000.00",
      "tax_amount": "37000.00",
      "total_amount": "792000.00",
      "units_sold_base": "412.0000",
      "products_count": 57,
      "average_ticket": "14519.23",
      "average_ticket_with_tax": "15230.77",
      "seller_user_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
      "seller_name": "ANA GÓMEZ",
      "seller_document": "1000000001",
      "branch_id": "8d0f7780-8536-41ef-a55c-f18a01fa1bf8",
      "branch_code": "NORTE",
      "branch_name": "Norte",
      "cashier_user_id": null,
      "cashier_name": null,
      "cashier_document": null
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "valid_transaction_count": 132,
      "returns_count": 2,
      "gross_sales": "2030000.00",
      "discounts": "40000.00",
      "returns_amount": "25000.00",
      "net_sales": "1965000.00",
      "tax_amount": "98000.00",
      "total_amount": "2063000.00",
      "units_sold_base": "412.0000",
      "products_count": 57,
      "average_ticket": "14886.36",
      "average_ticket_with_tax": "15628.79"
    }
  ]
}
```

Reglas:

- **Ticket promedio** = `net_sales ÷ valid_transaction_count` (sin impuestos); `average_ticket_with_tax` = `total_amount ÷ valid_transaction_count`. `null` si no hay ventas. `totals` aplica la misma fórmula sobre las sumas: nunca promedia tickets.
- Las anuladas y los borradores no cuentan. Las devoluciones **restan importe, no transacciones**, y se atribuyen al vendedor y al cajero de la venta original y a la sucursal de la devolución.
- Las claves que no aplican a `group_by` van en `null` (por ejemplo, `cashier_*` cuando se agrupa por vendedor; `branch_*` cuando se agrupa solo por vendedor o por cajero).
- `units_sold_base` suma unidades base de productos distintos, así que solo orienta.
- **Sin terminal POS**: SIO no registra la caja o terminal de la venta, por eso `source_status` es siempre `partial` con `missing_sources` `{"source": "sales.pos_terminal", "reason": "NOT_CAPTURED"}`. `group_by=pos` y `group_by=seller_pos` responden `422` (`errors[0].code: "NOT_CAPTURED"`) con ese mismo `missing_sources` en el cuerpo, sin consultar a Sales. El cajero (`cashier`, quien registró la venta) es la aproximación más cercana.
- **Filtros por persona**: `seller_user_id` y `cashier_user_id` se aplican en Sales sobre la venta original, así que una devolución cuenta para el vendedor o el cajero de la venta devuelta. Se publican en `criteria`.
- **Fechas**: `date_from` y `date_to` son fechas de operación de la venta, **ambas incluidas** (`criteria.date_range: "inclusive"`); `criteria.timezone` es la zona horaria de la empresa en la que se registró esa fecha.
- **Paginación**: `next_cursor` lleva a la página siguiente (`null` en la última); `page`/`page_size` siguen funcionando.
- `definitions` las publica Sales.
- Una fila de una sucursal fuera del alcance es incidente de integridad (`503`).

Ejemplo de solicitud (sin cuerpo): las ventas de un vendedor por sucursal y, con el `next_cursor` recibido, la página siguiente.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-performance?date_from=2026-10-01&date_to=2026-10-18&group_by=seller_branch&seller_user_id=3f1e2d4c-5b6a-4789-9abc-def012345678&page_size=1' \
  -H "Authorization: Bearer $ACCESS_TOKEN"

curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-performance?date_from=2026-10-01&date_to=2026-10-18&group_by=seller_branch&seller_user_id=3f1e2d4c-5b6a-4789-9abc-def012345678&cursor=djE6Mjox' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `422` de `group_by=pos` (también `seller_pos`):

```json
{
  "type": "https://sio/errors/business-reporting/validation-error",
  "title": "Solicitud inválida",
  "status": 422,
  "detail": "No se puede agrupar por pos: SIO no registra la terminal POS de la venta; agrupar por cajero es lo más cercano.",
  "instance": "/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-performance",
  "code": "BUSINESS_REPORTING.VALIDATION_ERROR",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "missing_sources": [
    {
      "source": "sales.pos_terminal",
      "reason": "NOT_CAPTURED",
      "detail": "SIO no registra la terminal POS de la venta; agrupar por cajero es lo más cercano."
    }
  ],
  "errors": [
    {
      "field": "group_by",
      "message": "SIO no registra la terminal POS de la venta; agrupar por cajero es lo más cercano.",
      "code": "NOT_CAPTURED"
    }
  ]
}
```

### 16. `GET /companies/{company_id}/reports/profitability`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/profitability` |
| Permisos | `perm:business-reporting:sales_by_employee:read` + `perm:sales:sales:read` + `perm:sales:sales:read-profitability` (solo `admin` y `superadmin`); el enriquecimiento lee productos en Commercial Relationship y Product Catalog con el mismo token |
| Alcance | Empresa. Sin `branch_id`: todas las sucursales, también las inactivas. Con `branch_id`: esas |

Contrato analítico P1 («Rentabilidad y margen bruto»). Por producto (por defecto), categoría principal de Product Catalog o empresa, y por moneda, **sin impuestos**: ventas brutas, descuentos, devoluciones, ventas netas, costo de ventas, margen bruto, margen % y cobertura de costo. Las sumas las calcula Sales (`sales-aggregates/profitability`); por categoría, Business Reporting suma los productos de cada categoría principal y **recalcula** los porcentajes (nunca suma porcentajes). Solo JSON; rechaza con `422` cualquier parámetro desconocido.

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Período por `operation_date` (máximo 1 096 días; `date_to` no posterior a hoy) |
| `group_by` | enum | No (**`product`**) | `product`, `category` (categoría principal) o `company` |
| `company_product_id` | UUID, repetible, máx. 100 | No | Limita a esos productos ([company_product_id](../parametros/company-product-id.md)) |
| `product_id` | UUID, repetible, máx. 100 | No | Otro nombre de `company_product_id` (nombre del contrato). Con los dos y valores distintos, `422` |
| `category_id` | UUID, repetible, máx. 100 | No | Solo los productos cuya **categoría principal** de Product Catalog es esa (las subcategorías no entran solas: envíe también su id). Filtra filas y totales con cualquier `group_by` |
| `currency_code` | texto ISO 4217, repetible | No | Solo esa moneda (`COP`, en mayúsculas; otro formato `422`). Filtra filas y totales |
| `branch_id` | UUID, repetible, máx. 100 | No | Sucursales de la empresa (`404` si alguna no lo es) |
| `page` | integer | No (1) | ≥ 1 |
| `page_size` | integer | No (50) | 1–100 |
| `cursor` | string | No | El `next_cursor` de la respuesta anterior, para pedir la página siguiente. Ya lleva la página y su tamaño: con `page` o `page_size` distintos de sus valores por defecto, o alterado, `422`. `next_cursor: null` = no hay más páginas |

Ejemplo de solicitud (sin cuerpo): rentabilidad por producto del 1 al 18 de octubre.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/profitability?date_from=2026-10-01&date_to=2026-10-18&group_by=product' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`ProfitabilityOut`; valores ilustrativos):

```json
{
  "schema_version": "1.0",
  "report": "profitability",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-18",
  "generated_at": "2026-10-18T15:00:00Z",
  "as_of": "2026-10-18T15:00:00Z",
  "criteria": {
    "sales_status": "CONFIRMED",
    "date_basis": "operation_date",
    "group_by": "product",
    "company_product_id": [],
    "category_id": [],
    "currency_code": [],
    "branch_id": [],
    "timezone": "America/Bogota",
    "date_range": "inclusive"
  },
  "definitions": {
    "gross_sales": "Σ subtotal de las líneas vendidas (sin impuestos).",
    "discounts": "Σ discount_amount de las líneas vendidas.",
    "returns_amount": "Neto sin impuestos de lo devuelto en el período, prorrateado de la línea vendida.",
    "net_sales": "gross_sales − discounts − returns_amount.",
    "cogs": "Σ cost_total de las líneas vendidas con costo conocido menos el cost_total de lo devuelto de esas líneas.",
    "net_sales_with_known_cost": "Ventas netas (con sus devoluciones) de las líneas con costo conocido.",
    "gross_margin_amount": "net_sales_with_known_cost − cogs.",
    "gross_margin_percent": "gross_margin_amount / net_sales_with_known_cost × 100 (4 decimales; null si es 0).",
    "cost_coverage_percent": "net_sales_with_known_cost / net_sales × 100 (null si net_sales es 0).",
    "lines_count": "Líneas vendidas en el período.",
    "unknown_cost_lines": "Líneas vendidas sin costo conocido (quedan fuera de cogs y del margen).",
    "units_sold_base": "Unidades base vendidas menos las devueltas."
  },
  "source_status": {
    "status": "partial",
    "missing_sources": [
      {
        "source": "sales.line_cost",
        "reason": "UNKNOWN_COST_LINES",
        "detail": "2 líneas en COP sin costo conocido; cobertura 97.5610 %."
      }
    ]
  },
  "page": 1,
  "page_size": 50,
  "next_cursor": null,
  "total_records": 1,
  "total_pages": 1,
  "group_by": "product",
  "valuation_method": "FIFO",
  "cost_basis": "unit_cost_snapshot at sale time",
  "taxes_included": false,
  "items": [
    {
      "currency_code": "COP",
      "gross_sales": "637000.00",
      "discounts": "8000.00",
      "returns_amount": "4000.00",
      "net_sales": "625000.00",
      "cogs": "390000.00",
      "net_sales_with_known_cost": "600000.00",
      "gross_margin_amount": "210000.00",
      "gross_margin_percent": "35.0000",
      "cost_coverage_percent": "96.0000",
      "lines_count": 84,
      "unknown_cost_lines": 2,
      "units_sold_base": "1250.0000",
      "company_product_id": "9b2c4e6a-1d3f-4a5b-8c7d-0e1f2a3b4c5d",
      "product_code": "A-001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {
        "id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d",
        "code": "TAB",
        "name": "Tableta"
      },
      "category": {
        "id": "b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
        "code": "ANALG",
        "name": "Analgésicos"
      },
      "products_count": null
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "gross_sales": "1037000.00",
      "discounts": "8000.00",
      "returns_amount": "4000.00",
      "net_sales": "1025000.00",
      "cogs": "650000.00",
      "net_sales_with_known_cost": "1000000.00",
      "gross_margin_amount": "350000.00",
      "gross_margin_percent": "35.0000",
      "cost_coverage_percent": "97.5610",
      "lines_count": 104,
      "unknown_cost_lines": 2,
      "units_sold_base": "1250.0000"
    }
  ]
}
```

Reglas:

| Campo | Fórmula |
|---|---|
| `net_sales` | `gross_sales − discounts − returns_amount` |
| `cogs` | Costo FIFO guardado en cada línea al vender (`valuation_method: "FIFO"`, `cost_basis: "unit_cost_snapshot at sale time"`), menos el costo de lo devuelto |
| `gross_margin_amount` | `net_sales_with_known_cost − cogs` |
| `gross_margin_percent` | `gross_margin_amount ÷ net_sales_with_known_cost × 100` (4 decimales; `null` si el denominador es 0) |
| `cost_coverage_percent` | `net_sales_with_known_cost ÷ net_sales × 100` |

- Las líneas **sin costo conocido** quedan fuera de `cogs` y del margen (se cuentan en `unknown_cost_lines`) y dejan el reporte en `partial` con `missing_sources` `{"source": "sales.line_cost", "reason": "UNKNOWN_COST_LINES"}`, uno por moneda afectada. Sin esas líneas es `complete`.
- Con `group_by=category`, `category` es la categoría principal del producto en Product Catalog; los productos sin categoría principal forman el grupo `category: null`. `products_count` dice cuántos productos tiene el grupo (en las otras agrupaciones es `null`). Se agrupan hasta 20 000 productos por solicitud (`422 TOO_MANY_PRODUCTS` si hay más; filtre por sucursal o producto). Usa el presupuesto de 30 s de los reportes mes a mes.
- Con `group_by=company` las filas no traen producto ni categoría (`null`).
- **Filtro por categoría** (`category_id`): Business Reporting lee todos los productos vendidos del filtro (hasta 20 000), deja los de esas categorías principales y **recalcula** `totals` con ellos (los porcentajes se recalculan desde las sumas). Con `group_by=company` la fila por moneda es esa misma suma.
- **Filtro por moneda** (`currency_code`): deja las filas y los totales de esas monedas; nunca se suman monedas distintas. Por producto, con este filtro también se leen todos los productos y se pagina en Business Reporting.
- **Fechas**: `date_from` y `date_to` son fechas de operación, ambas incluidas (`criteria.date_range: "inclusive"`); `criteria.timezone` es la zona de la empresa.
- **Paginación**: `next_cursor` lleva a la página siguiente (`null` en la última).

Ejemplo de solicitud (sin cuerpo): margen de los analgésicos en pesos, por producto.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/profitability?date_from=2026-10-01&date_to=2026-10-18&group_by=product&category_id=b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e&currency_code=COP' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
- Un producto que Commercial Relationship no reconoce es incidente de integridad (`503`).

### 17. `GET /companies/{company_id}/reports/inventory-health`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/inventory-health` |
| Permisos | `perm:business-reporting:stock_evolution:read` + `perm:inventory:stock_evolution:read` (`superadmin`, `admin`, `Inventario`) |
| Alcance | Empresa. Sin `branch_id`: todas las sucursales, también las inactivas. Con `branch_id`: esas |

Contrato analítico P2 («Salud de inventario»). Una fila por **sucursal y producto**, en unidad base y calculada por Inventory **desde el kárdex** con la fecha original de cada movimiento: saldo al inicio y al corte, días activos, días con stock en cero al cierre del día (en la zona horaria de la empresa), tasa de quiebre, quiebres, reposiciones y el mínimo y el objetivo de la política de stock. Orden: más días en cero primero. Solo JSON; rechaza con `422` cualquier parámetro desconocido (también `format` y `as_of`).

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Período en la zona horaria de la empresa (máximo 1 096 días; `date_to` no posterior a hoy) |
| `group_by` | enum | No (**`product_branch`**) | Único agrupamiento: una fila por sucursal y producto. Otro valor, `422` |
| `company_product_id` | UUID, repetible, máx. 100 | No | Limita a esos productos ([company_product_id](../parametros/company-product-id.md)) |
| `product_id` | UUID, repetible, máx. 100 | No | Otro nombre de `company_product_id` (contrato). Con los dos y valores distintos, `422` |
| `only_with_stockouts` | boolean | No (`false`) | `true`: solo los pares sucursal-producto con algún día en cero |
| `branch_id` | UUID, repetible, máx. 100 | No | Sucursales de la empresa (`404` si alguna no lo es) |
| `warehouse_id` | UUID, repetible, máx. 100 | No | Otro nombre de `branch_id` (contrato, «bodega»): el inventario de SIO es por sucursal. Con los dos y valores distintos, `422` |
| `page` | integer | No (1) | ≥ 1 |
| `page_size` | integer | No (50) | 1–100 |
| `cursor` | string | No | El `next_cursor` de la respuesta anterior, para pedir la página siguiente. Ya lleva la página y su tamaño: con `page` o `page_size` distintos de sus valores por defecto, o alterado, `422`. `next_cursor: null` = no hay más páginas |

Ejemplo de solicitud (sin cuerpo): los productos que tuvieron quiebre del 1 al 18 de octubre.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/inventory-health?date_from=2026-10-01&date_to=2026-10-18&only_with_stockouts=true&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`InventoryHealthOut`; valores ilustrativos):

```json
{
  "schema_version": "1.0",
  "report": "inventory-health",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-18",
  "generated_at": "2026-10-18T15:00:00Z",
  "as_of": "2026-10-18T15:00:00Z",
  "criteria": {
    "group_by": "product_branch",
    "only_with_stockouts": true,
    "quantity_basis": "kardex",
    "company_product_id": [],
    "from": "2026-10-01T00:00:00-05:00",
    "to": "2026-10-19T00:00:00-05:00",
    "instant_range": "from_inclusive_to_exclusive",
    "branch_id": [],
    "timezone": "America/Bogota",
    "date_range": "inclusive"
  },
  "definitions": {
    "zero_stock_days": "Días activos del período cuyo saldo al cierre del día (zona de la empresa) es ≤ 0.",
    "active_days": "Días del período desde el primer movimiento del par sucursal-producto (o desde date_from).",
    "zero_stock_rate": "zero_stock_days / active_days.",
    "stockout_events": "Días del período cuyo saldo al cierre es ≤ 0 después de un cierre > 0 (o de un saldo inicial > 0); lo que entra y sale el mismo día no cuenta.",
    "replenishments": "Días del período cuyo saldo al cierre es > 0 después de un cierre ≤ 0.",
    "last_stockout_ended_at": "Fin del último quiebre: el movimiento que devolvió existencias el último día de reposición del período; null si sigue agotado al corte o si no hubo reposición.",
    "below_minimum": "closing_quantity < minimum_stock de la política activa; null sin política.",
    "confirmed_shrinkage": "Siempre false: un ajuste negativo genérico no confirma una merma."
  },
  "source_status": {
    "status": "partial",
    "missing_sources": [
      {
        "source": "inventory.minimum_stock",
        "reason": "NO_POLICIES",
        "detail": "Ningún producto del filtro tiene stock mínimo configurado: minimum_stock y below_minimum van en null."
      }
    ]
  },
  "page": 1,
  "page_size": 20,
  "next_cursor": "djE6MjoyMA",
  "total_records": 27,
  "total_pages": 2,
  "timezone": "America/Bogota",
  "totals": {
    "pairs": 340,
    "pairs_with_stockouts": 27,
    "zero_stock_days": 96,
    "pairs_below_minimum": null
  },
  "items": [
    {
      "company_product_id": "c4d5e6f7-a8b9-4c0d-9e1f-2a3b4c5d6e7f",
      "product_code": "A-001",
      "product_name": "Acetaminofén 500 mg",
      "base_unit": {
        "id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d",
        "code": "TAB",
        "name": "Tableta"
      },
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "PPAL",
      "branch_name": "Principal",
      "opening_quantity": "120.0000",
      "closing_quantity": "0.0000",
      "minimum_stock": null,
      "target_stock": null,
      "below_minimum": null,
      "active_days": 18,
      "zero_stock_days": 4,
      "zero_stock_rate": "0.2222",
      "stockout_events": 1,
      "first_stockout_at": "2026-10-14T21:12:00Z",
      "last_stockout_at": "2026-10-14T21:12:00Z",
      "replenishments": 0,
      "last_movement_at": "2026-10-14T21:12:00Z",
      "last_stockout_ended_at": null,
      "currently_out_of_stock": true
    }
  ]
}
```

Reglas:

| Campo | Significado |
|---|---|
| `active_days` | Días del período desde el primer movimiento del par sucursal-producto (o desde `date_from`) |
| `zero_stock_days` | Días activos cuyo saldo al cierre del día es ≤ 0 |
| `zero_stock_rate` | `zero_stock_days ÷ active_days` (fracción, 4 decimales; no es porcentaje) |
| `stockout_events` | Días del período que **cerraron** en 0 después de un cierre con existencias (o de un saldo inicial con existencias). Lo que entra y sale el mismo día no cuenta: un ajuste que suma y resta el mismo día no es un quiebre. `first_stockout_at` y `last_stockout_at`: el último movimiento del primer y del último de esos días |
| `replenishments` | Días del período que cerraron con existencias después de un cierre en 0 |
| `last_stockout_ended_at` | **Hasta cuándo fue el último quiebre**: el momento en que volvió a haber existencias (el movimiento que llevó el saldo de 0 a más de 0 el último día de reposición). `null` si el producto **sigue agotado** al corte o si no se repuso dentro del período |
| `currently_out_of_stock` | El saldo al corte es ≤ 0 |
| `minimum_stock`, `target_stock`, `below_minimum` | De la política de stock activa; `null` si no hay política |

- `totals` cubre **todo el filtro**, no solo la página: `pairs` (pares sucursal-producto), `pairs_with_stockouts`, `zero_stock_days` y `pairs_below_minimum` (`null` si ningún producto tiene política).
- `criteria.from` y `criteria.to` son los instantes del período en la zona de la empresa (`to` excluido). `as_of` es el fin del período o, si aún no llega, la hora de la consulta.
- **Sin políticas de stock mínimo**: si ningún producto del filtro tiene mínimo configurado, `minimum_stock`, `target_stock` y `below_minimum` van en `null` (nunca en cero) y el reporte es `partial` con `missing_sources` `{"source": "inventory.minimum_stock", "reason": "NO_POLICIES"}`.
- Sin costos. Un producto que Commercial Relationship no reconoce, o una sucursal fuera del alcance, es incidente de integridad (`503`).

### 18. `GET /companies/{company_id}/reports/inventory-shrinkage`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/inventory-shrinkage` |
| Permisos | `perm:business-reporting:stock_evolution:read` + `perm:inventory:adjustments:read`; los costos, solo con `perm:inventory:valuation:read` (`superadmin`, `admin`, `Inventario` tienen los tres) |
| Alcance | Empresa. Sin `branch_id`: todas las sucursales, también las inactivas. Con `branch_id`: esas |

Contrato analítico P2 («Mermas»). Los **ajustes negativos** (`NEGATIVE_ADJUSTMENT`) y las **reconciliaciones negativas** (`RECONCILIATION_NEGATIVE`) del período, del más reciente al más antiguo, con producto, sucursal, cantidad en unidad base y el motivo que escribió quien hizo el ajuste. Son **candidatos** a merma: el reporte no confirma ninguna. Solo JSON; rechaza con `422` cualquier parámetro desconocido.

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Período en la zona horaria de la empresa (máximo 1 096 días; `date_to` no posterior a hoy) |
| `movement_type` | repetible, máx. 2 | No (los dos) | `NEGATIVE_ADJUSTMENT`, `RECONCILIATION_NEGATIVE`; otro tipo es `422` |
| `company_product_id` | UUID, repetible, máx. 100 | No | Limita a esos productos ([company_product_id](../parametros/company-product-id.md)) |
| `product_id` | UUID, repetible, máx. 100 | No | Otro nombre de `company_product_id` (contrato). Con los dos y valores distintos, `422` |
| `branch_id` | UUID, repetible, máx. 100 | No | Sucursales de la empresa (`404` si alguna no lo es) |
| `warehouse_id` | UUID, repetible, máx. 100 | No | Otro nombre de `branch_id` (contrato, «bodega»). Con los dos y valores distintos, `422` |
| `page` | integer | No (1) | ≥ 1 |
| `page_size` | integer | No (50) | 1–100 |
| `cursor` | string | No | El `next_cursor` de la respuesta anterior, para pedir la página siguiente. Ya lleva la página y su tamaño: con `page` o `page_size` distintos de sus valores por defecto, o alterado, `422`. `next_cursor: null` = no hay más páginas |

Ejemplo de solicitud (sin cuerpo): los ajustes negativos del 1 al 18 de octubre.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/inventory-shrinkage?date_from=2026-10-01&date_to=2026-10-18&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`InventoryShrinkageOut`; valores ilustrativos, con `perm:inventory:valuation:read`):

```json
{
  "schema_version": "1.0",
  "report": "inventory-shrinkage",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-18",
  "generated_at": "2026-10-18T15:00:00Z",
  "as_of": "2026-10-18T15:00:00Z",
  "criteria": {
    "movement_type": [
      "NEGATIVE_ADJUSTMENT",
      "RECONCILIATION_NEGATIVE"
    ],
    "company_product_id": [],
    "from": "2026-10-01T00:00:00-05:00",
    "to": "2026-10-19T00:00:00-05:00",
    "instant_range": "from_inclusive_to_exclusive",
    "branch_id": [],
    "timezone": "America/Bogota",
    "date_range": "inclusive"
  },
  "definitions": {
    "movement_type": "NEGATIVE_ADJUSTMENT (ajuste negativo) o RECONCILIATION_NEGATIVE (reconciliación negativa).",
    "quantity": "Cantidad que salió, positiva y en unidad base.",
    "reason": "Motivo en texto libre, tal cual se registró o importó.",
    "reason_code": "Siempre null: SIO no tiene catálogo de motivos.",
    "confirmed_shrinkage": "Siempre false: un ajuste negativo genérico no confirma una merma.",
    "movement_value": "quantity × unit_cost (costo FIFO del movimiento); solo con perm:inventory:valuation:read."
  },
  "source_status": {
    "status": "partial",
    "missing_sources": [
      {
        "source": "inventory.reason_code",
        "reason": "NOT_CATALOGED",
        "detail": "SIO no tiene catálogo de motivos (daño, vencimiento, pérdida, conteo): reason_code es null y el motivo va en texto libre; ningún ajuste confirma una merma."
      }
    ]
  },
  "page": 1,
  "page_size": 20,
  "next_cursor": null,
  "total_records": 16,
  "total_pages": 1,
  "timezone": "America/Bogota",
  "includes_costs": true,
  "totals": [
    {
      "movement_type": "NEGATIVE_ADJUSTMENT",
      "movements_count": 14,
      "quantity": "63.0000",
      "movement_value": "18250.75",
      "unknown_cost_count": 1
    },
    {
      "movement_type": "RECONCILIATION_NEGATIVE",
      "movements_count": 2,
      "quantity": "5.0000",
      "movement_value": "1520.00",
      "unknown_cost_count": 0
    }
  ],
  "items": [
    {
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code": "I-400",
      "product_name": "Ibuprofeno 400 mg",
      "base_unit": {
        "id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d",
        "code": "TAB",
        "name": "Tableta"
      },
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "PPAL",
      "branch_name": "Principal",
      "movement_id": "0b1c2d3e-4f5a-4b6c-8d7e-9f0a1b2c3d4e",
      "occurred_at": "2026-10-05T15:00:00Z",
      "movement_type": "NEGATIVE_ADJUSTMENT",
      "quantity": "3.0000",
      "reason": "Vencido",
      "reason_code": null,
      "confirmed_shrinkage": false,
      "imported": false,
      "unit_cost": "120.5000",
      "movement_value": "361.50",
      "cost_known": true
    }
  ]
}
```

Reglas:

- **Sin catálogo de motivos de merma**: SIO no clasifica el motivo (daño, vencimiento, pérdida, conteo). `reason` es el texto libre del ajuste, `reason_code` es siempre `null` y `confirmed_shrinkage` siempre `false` (un ajuste genérico no confirma una merma). Por eso el reporte es **siempre** `partial`, con `missing_sources` `{"source": "inventory.reason_code", "reason": "NOT_CATALOGED"}`.
- `imported` indica que el movimiento viene de la importación histórica (cargue del ERP), no de una operación hecha en SIO.
- `totals` trae un bloque por tipo de movimiento sobre **todo el filtro**: `movements_count`, `quantity` (suma productos distintos, así que solo orienta) y, con costos, `movement_value` y `unknown_cost_count`.
- **Costos** (`unit_cost`, `movement_value`, `cost_known` y los de `totals`) solo con `perm:inventory:valuation:read`; sin él, `includes_costs` es `false`, esos campos van en `null` (nunca en cero) y `missing_sources` añade `{"source": "inventory.valuation", "reason": "NOT_PERMITTED"}`.
- `definitions` describe los campos propios de los ajustes (tipo, cantidad, motivo y valor).
- **Fechas** (fichas 17 y 18): `date_from` y `date_to` son días en la zona de la empresa, ambos incluidos (`criteria.date_range: "inclusive"`); en instantes, `criteria.from` incluido y `criteria.to` (medianoche del día siguiente a `date_to`) excluido (`instant_range: "from_inclusive_to_exclusive"`).
- **Paginación** (fichas 17 y 18): `next_cursor` lleva a la página siguiente (`null` en la última).

Ejemplo de solicitud (sin cuerpo): ajustes negativos de un producto en una bodega con los nombres del contrato y la página siguiente de la salud de inventario con su cursor.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/inventory-shrinkage?date_from=2026-10-01&date_to=2026-10-18&product_id=9b2c4e6a-1d3f-4a5b-8c7d-0e1f2a3b4c5d&warehouse_id=7c9e6679-7425-40de-944b-e07fc1f90ae7' \
  -H "Authorization: Bearer $ACCESS_TOKEN"

curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/inventory-health?date_from=2026-10-01&date_to=2026-10-18&only_with_stockouts=true&cursor=djE6MjoyMA' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

### 19. `GET /companies/{company_id}/reports/pricing-inputs`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/pricing-inputs` |
| Permisos | `perm:business-reporting:sales_by_employee:read` y, en los propietarios: `perm:commercial-relationship:company_products:read`, `perm:commercial-relationship:company_product_presentations:read`, `perm:commercial-relationship:price_lists:read`, `perm:commercial-relationship:price_list_items:read`, `perm:product-catalog:products:read`, `perm:inventory:balances:read` (y `perm:inventory:valuation:read` para costos) y `perm:sales:sales:read-profitability` (solo `admin` y `superadmin`) |
| Alcance | Empresa. Sin `branch_id`: stock, costo y demanda de todas las sucursales. Con `branch_id`: de esas (los precios son de la empresa) |

Contrato analítico P3 («Insumos para analizar precios»). Para **1 a 20 productos**: sus presentaciones con el precio vigente en cada lista de precios y su historial, el precio por unidad base, el costo por presentación y el margen al precio vigente, el stock por sucursal con la última compra y la demanda de los últimos `months` meses (unidades, ventas netas y margen por mes). **No recomienda ni aplica precios** (`requires_approval: true`): solo reúne los datos para que una persona decida. Solo JSON; no tiene `date_from` ni `date_to` y rechaza con `422` cualquier parámetro desconocido.

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `company_product_id` | UUID, repetible | **Sí** (o `product_id`), de 1 a 20 | Productos de la empresa ([company_product_id](../parametros/company-product-id.md)); sin ninguno o con más de 20, `422`; uno que no es de la empresa, `404` |
| `product_id` | UUID, repetible | No | Otro nombre de `company_product_id` (contrato). Con los dos y valores distintos, `422` |
| `company_product_presentation_id` | UUID, repetible, máx. 100 | No | Solo esas presentaciones en `presentations` (precios vigentes, historial y costo por presentación). Cada una debe ser de un producto pedido; si no, `404` |
| `months` | integer | No (12) | 1–24. Meses calendario de demanda, terminando en el mes en curso (el último, hasta hoy) |
| `as_of` | date-time **con zona** | No (ahora) | Instante en que se evalúa la vigencia de los precios (por ejemplo `2026-10-10T00:00:00-05:00`) |
| `branch_id` | UUID, repetible, máx. 100 | No | Sucursales de la empresa para stock, costo y demanda (`404` si alguna no lo es) |

Ejemplo de solicitud (sin cuerpo): insumos de un producto con 3 meses de demanda. El `company_product_id` se toma de la respuesta de la búsqueda de productos de la empresa ([company_product_id](../parametros/company-product-id.md)).

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/pricing-inputs?company_product_id=1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d&months=3' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`PricingInputsOut`; valores ilustrativos; `demand` recortado al último mes, la respuesta trae los 3):

```json
{
  "schema_version": "1.0",
  "report": "pricing-inputs",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-08-01",
  "date_to": "2026-10-18",
  "generated_at": "2026-10-18T15:00:00Z",
  "as_of": "2026-10-18T15:00:00Z",
  "criteria": {
    "company_product_id": [
      "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d"
    ],
    "company_product_presentation_id": [],
    "branch_id": [],
    "months": 3,
    "timezone": "America/Bogota",
    "date_range": "inclusive"
  },
  "definitions": {
    "current_prices": "Precios ACTIVE vigentes en as_of (valid_from ≤ as_of < valid_to), por lista de precios.",
    "price_per_base_unit": "unit_price / base_quantity de la presentación.",
    "cost_per_presentation": "average_unit_cost (FIFO de las capas abiertas, en unidad base) × base_quantity.",
    "margin_percent": "(unit_price − cost_per_presentation) / unit_price × 100, con el precio de lista tal cual.",
    "demand": "Por mes calendario: unidades netas vendidas (en unidad base), ventas netas sin impuestos y margen."
  },
  "source_status": {
    "status": "partial",
    "missing_sources": [
      {
        "source": "competitor_prices",
        "reason": "NOT_INTEGRATED",
        "detail": "No hay una fuente autorizada de precios de competencia."
      },
      {
        "source": "pricing_constraints",
        "reason": "NOT_DEFINED",
        "detail": "SIO no tiene margen mínimo, precio mínimo o máximo ni variación máxima aprobados."
      },
      {
        "source": "demand_elasticity",
        "reason": "NOT_AVAILABLE",
        "detail": "No hay señal de elasticidad; solo la demanda histórica."
      }
    ]
  },
  "prices_as_of": "2026-10-18T15:00:00Z",
  "includes_costs": true,
  "requires_approval": true,
  "items": [
    {
      "company_product_id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
      "product_code": "L-010",
      "product_name": "Loratadina 10 mg",
      "base_unit": {
        "id": "6a7b8c9d-0e1f-4a2b-8c3d-4e5f6a7b8c9d",
        "code": "TAB",
        "name": "Tableta"
      },
      "stock": {
        "quantity": "40.0000",
        "branches_with_stock": 1,
        "last_movement_at": "2026-10-05T15:00:00Z",
        "last_purchase_at": "2026-10-05T15:00:00Z",
        "inventory_value": "24000.00",
        "average_unit_cost": "600.0000",
        "has_unknown_cost": false,
        "last_purchase_unit_cost": "610.0000",
        "branches": [
          {
            "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
            "branch_code": "PPAL",
            "branch_name": "Principal",
            "quantity": "40.0000",
            "average_unit_cost": "600.0000"
          }
        ]
      },
      "presentations": [
        {
          "company_product_presentation_id": "2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e",
          "code": "CAJ10",
          "name": "Caja x 10",
          "internal_code": "L-010-10",
          "sku": null,
          "base_quantity": "10.0000",
          "is_sellable": true,
          "status": "ACTIVE",
          "cost_per_presentation": "6000.00",
          "current_prices": [
            {
              "price_list_id": "4d5e6f7a-8b9c-4d0e-9f1a-2b3c4d5e6f7a",
              "price_list_code": "GEN",
              "price_list_name": "General",
              "is_default": true,
              "unit_price": "10000.00",
              "currency_code": "COP",
              "valid_from": "2026-10-05T15:00:00Z",
              "origin": "MANUAL",
              "price_per_base_unit": "1000.0000",
              "margin_percent": "40.0000"
            }
          ],
          "price_history": [
            {
              "price_list_id": "4d5e6f7a-8b9c-4d0e-9f1a-2b3c4d5e6f7a",
              "unit_price": "10000.00",
              "currency_code": "COP",
              "valid_from": "2026-10-05T15:00:00Z",
              "valid_to": null,
              "status": "ACTIVE",
              "origin": "MANUAL",
              "closure_reason": null
            },
            {
              "price_list_id": "4d5e6f7a-8b9c-4d0e-9f1a-2b3c4d5e6f7a",
              "unit_price": "8000.00",
              "currency_code": "COP",
              "valid_from": "2025-01-01T00:00:00Z",
              "valid_to": "2026-10-05T15:00:00Z",
              "status": "CLOSED",
              "origin": "MANUAL",
              "closure_reason": "UPDATED"
            }
          ],
          "price_history_truncated": false
        }
      ],
      "demand": [
        {
          "month": "2026-10",
          "date_from": "2026-10-01",
          "date_to": "2026-10-18",
          "sales": [
            {
              "currency_code": "COP",
              "units_sold_base": "10.0000",
              "net_sales": "10000.00",
              "cogs": "6000.00",
              "gross_margin_amount": "4000.00",
              "gross_margin_percent": "40.0000",
              "cost_coverage_percent": "100.0000"
            }
          ]
        }
      ],
      "product_prices": [],
      "competitor_prices": null
    }
  ]
}
```

Reglas:

| Campo | Significado |
|---|---|
| `prices_as_of` | Instante de vigencia de los precios (`as_of` pedido o la hora de la consulta) |
| `date_from`, `date_to` | Primer y último día de los meses de demanda |
| `presentations[].current_prices[]` | Precios `ACTIVE` vigentes en `prices_as_of` (`valid_from ≤ prices_as_of < valid_to`), uno por lista |
| `price_per_base_unit` | `unit_price ÷ base_quantity` de la presentación |
| `cost_per_presentation` | `stock.average_unit_cost` (costo promedio FIFO de las capas abiertas, en unidad base) × `base_quantity` |
| `margin_percent` | `(unit_price − cost_per_presentation) ÷ unit_price × 100`, con el precio de lista tal cual; `null` sin costo |
| `presentations[].price_history[]` | Hasta 50 precios de la presentación (vigentes, futuros y cerrados), el más reciente primero; `price_history_truncated` dice si había más |
| `product_prices[]` | Precios registrados para el producto sin presentación (hasta 50); el filtro `company_product_presentation_id` **no** los quita, porque no son de ninguna presentación |
| `stock` | Cantidad total en unidad base, sucursales con stock, último movimiento, última compra y, con valoración, valor, costo promedio, `has_unknown_cost` y costo de la última compra; `branches[]` por sucursal |
| `demand[]` | Un bloque por mes calendario con `sales[]` por moneda (unidades base netas, ventas netas sin impuestos, costo, margen y cobertura); `sales` vacío si no se vendió |

- **Sin precios de competencia, restricciones ni elasticidad**: SIO no tiene una fuente autorizada de precios de competencia (`competitor_prices` es siempre `null`), ni margen mínimo, precio mínimo o máximo o variación máxima aprobados, ni una señal de elasticidad. Van siempre en `missing_sources` (`competitor_prices`/`NOT_INTEGRATED`, `pricing_constraints`/`NOT_DEFINED`, `demand_elasticity`/`NOT_AVAILABLE`), así que el reporte es **siempre** `partial`.
- Sin `perm:inventory:valuation:read` no hay costos: `includes_costs` es `false`, los costos de `stock` (`inventory_value`, `average_unit_cost`, `has_unknown_cost`, `last_purchase_unit_cost` y el de cada sucursal), `cost_per_presentation` y `margin_percent` van en `null` y `missing_sources` añade `inventory.valuation`/`NOT_PERMITTED`.
- Hace varias llamadas en paralelo (una por producto a Commercial Relationship y una por mes a Sales): usa el presupuesto de 30 s de los reportes mes a mes.
- **Filtro por presentación** (`company_product_presentation_id`): recorta solo `presentations`. `product_prices`, `stock` y `demand` siguen siendo del producto completo (Sales no da la demanda por presentación en este agregado).
- **No pagina**: a lo sumo 20 productos por solicitud, así que no hay `page`, `page_size`, `cursor` ni `next_cursor` (`cursor` responde `422`). `criteria.timezone` es la zona de la empresa con la que se cuentan los meses; `date_from` y `date_to` de los meses de demanda están incluidos (`criteria.date_range: "inclusive"`).

Ejemplo de solicitud (sin cuerpo): con el nombre del contrato `product_id` y solo una presentación.

```bash
curl -sS 'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/pricing-inputs?product_id=1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d&company_product_presentation_id=2b3c4d5e-6f7a-4b8c-9d0e-1f2a3b4c5d6e&months=3' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

## Errores frecuentes

| Respuesta | Causa | Qué hacer |
|---|---|---|
| `403 BUSINESS_REPORTING.FORBIDDEN` | Falta el permiso del reporte **o** el permiso de lectura del servicio propietario | Comprobar ambos permisos en el token |
| `404 BUSINESS_REPORTING.NOT_FOUND` | Empresa inexistente, sin membresía `ACTIVE`, o `branch_id` de otra empresa | Validar `company_id` y `branch_id` con `/me/operational-context` |
| `422` `INVALID_DATE_RANGE` / `PERIOD_TOO_LONG` / `DATE_IN_FUTURE` | Período inválido (orden, más de 1 096 días, fecha final futura) | Corregir fechas; el «hoy» se calcula en la zona horaria de la empresa |
| `422` por `branch_id` en ruta de sucursal | Se envió `branch_id` por consulta en una ruta `/branches/{branch_id}/…` | Quitar el parámetro |
| `422` por CSV | Más de 50 000 filas | Acotar el período o filtrar |
| `422` en vencimientos por lote | `date_from`, `format` u otro parámetro que el reporte 14 no admite, o `expiry_from` posterior a `expiry_to` (`INVALID_DATE_RANGE`) | Usar solo los parámetros de la ficha 14 |
| `422` en los contratos analíticos (15 a 19) | `format`, `bom` u otro parámetro que la ficha no lista (`UNKNOWN_FIELD`); `group_by=pos` en rendimiento de ventas (SIO no registra la terminal POS: `INVALID_FORMAT` en `group_by`); `movement_type` distinto de los dos negativos en mermas | Usar solo los parámetros de cada ficha; para aproximar el POS, `group_by=cashier` o `cashier_branch` |
| `422` en insumos de precios | Sin `company_product_id` o con más de 20 (`company_product_id`: «List should have at most 20 items…») | Pedir de 1 a 20 productos por solicitud |
| `422 TOO_MANY_PRODUCTS` en rentabilidad | `group_by=category` con más de 20 000 productos vendidos en el filtro | Filtrar por sucursal, producto o período |
| `404` en insumos de precios | Un `company_product_id` que no es de la empresa | Tomar el id de la búsqueda de productos de la empresa |
| `503 BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Un servicio no respondió a tiempo (10 s JSON, 120 s CSV), respondió algo inválido o falló la identidad de existencias | Reintentar; no hay reportes parciales |

## Dependencias

| Servicio | Uso |
|---|---|
| Operational Context | Membresía, datos de la empresa (zona horaria) y sucursales; siempre antes de cualquier otra llamada |
| Sales | Agregaciones de ventas (reportes 3 a 6, 11 y 13), rendimiento y rentabilidad (15, 16 y la demanda de 19), con el token del usuario |
| Purchase | Compras del período (7 y 8) y compras por producto (12) |
| Inventory | Evolución de existencias por sucursal y consolidada (9 y 10), saldo por lote con su vencimiento (14), salud de inventario y ajustes negativos (17 y 18) y posición y costo por producto (19) |
| Commercial Relationship, Product Catalog | Códigos, nombres, presentaciones, unidades base y categoría principal de los productos; listas de precios y precios (19) |

## Cobertura

| Verificación | Resultado |
|---|---|
| Operaciones en el OpenAPI desplegado | 10 (de la 11 a la 19 aún no están desplegadas en esta URL) |
| Operaciones documentadas | 19 (17 reportes + 2 de salud) |
| Permisos contrastados con el código | Sí (`api/reports.py` y, de la 15 a la 19, `api/analytics.py`) |
| Ejemplos de las fichas 15 a 19 | Generados con la aplicación y los dobles de `tests/fakes.py` y validados contra su `response_model` (2026-12-21); los ids se sustituyeron por valores ilustrativos y `definitions` de 15 y 16 por las que publica Sales (`sales_analytics.py`) |
| Esquemas contrastados | Sí (OpenAPI desplegado generado desde los modelos del servicio) |
| Pendiente | Contenido exacto de `criteria`; valores de `status`/`receipt_status` en compras (se documentan en la ficha de Purchase) |
