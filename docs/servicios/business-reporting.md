# Business Reporting API

> **Autor:** pipicano25 Anderson Daniel Pipicano Ruiz

[← Índice](../index.md) · [Autenticación](../guias/autenticacion.md) · [Permisos](../guias/permisos.md) · [Errores](../guias/errores.md) · [Parámetros](../parametros/README.md)

## Introducción

Business Reporting genera, **bajo demanda y solo en lectura**, cuatro reportes de negocio por empresa o por sucursal: productos más vendidos, ventas por sucursal, compras del período y evolución de existencias. Cada reporte existe en dos rutas (empresa y sucursal) y puede devolverse en JSON o descargarse en CSV. Además tiene dos reportes mes a mes, solo por empresa: ventas y compras de cada mes con sus productos principales. No almacena datos propios: consulta Sales, Purchase, Inventory, Commercial Relationship, Product Catalog y Operational Context en cada solicitud.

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

`Ventas` tiene los dos reportes de ventas: productos más vendidos y ventas por sucursal (este último desde 2026-12-06). Los reportes mes a mes de ventas y de compras reutilizan los permisos de productos más vendidos y de compras. Ventas por empleado tiene permiso propio (2026-12-12) porque muestra el desempeño de cada persona: solo lo tiene el grupo `admin` (y el superadministrador, que tiene todos).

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

## Errores frecuentes

| Respuesta | Causa | Qué hacer |
|---|---|---|
| `403 BUSINESS_REPORTING.FORBIDDEN` | Falta el permiso del reporte **o** el permiso de lectura del servicio propietario | Comprobar ambos permisos en el token |
| `404 BUSINESS_REPORTING.NOT_FOUND` | Empresa inexistente, sin membresía `ACTIVE`, o `branch_id` de otra empresa | Validar `company_id` y `branch_id` con `/me/operational-context` |
| `422` `INVALID_DATE_RANGE` / `PERIOD_TOO_LONG` / `DATE_IN_FUTURE` | Período inválido (orden, más de 1 096 días, fecha final futura) | Corregir fechas; el «hoy» se calcula en la zona horaria de la empresa |
| `422` por `branch_id` en ruta de sucursal | Se envió `branch_id` por consulta en una ruta `/branches/{branch_id}/…` | Quitar el parámetro |
| `422` por CSV | Más de 50 000 filas | Acotar el período o filtrar |
| `503 BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Un servicio no respondió a tiempo (10 s JSON, 120 s CSV), respondió algo inválido o falló la identidad de existencias | Reintentar; no hay reportes parciales |

## Dependencias

| Servicio | Uso |
|---|---|
| Operational Context | Membresía, datos de la empresa (zona horaria) y sucursales; siempre antes de cualquier otra llamada |
| Sales | Agregaciones de ventas (reportes 3 a 6, 11 y 13), con el token del usuario |
| Purchase | Compras del período (7 y 8) y compras por producto (12) |
| Inventory | Evolución de existencias por sucursal y consolidada (9 y 10) |
| Commercial Relationship, Product Catalog | Códigos, nombres, presentaciones y unidades base de los productos |

## Cobertura

| Verificación | Resultado |
|---|---|
| Operaciones en el OpenAPI desplegado | 10 (de la 11 a la 13 aún no están desplegadas en esta URL) |
| Operaciones documentadas | 13 |
| Permisos contrastados con el código | Sí (`api/reports.py`) |
| Esquemas contrastados | Sí (OpenAPI desplegado generado desde los modelos del servicio) |
| Pendiente | Contenido exacto de `criteria`; valores de `status`/`receipt_status` en compras (se documentan en la ficha de Purchase) |
