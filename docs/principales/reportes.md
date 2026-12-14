# 6.9 Reportes

> **Autor:** pipicano25 Anderson Daniel Pipicano Ruiz

[← API principales](README.md) · [← Índice](../index.md)

Información de negocio consolidada para dueños, gerentes y encargados: qué se vende más, cuánto vende cada sucursal, qué se compró en el período y cómo evolucionaron las existencias. Todos los reportes son de solo lectura, se calculan sobre documentos confirmados y se entregan en JSON o, con `format=csv`, como archivo CSV descargable.

Servicio implicado: [Business Reporting](../servicios/business-reporting.md). Business Reporting no guarda datos propios: en cada solicitud verifica la membresía y las sucursales en Operational Context, pide **una** agregación ya calculada al servicio dueño de la información (Sales, Purchase o Inventory) y completa códigos, nombres y unidades base con Commercial Relationship y Product Catalog. Esas agregaciones se piden con el token del usuario, por eso cada reporte exige dos permisos: el del reporte y el de lectura del servicio dueño. El frontend consume solo los reportes de esta sección.

| # | API | Método y URL | Permiso | Referencia técnica |
|---|---|---|---|---|
| 1 | Productos más vendidos de la empresa | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/top-selling-products` | `perm:business-reporting:top_selling_products:read` **y** `perm:sales:sales:read` | [BR 3](../servicios/business-reporting.md#3-get-companiescompany_idreportstop-selling-products) |
| 2 | Productos más vendidos de una sucursal | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/top-selling-products` | `perm:business-reporting:top_selling_products:read` **y** `perm:sales:sales:read` | [BR 4](../servicios/business-reporting.md#4-get-companiescompany_idbranchesbranch_idreportstop-selling-products) |
| 3 | Ventas por sucursal (comparativo) | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-branch` | `perm:business-reporting:sales_by_branch:read` **y** `perm:sales:sales:read` | [BR 5](../servicios/business-reporting.md#5-get-companiescompany_idreportssales-by-branch) |
| 4 | Ventas de una sucursal | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/sales-by-branch` | `perm:business-reporting:sales_by_branch:read` **y** `perm:sales:sales:read` | [BR 6](../servicios/business-reporting.md#6-get-companiescompany_idbranchesbranch_idreportssales-by-branch) |
| 5 | Compras del período de la empresa | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/purchases` | `perm:business-reporting:purchases:read` **y** `perm:purchase:purchases:read` | [BR 7](../servicios/business-reporting.md#7-get-companiescompany_idreportspurchases) |
| 6 | Compras del período de una sucursal | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/purchases` | `perm:business-reporting:purchases:read` **y** `perm:purchase:purchases:read` | [BR 8](../servicios/business-reporting.md#8-get-companiescompany_idbranchesbranch_idreportspurchases) |
| 7 | Evolución de existencias consolidada de la empresa | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/stock-evolution` | `perm:business-reporting:stock_evolution:read` **y** `perm:inventory:stock_evolution:read` | [BR 9](../servicios/business-reporting.md#9-get-companiescompany_idreportsstock-evolution) |
| 8 | Evolución de existencias de una sucursal | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/stock-evolution` | `perm:business-reporting:stock_evolution:read` **y** `perm:inventory:stock_evolution:read` | [BR 10](../servicios/business-reporting.md#10-get-companiescompany_idbranchesbranch_idreportsstock-evolution) |
| 9 | Ventas mes a mes | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-month` | `perm:business-reporting:top_selling_products:read` **y** `perm:sales:sales:read` | [BR 11](../servicios/business-reporting.md#11-get-companiescompany_idreportssales-by-month) |
| 10 | Compras mes a mes | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/purchases-by-month` | `perm:business-reporting:purchases:read` **y** `perm:purchase:purchases:read` | [BR 12](../servicios/business-reporting.md#12-get-companiescompany_idreportspurchases-by-month) |
| 11 | Ventas por empleado mes a mes | `GET https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-employee` | `perm:business-reporting:sales_by_employee:read` **y** `perm:sales:sales:read` | [BR 13](../servicios/business-reporting.md#13-get-companiescompany_idreportssales-by-employee) |

Operaciones relacionadas que no se consideran principales: las comprobaciones de salud del servicio (BR 1 y 2, sin token) y las agregaciones internas de Sales (`sales-aggregates/by-product`, `by-branch`, `by-seller`), Purchase (`purchase-reports/period`, `purchase-aggregates/by-product`) e Inventory (`stock-evolution`), que son las fuentes de estos reportes y no se consumen desde el frontend. Las consultas operativas de inventario (existencias actuales, productos bajo el mínimo, indicadores del tablero) son de Product Inventory Query y están en [Inventario](inventario.md); completan la vista gerencial pero no son reportes de Business Reporting.

Orden habitual: el usuario elige la empresa y, opcionalmente, la sucursal en el contexto operativo ([API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario)), fija el período y llama al reporte de la empresa ([API 1](#1-productos-más-vendidos-de-la-empresa), [3](#3-ventas-por-sucursal-comparativo), [5](#5-compras-del-período-de-la-empresa) o [7](#7-evolución-de-existencias-consolidada-de-la-empresa)) o al de una sola sucursal ([API 2](#2-productos-más-vendidos-de-una-sucursal), [4](#4-ventas-de-una-sucursal), [6](#6-compras-del-período-de-una-sucursal) u [8](#8-evolución-de-existencias-de-una-sucursal)); para exportar repite la misma llamada con `format=csv`. Para ver la evolución de un año mes por mes, [API 9](#9-ventas-mes-a-mes) (ventas) o [10](#10-compras-mes-a-mes) (compras); para el desempeño de cada vendedor, [API 11](#11-ventas-por-empleado-mes-a-mes) (solo administración).

Convenciones de todo el módulo:

- `TU_ACCESS_TOKEN` es el Access Token de [Acceso y contexto operativo](acceso-y-contexto-operativo.md); los UUID son ficticios.
- **Período.** `date_from` y `date_to` son obligatorios, en formato `AAAA-MM-DD`, ambos incluidos. Verificado en el código: `date_to` no puede ser anterior a `date_from` (`422`, código `INVALID_DATE_RANGE`), el período no puede superar 1 096 días (`PERIOD_TOO_LONG`) y `date_to` no puede ser posterior a «hoy» calculado en la zona horaria de la empresa (`DATE_IN_FUTURE`). Las ventas y compras se filtran por su fecha de operación (`operation_date`); las existencias por el instante del movimiento (`created_at`), contando los días en la zona horaria de la sucursal o de la empresa.
- **Parámetros estrictos.** Los parámetros de consulta se validan con modelo estricto: un parámetro desconocido, un valor fuera de rango o un formato inválido responde `422 BUSINESS_REPORTING.VALIDATION_ERROR` con `errors[]` (`field`, `message`, `code`: `REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD` o los códigos de período anteriores). En las rutas por sucursal no se admite `branch_id` por consulta (`422`).
- **Exportar a CSV.** Todos los reportes aceptan `format=csv` (por defecto `json`). La respuesta es `200` con `Content-Type: text/csv; charset=utf-8` y `Content-Disposition: attachment; filename="<reporte>-<company_id>-<date_from>-<date_to>.csv"` (las rutas por sucursal añaden `-<branch_id>` al nombre del reporte). Separador coma, misma información que el JSON, con filas `TOTAL` al final cuando el JSON trae `totals`. `bom=true` (por defecto) antepone la marca de orden de bytes para que Excel abra el archivo en UTF-8; `bom=false` la omite. En compras y existencias el CSV incluye **todas las páginas** (ignora `page` y `page_size`), hasta 50 000 filas; si el reporte tiene más, `422` con código `CSV_TOO_LARGE`. Ejemplo:

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19&format=csv&bom=true' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -o ventas-por-sucursal.csv
```

- **Cabecera común de la respuesta JSON.** Todos los reportes traen `report` (nombre), `company_id`, `date_from`, `date_to`, `generated_at` (fecha y hora de generación, UTC) y `criteria` (objeto con los criterios aplicados, verificado en el código para cada reporte). Las rutas de empresa añaden `branch_ids[]` (vacío cuando no se filtró por sucursal y el reporte abarca toda la empresa; en el reporte 7 siempre trae las sucursales consolidadas); las rutas por sucursal añaden `branch_id`, `branch_code` y `branch_name`.
- **Números como texto.** Cantidades con 4 decimales (`"1200.0000"`), importes con 2 (`"960000.00"`) y porcentajes con 4; siempre cadenas, nunca números flotantes. Los importes se agrupan por moneda (`currency_code`); nunca se suman monedas distintas.
- **Alcance.** El usuario necesita membresía `ACTIVE` en la empresa; si no la tiene, la empresa no existe o una sucursal no es de la empresa, la respuesta es `404 BUSINESS_REPORTING.NOT_FOUND` («La empresa o la sucursal no existe o no tiene acceso.»), sin distinguir el caso. **No se exige** que el usuario tenga asignada la sucursal: con membresía y permisos puede consultar cualquier sucursal de la empresa. Sin `branch_id`, las rutas de empresa abarcan todas las sucursales `ACTIVE` (compras y existencias incluyen también las inactivas, que conservan datos); con `branch_id` (repetible, máximo 100), solo esas, aunque estén inactivas.
- Errores comunes a todas las API de este módulo (no se repiten en cada tabla): `401` con `{"detail": "Se requiere un token de acceso Bearer"}` u otro `detail` cuando el token falta, venció o no es válido (renovar una vez y reintentar; si falla, volver al login); `401 BUSINESS_REPORTING.UNAUTHENTICATED` en Problem Details si el token venció mientras el servicio dueño lo evaluaba (mismo tratamiento); `403 BUSINESS_REPORTING.FORBIDDEN` cuando falta el permiso del reporte **o** el permiso de lectura del servicio dueño (el `detail` nunca dice cuál: mostrar que faltan permisos y el `trace_id`); `503 BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` («Una dependencia del servicio no está disponible. Intente de nuevo más tarde.») cuando un servicio no respondió a tiempo (10 s para JSON, 120 s para CSV), respondió algo inesperado o falló la verificación de integridad de los datos; nunca se entrega un reporte parcial. Los demás errores llegan en Problem Details (`application/problem+json`) con `code` `BUSINESS_REPORTING.…` y `trace_id`; ver la [guía de errores](../guias/errores.md).

---

## 1. Productos más vendidos de la empresa

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/top-selling-products`
**Permiso requerido:** `perm:business-reporting:top_selling_products:read` **y** `perm:sales:sales:read` (Sales lo evalúa al entregar la agregación; sin él la respuesta es `403`)

### ¿Qué hace esta API?

Devuelve el ranking de los productos más vendidos de la empresa en el período, por cantidad vendida en unidad base (por defecto) o por importe, con el número de ventas de cada producto y, si se pide, el desglose por presentación. Sirve para decidir compras, promociones y espacio en estantería.

Efectos verificados en el código: cada producto trae siempre su desglose por presentación; con `category_name` solo entran los productos vendidos de las categorías en cuyo nombre ese texto empieza una palabra o de sus subcategorías (las categorías de cada producto se guardan 10 minutos). Solo cuenta ventas `CONFIRMED` por `operation_date` (las anuladas se excluyen); Sales ordena y limita el ranking y Business Reporting completa con Product Catalog la unidad base, la marca, el código de barras y las categorías de cada producto, y con Operational Context el nombre de cada sucursal. Nunca suma cantidades de productos distintos: si los productos del ranking tienen unidades base diferentes, `mixed_base_units` es `true` y conviene comparar por `amount`. Sin `branch_id` abarca todas las sucursales `ACTIVE` de la empresa; con `branch_id` (repetible) solo esas. Si Sales devuelve un producto que Commercial Relationship no reconoce como de la empresa, el reporte no se entrega (`503`).

Antes necesita: `company_id` con membresía `ACTIVE` y el período. Opcionalmente los `branch_id` a comparar.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/top-selling-products?date_from=2026-10-01&date_to=2026-10-19&rank_by=amount&limit=10&category_name=Medicamento&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `rank_by` | `quantity` \| `amount` | No; por defecto `quantity` | Criterio del ranking: cantidad en unidad base o importe vendido | Uno de: `quantity` (por defecto), `amount`; p. ej. `amount` | `&rank_by=amount` | Interfaz |
| `limit` | integer 1–100 | No; por defecto `20` | Número máximo de productos del ranking | Entero de `1` a `100`; p. ej. `10` | `&limit=10` | Interfaz |
| `category_name` | string (1–120) | No | Inicio de palabra: solo los productos de las categorías en cuyo nombre ese texto empieza una palabra y de sus subcategorías; no distingue tildes ni mayúsculas (`tos` no encuentra «Alimentos») | Inicio de una palabra del nombre de una categoría; p. ej. `medic` (Medicamento, Dispositivo médico…) o `cosmetico` | `&category_name=Medicamento` | Selector de categorías de la interfaz |
| `include_presentations` | boolean | No | **Obsoleto**: se acepta pero se ignora; `presentations[]` viene siempre | `true` o `false` (sin efecto) | No enviarlo | — |
| `include_branches` | boolean | No (`true`) | Desglose de cada producto por sucursal en `branches[]` | `false` para quitarlo | `&include_branches=false` | Interruptor «Ver por sucursal» |
| `include_employees` | boolean | No (`true`) | Desglose de cada producto por empleado en `employees[]` | `false` para quitarlo | `&include_employees=false` | Interruptor «Ver por empleado» |
| `branch_id` | UUID, repetible (≤ 100) | No | Limita el reporte a esas sucursales; sin él, todas las `ACTIVE` de la empresa | UUID de una sucursal de la empresa, repetido por cada sucursal; p. ej. `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7` (una vez por sucursal: `&branch_id=…&branch_id=…`) | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `csv` | `&format=csv` | Interfaz (botón de exportar) |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: antepone la marca de orden de bytes UTF-8 | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/top-selling-products?date_from=2026-10-01&date_to=2026-10-19&rank_by=amount&limit=10&category_name=Medicamento&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7`

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`TopProductsOut`):

```json
{
  "report": "top-selling-products",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "sales_status": "CONFIRMED",
    "date_basis": "operation_date",
    "rank_by": "amount"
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
      "quantity_base": "1200.0000",
      "currency_code": "COP",
      "amount": "960000.00",
      "sales_count": 85,
      "presentations": [
        {
          "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
          "code": "PRD-0001-U",
          "name": "Unidad",
          "quantity": "1200.0000",
          "quantity_base": "1200.0000",
          "amount": "960000.00",
          "sales_count": 85,
          "branches": [
            {
              "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
              "branch_code": "PPAL",
              "branch_name": "Sede principal",
              "quantity": "1200.0000",
              "quantity_base": "1200.0000",
              "amount": "960000.00",
              "sales_count": 85,
              "share_percentage": "100.0000",
              "employees": [
                {
                  "application_user_id": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
                  "name": "Ana Pérez",
                  "document": "1010101010",
                  "quantity": "700.0000",
                  "quantity_base": "700.0000",
                  "amount": "560000.00",
                  "sales_count": 50
                }
              ]
            }
          ]
        }
      ],
      "brand_name": "Genfar",
      "barcode": "7702605100018",
      "categories": [
        {
          "id": "0a1a164d-b834-4ea1-8413-d5b6fc5b5ef3",
          "code": "MEDICAMENTO-VENTA-LIBRE",
          "name": "Medicamento de venta libre",
          "is_primary": true
        },
        {
          "id": "6b3d2a1c-9e8f-4a7b-8c6d-5e4f3a2b1c0d",
          "code": "NEC-DOLOR-Y-FIEBRE",
          "name": "Dolor y fiebre",
          "is_primary": false
        }
      ],
      "share_percentage": "22.0690",
      "average_unit_price": "800.00",
      "first_sale_date": "2026-10-01",
      "last_sale_date": "2026-10-19",
      "customers_count": 64,
      "returned_quantity_base": "12.0000",
      "branches": [
        {
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "branch_code": "PPAL",
          "branch_name": "Sede principal",
          "quantity_base": "1200.0000",
          "amount": "960000.00",
          "sales_count": 85,
          "share_percentage": "100.0000"
        }
      ],
      "employees": [
        {
          "application_user_id": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
          "name": "Ana Pérez",
          "document": "1010101010",
          "quantity_base": "700.0000",
          "amount": "560000.00",
          "sales_count": 50
        }
      ]
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "amount": "4350000.00",
      "sales_count": 310
    }
  ]
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `report`, `company_id`, `date_from`, `date_to`, `generated_at` | — | Cabecera común: nombre del reporte, empresa, período aplicado y momento de generación (UTC) |
| `criteria` | objeto | Criterios aplicados: `sales_status` `CONFIRMED`, `date_basis` `operation_date` y el `rank_by` usado |
| `branch_ids` | UUID[] | Sucursales filtradas; `[]` cuando el reporte abarca toda la empresa |
| `mixed_base_units` | boolean | `true` si el ranking mezcla productos con unidades base distintas: mostrar un aviso y preferir la comparación por `amount` |
| `items[].rank` | integer | Posición en el ranking, desde 1 |
| `items[].company_product_id`, `product_code`, `product_name` | UUID, string, string | Producto de la empresa; el `id` sirve para abrirlo en [Productos y precios](productos-y-precios.md) o filtrar la [API 7](#7-evolución-de-existencias-consolidada-de-la-empresa) · guía [company_product_id](../parametros/company-product-id.md) |
| `items[].base_unit` | objeto \| null | Unidad base (`id`, `code`, `name`) en la que está `quantity_base`; `null` si Product Catalog no la informa |
| `items[].quantity_base` | string (4 decimales) | Cantidad vendida en unidad base |
| `items[].currency_code`, `amount` | string, string (2 decimales) | Moneda e importe vendido del producto |
| `items[].sales_count` | integer | Número de ventas confirmadas que incluyeron el producto |
| `items[].presentations[]` | array | Siempre: por presentación, `company_product_presentation_id`, `code`, `name`, `quantity` (en la unidad de la presentación), `quantity_base` y `amount`; los tres primeros pueden ser `null` si la venta no guardó la presentación |
| `items[].presentations[].branches[]` | array \| null | Lo vendido de **esa presentación** en cada sucursal: `branch_code`, `branch_name`, `quantity` (en la unidad de la presentación: cuántas cajas, unidades…), `quantity_base`, `amount`, `sales_count` y `share_percentage` sobre el importe de la presentación; `null` con `include_branches=false` |
| `items[].presentations[].branches[].employees[]` | array \| null | Quién vendió **esa presentación en esa sede**: `name`, `document`, `quantity` (en la unidad de la presentación), `quantity_base`, `amount`, `sales_count`; `null` con `include_employees=false` |
| `items[].presentations[].sales_count` | integer | Ventas confirmadas que incluyeron esa presentación |
| `items[].brand_name`, `barcode` | string \| null | Marca y código de barras principal del producto en el catálogo |
| `items[].categories[]` | array | Todas las categorías del producto (`id`, `code`, `name`, `is_primary`), la principal primero; incluye las de «Grupo terapéutico» y «Necesidad». Sirve para agrupar o filtrar en pantalla |
| `items[].share_percentage` | string (4 decimales) | Participación del producto: su `amount` ÷ `totals.amount` de su moneda × 100 |
| `items[].average_unit_price` | string (2 decimales) \| null | Precio promedio por unidad base: `amount` ÷ `quantity_base`; `null` si la cantidad neta es 0 |
| `items[].first_sale_date`, `last_sale_date` | date \| null | Primera y última venta del producto en el período |
| `items[].customers_count` | integer \| null | Clientes distintos que lo compraron en el período |
| `items[].returned_quantity_base` | string (4 decimales) \| null | Unidades base devueltas en el período (ya descontadas de `quantity_base`) |
| `items[].branches[]` | array \| null | Por sucursal (`branch_id`, `branch_code`, `branch_name`, `quantity_base`, `amount`, `sales_count`, `share_percentage` sobre el importe del producto), de mayor a menor importe; `null` con `include_branches=false` |
| `items[].employees[]` | array \| null | Por empleado (`application_user_id`, `name`, `document`, `quantity_base`, `amount`, `sales_count`), de más a menos ventas; `null` con `include_employees=false` |
| `totals[]` | array | Por moneda: `amount` total vendido y `sales_count` de **todas** las ventas del período en el alcance, no solo de los productos listados ; con `category_name`, el importe de los productos de esa categoría y las ventas que tienen alguno |
| `criteria.category_name` | string | Solo si se pidió `category_name`: el nombre tal como se envió |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o algún `branch_id` no es de la empresa | Volver a leer el contexto operativo; no distinguir entre «no existe» y «sin acceso» |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`errors[].code` `INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | `date_to` anterior a `date_from`, período mayor de 1 096 días o `date_to` posterior a hoy en la zona horaria de la empresa | Corregir el período y mostrar `errors[].message` junto al selector de fechas |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Falta `date_from` o `date_to`, fecha mal formada, `rank_by` fuera de la enumeración, `limit` fuera de 1–100, más de 100 `branch_id`, UUID inválido o parámetro desconocido | Corregir la solicitud |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_TIMEZONE`) | La zona horaria configurada en la empresa no es válida | Informar al administrador de la empresa |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta `perm:business-reporting:top_selling_products:read` o `perm:sales:sales:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context, Sales, Commercial Relationship o Product Catalog no respondieron a tiempo o devolvieron datos incoherentes | Reintentar más tarde; no hay reporte parcial |

Ejemplo de `422` por período:

```json
{
  "type": "https://sio/errors/business-reporting/validation-error",
  "title": "Solicitud inválida",
  "status": 422,
  "detail": "La solicitud contiene parámetros inválidos.",
  "instance": "/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/top-selling-products",
  "code": "BUSINESS_REPORTING.VALIDATION_ERROR",
  "trace_id": "9f8e7d6c5b4a39281716151413121110",
  "errors": [
    {
      "field": "date_to",
      "message": "El período no puede superar 1096 días.",
      "code": "PERIOD_TOO_LONG"
    }
  ]
}
```

Ejemplo de `404`:

```json
{
  "type": "https://sio/errors/business-reporting/not-found",
  "title": "Recurso no encontrado",
  "status": 404,
  "detail": "La empresa o la sucursal no existe o no tiene acceso.",
  "instance": "/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/top-selling-products",
  "code": "BUSINESS_REPORTING.NOT_FOUND",
  "trace_id": "9f8e7d6c5b4a39281716151413121110"
}
```

## 2. Productos más vendidos de una sucursal

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/top-selling-products`
**Permiso requerido:** `perm:business-reporting:top_selling_products:read` **y** `perm:sales:sales:read`

### ¿Qué hace esta API?

Mismo ranking que la [API 1](#1-productos-más-vendidos-de-la-empresa), restringido a la sucursal de la ruta. Es la variante para el supervisor de una sucursal o para la pantalla de una sucursal concreta; equivale a la API 1 con un único `branch_id`, pero aquí la sucursal va en la ruta y no se admite `branch_id` por consulta.

Efectos verificados en el código: la sucursal debe pertenecer a la empresa (si no, `404`); puede estar inactiva. Solo ventas `CONFIRMED` por `operation_date`. El CSV se llama `top-selling-products-<branch_id>-<company_id>-<date_from>-<date_to>.csv`.

Antes necesita: `company_id`, el `branch_id` de la sucursal y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/top-selling-products?date_from=2026-10-01&date_to=2026-10-19&rank_by=quantity&limit=20' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |
| `branch_id` | UUID | Sí | Sucursal del reporte; debe ser de la empresa | `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `rank_by` | `quantity` \| `amount` | No; por defecto `quantity` | Criterio del ranking | Uno de: `quantity` (por defecto), `amount`; p. ej. `quantity` | `&rank_by=quantity` | Interfaz |
| `limit` | integer 1–100 | No; por defecto `20` | Número máximo de productos | Entero de `1` a `100`; p. ej. `20` | `&limit=20` | Interfaz |
| `category_name` | string (1–120) | No | Inicio de una palabra del nombre de la categoría, con sus subcategorías; sin tildes ni mayúsculas | Inicio de una palabra del nombre; p. ej. `Cosmético` | `&category_name=Cosm%C3%A9tico` | Selector de categorías de la interfaz |
| `include_presentations` | boolean | No | **Obsoleto**: se ignora; `presentations[]` viene siempre | `true` o `false` (sin efecto) | No enviarlo | — |
| `include_branches` | boolean | No (`true`) | Desglose por sucursal en `branches[]` (aquí solo esa sucursal) | `false` para quitarlo | `&include_branches=false` | — |
| `include_employees` | boolean | No (`true`) | Desglose por empleado en `employees[]` | `false` para quitarlo | `&include_employees=false` | Interruptor «Ver por empleado» |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `json` | `&format=json` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/top-selling-products?date_from=2026-10-01&date_to=2026-10-19&rank_by=quantity&limit=20`

No se admite `branch_id` como parámetro de consulta en esta ruta (`422 UNKNOWN_FIELD`).

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`TopProductsOut`), mismo objeto que la [API 1](#1-productos-más-vendidos-de-la-empresa); `branch_ids` trae la sucursal de la ruta:

```json
{
  "report": "top-selling-products",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "sales_status": "CONFIRMED",
    "date_basis": "operation_date",
    "rank_by": "quantity"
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
      "quantity_base": "1200.0000",
      "currency_code": "COP",
      "amount": "960000.00",
      "sales_count": 85,
      "presentations": [
        {
          "company_product_presentation_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
          "code": "UN",
          "name": "Unidad",
          "quantity": "1200.0000",
          "quantity_base": "1200.0000",
          "amount": "960000.00"
        }
      ]
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "amount": "3100000.00",
      "sales_count": 210
    }
  ]
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `branch_ids` | UUID[] | Siempre la sucursal de la ruta |
| `items[].presentations[]` | array | Siempre, como en la API 1 |
| Resto de campos | — | Igual que en la [API 1](#1-productos-más-vendidos-de-la-empresa) |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o la sucursal no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido | Corregir el período |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, `rank_by` o `limit` inválidos, `branch_id` enviado por consulta o parámetro desconocido | Corregir la solicitud |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta el permiso del reporte o `perm:sales:sales:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Alguna dependencia no respondió o devolvió datos incoherentes | Reintentar más tarde |

## 3. Ventas por sucursal (comparativo)

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-branch`
**Permiso requerido:** `perm:business-reporting:sales_by_branch:read` **y** `perm:sales:sales:read`

### ¿Qué hace esta API?

Compara las sucursales de la empresa en el período: número de ventas, total vendido y participación porcentual de cada una, por moneda. Es el reporte del tablero gerencial para ver qué sucursal vende más.

Efectos verificados en el código: solo ventas `CONFIRMED` por `operation_date`. Las sucursales del alcance sin ventas aparecen con `sales_count` `0` y `total_amount` `"0.00"`. `share_percentage` = total de la sucursal ÷ suma de los totales de **las sucursales de la respuesta** en la misma moneda × 100, redondeado a 4 decimales: sin `branch_id` se calcula sobre toda la empresa; con `branch_id` solo sobre las filtradas (una sola sucursal con ventas da `100.0000`). Si una sucursal inactiva tuvo ventas en el período y no se filtró por sucursal, se añade a la respuesta. Las filas se ordenan por moneda y, dentro de cada moneda, de mayor a menor total.

Antes necesita: `company_id` con membresía `ACTIVE` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `branch_id` | UUID, repetible (≤ 100) | No | Compara solo esas sucursales; sin él, todas las `ACTIVE` de la empresa | UUID de una sucursal de la empresa, repetido por cada sucursal; p. ej. `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7` (una vez por sucursal) | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `csv` | `&format=csv` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |
| `include_products` | boolean | No; por defecto `false` | Añade a cada sucursal sus productos más vendidos, con presentaciones | Booleano; p. ej. `true` | `&include_products=true` | Interfaz |
| `products_rank_by` | `quantity` \| `amount` | No; por defecto `amount` | Orden de los productos: cantidad en unidad base o importe | Uno de: `quantity`, `amount` | `&products_rank_by=quantity` | Interfaz |
| `products_limit` | integer | No; por defecto `20` | Máximo de productos por sucursal | De `1` a `100`; p. ej. `50` | `&products_limit=50` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19`

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`SalesByBranchOut`):

```json
{
  "report": "sales-by-branch",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "sales_status": "CONFIRMED",
    "date_basis": "operation_date"
  },
  "branch_ids": [],
  "items": [
    {
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "SUC-001",
      "branch_name": "Sucursal Centro",
      "currency_code": "COP",
      "sales_count": 210,
      "total_amount": "3100000.00",
      "share_percentage": "71.2644"
    },
    {
      "branch_id": "9b2f5c1d-3e4a-4f6b-8c7d-2a1b3c4d5e6f",
      "branch_code": "SUC-002",
      "branch_name": "Sucursal Norte",
      "currency_code": "COP",
      "sales_count": 100,
      "total_amount": "1250000.00",
      "share_percentage": "28.7356"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "sales_count": 310,
      "total_amount": "4350000.00"
    }
  ]
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `criteria` | objeto | `sales_status` `CONFIRMED` y `date_basis` `operation_date` |
| `branch_ids` | UUID[] | `[]` cuando abarca toda la empresa; las filtradas cuando se envió `branch_id` |
| `items[].branch_id`, `branch_code`, `branch_name` | UUID, string, string | Sucursal (nombre y código tomados de Operational Context) |
| `items[].currency_code` | string | Moneda de la fila; una sucursal con ventas en dos monedas aparece dos veces |
| `items[].sales_count` | integer | Ventas confirmadas de la sucursal en esa moneda |
| `items[].total_amount` | string (2 decimales) | Total vendido |
| `items[].share_percentage` | string (4 decimales) | Participación sobre la suma de las sucursales de la respuesta en esa moneda; `"0.0000"` si nadie vendió |
| `totals[]` | array | Por moneda: `sales_count` y `total_amount` de todas las sucursales de la respuesta |
| `items[].products[]` | array | Solo con `include_products=true`: productos más vendidos de la sucursal con `rank`, `product_code`, `product_name`, `base_unit`, `quantity_base` (unidad base), `amount`, `sales_count` y `presentations[]` (`code`, `name`, `quantity`, `quantity_base`, `amount`); `[]` si la sucursal no vendió |
| `items[].other_products_amount` | string (2 decimales) | Solo con `include_products=true`: importe de los productos que quedaron fuera de `products_limit`; `"0.00"` si están todos |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o algún `branch_id` no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido | Corregir el período |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, más de 100 `branch_id`, UUID inválido o parámetro desconocido | Corregir la solicitud |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta `perm:business-reporting:sales_by_branch:read` o `perm:sales:sales:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context o Sales no respondieron, o Sales devolvió ventas de una sucursal que no es de la empresa | Reintentar más tarde |

## 4. Ventas de una sucursal

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/sales-by-branch`
**Permiso requerido:** `perm:business-reporting:sales_by_branch:read` **y** `perm:sales:sales:read`

### ¿Qué hace esta API?

Devuelve el número de ventas y el total vendido **solo** de la sucursal de la ruta, por moneda, también cuando no hubo ventas. No trae `share_percentage`: con una sola sucursal no hay comparación (la participación entre sucursales está en la [API 3](#3-ventas-por-sucursal-comparativo)). Es el resumen de ventas de la pantalla de una sucursal.

Efectos verificados en el código: la sucursal debe ser de la empresa (`404` si no); solo ventas `CONFIRMED` por `operation_date`; si la sucursal no tuvo ventas en la moneda por defecto de la empresa, la fila aparece con ceros. El CSV no incluye fila de totales.

Antes necesita: `company_id`, `branch_id` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |
| `branch_id` | UUID | Sí | Sucursal del reporte; debe ser de la empresa | `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `json` | `&format=json` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/sales-by-branch?date_from=2026-10-01&date_to=2026-10-19`

No se admite `branch_id` como parámetro de consulta en esta ruta (`422 UNKNOWN_FIELD`).

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`BranchSalesReportOut`):

```json
{
  "report": "sales-by-branch",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "sales_status": "CONFIRMED",
    "date_basis": "operation_date"
  },
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "SUC-001",
  "branch_name": "Sucursal Centro",
  "items": [
    {
      "currency_code": "COP",
      "sales_count": 210,
      "total_amount": "3100000.00"
    }
  ]
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `branch_id`, `branch_code`, `branch_name` | UUID, string, string | Sucursal de la ruta |
| `items[].currency_code` | string | Moneda; una fila por moneda con ventas (al menos la moneda por defecto de la empresa) |
| `items[].sales_count`, `total_amount` | integer, string (2 decimales) | Ventas confirmadas y total vendido en esa moneda |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o la sucursal no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido | Corregir el período |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, `branch_id` enviado por consulta o parámetro desconocido | Corregir la solicitud |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta el permiso del reporte o `perm:sales:sales:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context o Sales no respondieron | Reintentar más tarde |

## 5. Compras del período de la empresa

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/purchases`
**Permiso requerido:** `perm:business-reporting:purchases:read` **y** `perm:purchase:purchases:read` (Purchase lo evalúa al entregar el listado)

### ¿Qué hace esta API?

Lista, una fila por compra, las compras no borrador de la empresa en el período, clasificadas en tres categorías: `RECEIVED` (confirmada y recibida: la mercancía ya entró al inventario), `PENDING_RECEIPT` (confirmada pero sin recibir: comprometida, no es mercancía recibida) y `CANCELLED` (anulada). Incluye totales por categoría y el total efectivo. Sirve para el seguimiento de proveedores y de la mercancía pendiente de llegar.

Efectos verificados en el código: filtra por `operation_date`; sin `branch_id` abarca todas las sucursales de la empresa, **también las inactivas** (sus compras siguen siendo de la empresa); `totals[]` es del período completo por moneda, no de la página: `effective_total` = recibidas + pendientes; las anuladas se informan y nunca suman. Los valores de `status` y `receipt_status` son los de [Compras](compras.md): `status` `CONFIRMED` o `CANCELLED` y `receipt_status` `PENDING` o `RECEIVED`. `received_at` es informativa. La paginación la hace Purchase; con `format=csv` se descargan todas las páginas (máximo 50 000 filas).

Antes necesita: `company_id` con membresía `ACTIVE` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/purchases?date_from=2026-10-01&date_to=2026-10-19&category=RECEIVED&category=PENDING_RECEIPT&page=1&page_size=50' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `category` | enumeración, repetible (≤ 3) | No; por defecto las tres | Categorías a incluir | Uno o varios de: `RECEIVED`, `PENDING_RECEIPT`, `CANCELLED`; p. ej. `RECEIVED` | `&category=RECEIVED` (una vez por categoría: `&category=RECEIVED&category=PENDING_RECEIPT`) | Interfaz (casillas de categoría) |
| `page` | integer ≥ 1 | No; por defecto `1` | Página (se ignora con `csv`) | Entero desde `1`; p. ej. `1` | `&page=1` | Interfaz |
| `page_size` | integer 1–100 | No; por defecto `50` | Compras por página (se ignora con `csv`) | Entero de `1` a `100`; p. ej. `50` | `&page_size=50` | Interfaz |
| `branch_id` | UUID, repetible (≤ 100) | No | Solo compras de esas sucursales; sin él, todas las de la empresa, activas e inactivas | UUID de una sucursal de la empresa, repetido por cada sucursal; p. ej. `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7` (una vez por sucursal) | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `csv` | `&format=csv` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/purchases?date_from=2026-10-01&date_to=2026-10-19&category=RECEIVED&category=PENDING_RECEIPT&page=1&page_size=50`

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`PurchasesOut`, paginada):

```json
{
  "report": "purchases",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "date_basis": "operation_date",
    "categories": ["RECEIVED", "PENDING_RECEIPT"]
  },
  "branch_ids": [],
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
    },
    {
      "purchase_id": "5b6c7d8e-9f0a-4b1c-8d2e-3f4a5b6c7d8e",
      "operation_date": "2026-10-15",
      "received_at": null,
      "branch_id": "9b2f5c1d-3e4a-4f6b-8c7d-2a1b3c4d5e6f",
      "branch_name": "Sucursal Norte",
      "supplier_name": "Distribuidora Ejemplo S.A.S.",
      "supplier_identification": "900123456-8",
      "number": "C-000052",
      "supplier_document_number": "FV-9020",
      "status": "CONFIRMED",
      "category": "PENDING_RECEIPT",
      "receipt_status": "PENDING",
      "currency_code": "COP",
      "total": "1550000.00"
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
  "total_records": 14,
  "total_pages": 1
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `criteria` | objeto | `date_basis` `operation_date` y `categories` aplicadas (las tres si no se filtró) |
| `branch_ids` | UUID[] | `[]` cuando abarca toda la empresa |
| `items[].purchase_id` | UUID | Compra; con él se abre el detalle en [Compras](compras.md) · guía [purchase_id](../parametros/purchase-id.md) |
| `items[].operation_date`, `received_at` | date, date-time \| null | Fecha de operación (la que filtra el período) y momento de la recepción; `null` si no se ha recibido |
| `items[].branch_id`, `branch_name` | UUID, string | Sucursal de la compra |
| `items[].supplier_name`, `supplier_identification` | string | Proveedor tal como quedó congelado en la compra |
| `items[].number`, `supplier_document_number` | string \| null | Número interno asignado al confirmar y número del documento del proveedor |
| `items[].status`, `receipt_status` | string, string \| null | Estado de la compra (`CONFIRMED`, `CANCELLED`) y de la recepción (`PENDING`, `RECEIVED`) según Purchase |
| `items[].category` | `RECEIVED` \| `PENDING_RECEIPT` \| `CANCELLED` | Categoría del reporte; es la que debe usarse para agrupar en pantalla |
| `items[].currency_code`, `total` | string, string (2 decimales) | Moneda y total de la compra |
| `totals[]` | array | Por moneda y para **todo el período** (no la página): conteo y total de recibidas, pendientes y anuladas, y `effective_total` = recibidas + pendientes |
| `page`, `page_size`, `total_records`, `total_pages` | integer | Paginación; `total_records` cuenta las compras de las categorías pedidas |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o algún `branch_id` no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido | Corregir el período |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, `category` fuera de la enumeración o repetida más de 3 veces, `page` < 1, `page_size` fuera de 1–100, más de 100 `branch_id` o parámetro desconocido | Corregir la solicitud |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`CSV_TOO_LARGE`) | Con `format=csv`, el reporte supera 50 000 filas | Acotar el período o filtrar por sucursal o categoría |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta `perm:business-reporting:purchases:read` o `perm:purchase:purchases:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context o Purchase no respondieron, o Purchase devolvió una compra de una sucursal fuera del alcance o una categoría desconocida | Reintentar más tarde |

Ejemplo de `422` por CSV demasiado grande:

```json
{
  "type": "https://sio/errors/business-reporting/validation-error",
  "title": "Solicitud inválida",
  "status": 422,
  "detail": "El reporte supera el máximo de filas del CSV.",
  "instance": "/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/purchases",
  "code": "BUSINESS_REPORTING.VALIDATION_ERROR",
  "trace_id": "9f8e7d6c5b4a39281716151413121110",
  "errors": [
    {
      "field": "format",
      "message": "El CSV admite como máximo 50000 filas; reduzca el período o use los filtros.",
      "code": "CSV_TOO_LARGE"
    }
  ]
}
```

## 6. Compras del período de una sucursal

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/purchases`
**Permiso requerido:** `perm:business-reporting:purchases:read` **y** `perm:purchase:purchases:read`

### ¿Qué hace esta API?

Mismo listado de compras que la [API 5](#5-compras-del-período-de-la-empresa), restringido a la sucursal de la ruta; `totals[]` es de esa sucursal. Equivale a la API 5 con un único `branch_id`, pero aquí la sucursal va en la ruta y no se admite `branch_id` por consulta.

Efectos verificados en el código: la sucursal debe ser de la empresa (`404` si no); puede estar inactiva. Mismas categorías, paginación y reglas de CSV que la API 5; el archivo se llama `purchases-<branch_id>-<company_id>-<date_from>-<date_to>.csv`.

Antes necesita: `company_id`, `branch_id` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/purchases?date_from=2026-10-01&date_to=2026-10-19&category=PENDING_RECEIPT&page=1&page_size=50' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |
| `branch_id` | UUID | Sí | Sucursal del reporte; debe ser de la empresa | `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `category` | enumeración, repetible (≤ 3) | No; por defecto las tres | Categorías a incluir | Uno o varios de: `RECEIVED`, `PENDING_RECEIPT`, `CANCELLED`; p. ej. `PENDING_RECEIPT` | `&category=PENDING_RECEIPT` (una vez por categoría) | Interfaz |
| `page` | integer ≥ 1 | No; por defecto `1` | Página (se ignora con `csv`) | Entero desde `1`; p. ej. `1` | `&page=1` | Interfaz |
| `page_size` | integer 1–100 | No; por defecto `50` | Compras por página (se ignora con `csv`) | Entero de `1` a `100`; p. ej. `50` | `&page_size=50` | Interfaz |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `json` | `&format=json` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/purchases?date_from=2026-10-01&date_to=2026-10-19&category=PENDING_RECEIPT&page=1&page_size=50`

No se admite `branch_id` como parámetro de consulta en esta ruta (`422 UNKNOWN_FIELD`).

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`PurchasesOut`), mismo objeto que la [API 5](#5-compras-del-período-de-la-empresa); `branch_ids` trae la sucursal de la ruta y `totals[]` es de esa sucursal:

```json
{
  "report": "purchases",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "date_basis": "operation_date",
    "categories": ["PENDING_RECEIPT"]
  },
  "branch_ids": ["7c9e6679-7425-40de-944b-e07fc1f90ae7"],
  "items": [
    {
      "purchase_id": "6c7d8e9f-0a1b-4c2d-9e3f-4a5b6c7d8e9f",
      "operation_date": "2026-10-18",
      "received_at": null,
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_name": "Sucursal Centro",
      "supplier_name": "Distribuidora Ejemplo S.A.S.",
      "supplier_identification": "900123456-8",
      "number": "C-000058",
      "supplier_document_number": null,
      "status": "CONFIRMED",
      "category": "PENDING_RECEIPT",
      "receipt_status": "PENDING",
      "currency_code": "COP",
      "total": "800000.00"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "received_count": 8,
      "received_total": "12400000.00",
      "pending_receipt_count": 1,
      "pending_receipt_total": "800000.00",
      "cancelled_count": 0,
      "cancelled_total": "0.00",
      "effective_total": "13200000.00"
    }
  ],
  "page": 1,
  "page_size": 50,
  "total_records": 1,
  "total_pages": 1
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `branch_ids` | UUID[] | Siempre la sucursal de la ruta |
| `totals[]` | array | Conteos y totales del período completo **de esa sucursal**, por moneda, para todas las categorías (no solo las filtradas) |
| Resto de campos | — | Igual que en la [API 5](#5-compras-del-período-de-la-empresa) |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o la sucursal no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido | Corregir el período |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, `category` inválida, paginación fuera de rango, `branch_id` enviado por consulta o parámetro desconocido | Corregir la solicitud |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`CSV_TOO_LARGE`) | Con `format=csv`, más de 50 000 filas | Acotar el período o filtrar por categoría |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta el permiso del reporte o `perm:purchase:purchases:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context o Purchase no respondieron o devolvieron datos incoherentes | Reintentar más tarde |

## 7. Evolución de existencias consolidada de la empresa

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/stock-evolution`
**Permiso requerido:** `perm:business-reporting:stock_evolution:read` **y** `perm:inventory:stock_evolution:read` (Inventory lo evalúa al entregar la agregación)

### ¿Qué hace esta API?

Muestra, por producto y en su unidad base, cómo se llegó a la existencia final del período sumando todas las sucursales del alcance: existencia inicial, entradas, salidas, reversos de entrada y de salida, ajustes positivos y negativos y existencia final, con el número de movimientos y de sucursales que aportan. Permite explicar el saldo actual de un producto en toda la empresa. **No incluye costos.**

Efectos verificados en el código: sin `branch_id` consolida todas las sucursales de la empresa, **activas e inactivas** (las inactivas pueden conservar existencias); con `branch_id`, esas. Como máximo se consolidan 100 sucursales: si la empresa tiene más y no se filtra, `422` con código `TOO_MANY_BRANCHES`. Los días del período se cuentan en la zona horaria de la empresa (`timezone`), desde la medianoche de `date_from` hasta la medianoche siguiente a `date_to`, sobre el instante del movimiento (`created_at`). La consolidación la calcula Inventory; Business Reporting verifica en cada fila la identidad `closing_quantity = opening_quantity + entries − outputs − entry_reversals + output_reversals + positive_adjustments − negative_adjustments` y que `branch_count` esté entre 1 y el número de sucursales del alcance; si no cuadra, no entrega el reporte (`503`). Cada fila es un producto: nunca se suman productos distintos. Con `format=csv` se descargan todas las páginas (máximo 50 000 filas).

Antes necesita: `company_id` con membresía `ACTIVE` y el período. Opcionalmente los `company_product_id` a seguir.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/stock-evolution?date_from=2026-10-01&date_to=2026-10-19&company_product_id=e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61&page=1&page_size=50' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `company_product_id` | UUID, repetible (≤ 100) | No | Limita el reporte a esos productos de la empresa; sin él, todos los que tuvieron existencias o movimientos | UUID de un producto de la empresa, repetido por cada producto; p. ej. `e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61` | `&company_product_id=e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61` (una vez por producto) | `items[].company_product_id` de la [API 1](#1-productos-más-vendidos-de-la-empresa) (ranking de productos vendidos; errores en §1) o `items[].id` de `GET https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-products` (lista los productos adoptados por la empresa, permiso `perm:commercial-relationship:company_products:read`; qué hace y sus errores en [Productos y precios](productos-y-precios.md) y en la ficha [CR 3](../servicios/commercial-relationship.md#3-get-companiescompany_idcompany-products)) · guía [company_product_id](../parametros/company-product-id.md) |
| `page` | integer ≥ 1 | No; por defecto `1` | Página (se ignora con `csv`) | Entero desde `1`; p. ej. `1` | `&page=1` | Interfaz |
| `page_size` | integer 1–100 | No; por defecto `50` | Productos por página (se ignora con `csv`) | Entero de `1` a `100`; p. ej. `50` | `&page_size=50` | Interfaz |
| `branch_id` | UUID, repetible (≤ 100) | No | Consolida solo esas sucursales; sin él, todas las de la empresa, activas e inactivas | UUID de una sucursal de la empresa, repetido por cada sucursal; p. ej. `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7` (una vez por sucursal) | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `csv` | `&format=csv` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/stock-evolution?date_from=2026-10-01&date_to=2026-10-19&company_product_id=e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61&page=1&page_size=50`

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`CompanyStockEvolutionOut`, paginada):

```json
{
  "report": "stock-evolution",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "date_basis": "created_at",
    "from": "2026-10-01T00:00:00-05:00",
    "to": "2026-10-20T00:00:00-05:00",
    "consolidation": "by_product"
  },
  "branch_ids": ["7c9e6679-7425-40de-944b-e07fc1f90ae7", "9b2f5c1d-3e4a-4f6b-8c7d-2a1b3c4d5e6f"],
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
      "opening_quantity": "500.0000",
      "entries": "1500.0000",
      "outputs": "1200.0000",
      "entry_reversals": "0.0000",
      "output_reversals": "10.0000",
      "positive_adjustments": "5.0000",
      "negative_adjustments": "15.0000",
      "closing_quantity": "800.0000",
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

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `criteria` | objeto | `date_basis` `created_at`, los instantes `from` y `to` realmente aplicados (en la zona de la empresa) y `consolidation` `by_product` |
| `branch_ids` | UUID[] | Sucursales consolidadas (todas las de la empresa si no se filtró) |
| `timezone` | string | Zona horaria con la que se cortaron los días |
| `items[].company_product_id`, `product_code`, `product_name` | UUID, string \| null, string | Producto de la empresa (código interno y nombre según Commercial Relationship) · guía [company_product_id](../parametros/company-product-id.md) |
| `items[].base_unit` | objeto \| null | Unidad base de todas las cantidades de la fila |
| `items[].opening_quantity` | string (4 decimales) | Existencia al inicio del período, sumada en las sucursales |
| `items[].entries`, `outputs` | string | Entradas y salidas aplicadas en el período |
| `items[].entry_reversals`, `output_reversals` | string | Entradas y salidas revertidas en el período |
| `items[].positive_adjustments`, `negative_adjustments` | string | Ajustes de inventario que sumaron o restaron |
| `items[].closing_quantity` | string | Existencia al cierre; cumple la identidad descrita arriba |
| `items[].movement_count` | integer | Movimientos que intervinieron |
| `items[].branch_count` | integer | Sucursales que aportan a la fila |
| `page`, `page_size`, `total_records`, `total_pages` | integer | Paginación de productos |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o algún `branch_id` no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido | Corregir el período |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`TOO_MANY_BRANCHES`) | La empresa tiene más de 100 sucursales y no se filtró con `branch_id` | Pedir al usuario que elija hasta 100 sucursales |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, más de 100 `company_product_id` o `branch_id`, UUID inválido, paginación fuera de rango o parámetro desconocido | Corregir la solicitud |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`CSV_TOO_LARGE`) | Con `format=csv`, más de 50 000 filas | Filtrar por producto o sucursal |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_TIMEZONE`) | La zona horaria de la empresa no es válida | Informar al administrador de la empresa |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta `perm:business-reporting:stock_evolution:read` o `perm:inventory:stock_evolution:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context, Inventory, Commercial Relationship o Product Catalog no respondieron, o una fila no cumple la identidad de existencias | Reintentar más tarde; no hay reporte parcial |

Ejemplo de `422` por demasiadas sucursales:

```json
{
  "type": "https://sio/errors/business-reporting/validation-error",
  "title": "Solicitud inválida",
  "status": 422,
  "detail": "La empresa tiene más sucursales de las que se pueden consolidar.",
  "instance": "/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/stock-evolution",
  "code": "BUSINESS_REPORTING.VALIDATION_ERROR",
  "trace_id": "9f8e7d6c5b4a39281716151413121110",
  "errors": [
    {
      "field": "branch_id",
      "message": "Indique como máximo 100 sucursales.",
      "code": "TOO_MANY_BRANCHES"
    }
  ]
}
```

## 8. Evolución de existencias de una sucursal

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/branches/{branch_id}/reports/stock-evolution`
**Permiso requerido:** `perm:business-reporting:stock_evolution:read` **y** `perm:inventory:stock_evolution:read`

### ¿Qué hace esta API?

Misma evolución de existencias que la [API 7](#7-evolución-de-existencias-consolidada-de-la-empresa) para la sucursal de la ruta, sin `branch_count`. Los días se cuentan en la zona horaria de la sucursal (si no tiene una propia, la de la empresa). Es el reporte para explicar el saldo de un producto en una sucursal; el detalle movimiento a movimiento (kardex) está en [Inventario](inventario.md). **No incluye costos.**

Efectos verificados en el código: la sucursal debe ser de la empresa (`404` si no); puede estar inactiva. Se verifica la identidad de cada fila (`503` si no cuadra). Con `format=csv` se descargan todas las páginas (máximo 50 000 filas) en el archivo `stock-evolution-<branch_id>-<company_id>-<date_from>-<date_to>.csv`.

Antes necesita: `company_id`, `branch_id` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/stock-evolution?date_from=2026-10-01&date_to=2026-10-19&page=1&page_size=50' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 2 de Administración empresarial](administracion-empresarial.md#2-consultar-las-empresas-del-usuario) (lista las empresas del usuario; errores en esa sección) · guía [company_id](../parametros/company-id.md) |
| `branch_id` | UUID | Sí | Sucursal del reporte; debe ser de la empresa | `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) (devuelve las empresas y sucursales del usuario; sus errores están en esa sección) o `items[].id` de la [API 6 de Administración empresarial](administracion-empresarial.md#6-consultar-las-sucursales-de-una-empresa) (lista las sucursales de la empresa; errores en esa sección) · guía [branch_id](../parametros/branch-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-10-01` | `?date_from=2026-10-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-10-19` | `&date_to=2026-10-19` | Selector de fechas de la interfaz |
| `company_product_id` | UUID, repetible (≤ 100) | No | Limita el reporte a esos productos | UUID de un producto de la empresa, repetido por cada producto; p. ej. `e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61` | `&company_product_id=e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61` (una vez por producto) | `items[].company_product_id` de la [API 2](#2-productos-más-vendidos-de-una-sucursal) (ranking de productos vendidos en la sucursal; errores en §2) o `items[].id` de `GET https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-products` (lista los productos adoptados por la empresa, permiso `perm:commercial-relationship:company_products:read`; qué hace y sus errores en [Productos y precios](productos-y-precios.md) y en la ficha [CR 3](../servicios/commercial-relationship.md#3-get-companiescompany_idcompany-products)) · guía [company_product_id](../parametros/company-product-id.md) |
| `page` | integer ≥ 1 | No; por defecto `1` | Página (se ignora con `csv`) | Entero desde `1`; p. ej. `1` | `&page=1` | Interfaz |
| `page_size` | integer 1–100 | No; por defecto `50` | Productos por página (se ignora con `csv`) | Entero de `1` a `100`; p. ej. `50` | `&page_size=50` | Interfaz |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json` (por defecto), `csv`; p. ej. `json` | `&format=json` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano: `true` o `false`; p. ej. `true` | `&bom=true` | Interfaz |

Los parámetros de consulta se agregan al final de la URL: el primero después de `?` y los siguientes unidos con `&`; se envían solo los que se necesiten, en cualquier orden, y los valores con espacios, tildes o símbolos deben codificarse (por ejemplo `Pérez` → `P%C3%A9rez`). URL armada del ejemplo anterior: `https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/branches/7c9e6679-7425-40de-944b-e07fc1f90ae7/reports/stock-evolution?date_from=2026-10-01&date_to=2026-10-19&page=1&page_size=50`

No se admite `branch_id` como parámetro de consulta en esta ruta (`422 UNKNOWN_FIELD`).

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`StockEvolutionReportOut`, paginada):

```json
{
  "report": "stock-evolution",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "generated_at": "2026-10-20T09:30:00Z",
  "criteria": {
    "date_basis": "created_at",
    "from": "2026-10-01T00:00:00-05:00",
    "to": "2026-10-20T00:00:00-05:00"
  },
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "SUC-001",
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
      "opening_quantity": "300.0000",
      "entries": "900.0000",
      "outputs": "720.0000",
      "entry_reversals": "0.0000",
      "output_reversals": "10.0000",
      "positive_adjustments": "0.0000",
      "negative_adjustments": "10.0000",
      "closing_quantity": "480.0000",
      "movement_count": 61
    }
  ],
  "page": 1,
  "page_size": 50,
  "total_records": 1,
  "total_pages": 1
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `criteria` | objeto | `date_basis` `created_at` y los instantes `from` y `to` aplicados en la zona de la sucursal |
| `branch_id`, `branch_code`, `branch_name`, `timezone` | — | Sucursal de la ruta y zona horaria con la que se cortaron los días |
| `items[]` | array | Mismos campos que en la [API 7](#7-evolución-de-existencias-consolidada-de-la-empresa), sin `branch_count`; se cumple `closing_quantity = opening_quantity + entries − outputs − entry_reversals + output_reversals + positive_adjustments − negative_adjustments` |
| `page`, `page_size`, `total_records`, `total_pages` | integer | Paginación de productos |

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o la sucursal no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido | Corregir el período |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, más de 100 `company_product_id`, UUID inválido, paginación fuera de rango, `branch_id` enviado por consulta o parámetro desconocido | Corregir la solicitud |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`CSV_TOO_LARGE`) | Con `format=csv`, más de 50 000 filas | Filtrar por producto |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_TIMEZONE`) | La zona horaria de la sucursal o de la empresa no es válida | Informar al administrador de la empresa |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta el permiso del reporte o `perm:inventory:stock_evolution:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context, Inventory, Commercial Relationship o Product Catalog no respondieron, o una fila no cumple la identidad de existencias | Reintentar más tarde; no hay reporte parcial |

## 9. Ventas mes a mes

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-month`
**Permiso requerido:** `perm:business-reporting:top_selling_products:read` **y** `perm:sales:sales:read`

### ¿Qué hace esta API?

Muestra las ventas mes por mes: con un período de enero a diciembre devuelve un bloque por cada mes, y cada bloque trae cuántas ventas hubo, cuánto dinero (neto sin impuestos y total con impuestos) y los productos más vendidos de ese mes (50 por defecto) con su cantidad, importe, en cuántas ventas aparecieron, sus presentaciones y **los vendedores que los vendieron** (cuánto vendió cada uno). Al final suma todos los meses y trae los 50 productos más vendidos del período completo.

Efectos verificados en el código: solo ventas `CONFIRMED` por `operation_date`; las devoluciones restan en el mes en que ocurren. El primer y el último mes se recortan a `date_from` y `date_to`. Un mes sin ventas aparece con `totals` y `products` vacíos. Los productos de cada mes se ordenan por importe (por defecto) o por cantidad en unidad base.

Antes necesita: `company_id` con membresía `ACTIVE` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-month?date_from=2026-01-01&date_to=2026-12-12&limit=50' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) · guía [company_id](../parametros/company-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores admitidos y ejemplo | Cómo se agrega a la URL | Origen |
|---|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período (incluido) | Fecha `AAAA-MM-DD`; p. ej. `2026-01-01` | `?date_from=2026-01-01` | Selector de fechas de la interfaz |
| `date_to` | date | Sí | Último día del período (incluido); no anterior a `date_from`, no futuro, período ≤ 1 096 días | Fecha `AAAA-MM-DD`; p. ej. `2026-12-12` | `&date_to=2026-12-12` | Selector de fechas de la interfaz |
| `branch_id` | UUID, repetible (≤ 100) | No | Solo esas sucursales; sin él, toda la empresa | UUID de una sucursal de la empresa; p. ej. `7c9e6679-7425-40de-944b-e07fc1f90ae7` | `&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7` (una vez por sucursal) | `branches[].branch_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) · guía [branch_id](../parametros/branch-id.md) |
| `rank_by` | `count` \| `amount` \| `quantity` | No; por defecto `count` | Orden de los productos: `count` = cuántas veces se vendió o compró (en cuántos documentos aparece; en empate, por importe), `amount` = importe, `quantity` = cantidad en unidad base | Uno de: `count`, `amount`, `quantity` | `&rank_by=quantity` | Interfaz |
| `limit` | integer | No; por defecto `50` | Productos por mes y del período | De `1` a `100`; p. ej. `50` | `&limit=50` | Interfaz |
| `include_presentations` | boolean | No; por defecto `true` | Desglose por presentación de cada producto; `false` lo quita | Booleano; p. ej. `false` | `&include_presentations=false` | Interfaz |
| `include_employees` | boolean | No; por defecto `true` | Empleados de cada producto (vendedores en ventas; quienes registraron en compras); `false` lo quita | Booleano; p. ej. `false` | `&include_employees=false` | Interfaz |
| `format` | `json` \| `csv` | No; por defecto `json` | Formato de la respuesta | Uno de: `json`, `csv` | `&format=csv` | Interfaz |
| `bom` | boolean | No; por defecto `true` | Solo con `csv`: marca de orden de bytes | Booleano | `&bom=true` | Interfaz |

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`SalesByMonthOut`; valores ilustrativos, un producto por mes para abreviar):

```json
{
  "report": "sales-by-month",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-01-01",
  "date_to": "2026-12-12",
  "generated_at": "2026-12-12T15:30:00Z",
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
            {"application_user_id": "c2d3e4f5-a6b7-4c8d-9e0f-1a2b3c4d5e6f", "name": "ANA PÉREZ", "document": "1061000001", "quantity_base": "18300.0000", "amount": "955777.50", "sales_count": 410}
          ]
        }
      ]
    },
    {
      "month": "2026-12",
      "date_from": "2026-12-01",
      "date_to": "2026-12-12",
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

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `criteria` | objeto | `sales_status` `CONFIRMED`, `date_basis` `operation_date`, `rank_by` y `limit` aplicados |
| `months[].month` | string | Mes en formato `AAAA-MM` |
| `months[].date_from`, `date_to` | date | Días del mes dentro del período (el primero y el último se recortan) |
| `months[].totals[].sales_count` | integer | Ventas confirmadas del mes |
| `months[].totals[].amount` | string (2 decimales) | Importe neto de las líneas, sin impuestos y descontadas las devoluciones |
| `months[].totals[].total_amount` | string (2 decimales) | Total de las facturas, con impuestos y descontadas las devoluciones |
| `months[].products[]` | array | Productos principales del mes: `rank`, `company_product_id`, `product_code`, `product_name`, `base_unit`, `quantity_base` (unidad base), `currency_code`, `amount` (neto), `sales_count` (ventas en que aparece) `presentations[]` (`null` con `include_presentations=false`) y `employees[]` (`null` con `include_employees=false`) |
| `…products[].employees[]` | array | Vendedores del producto, de más a menos ventas: `application_user_id` (`null` si la venta no tiene usuario en SIO), `name` y `document` guardados en la venta, `quantity_base`, `amount` y `sales_count`. En ventas hechas en SIO sin vendedor, quien la registró |
| `totals[]` | array | Suma de los meses por moneda, con los mismos campos que `months[].totals[]` |
| `products[]` | array | Los productos más vendidos del **período completo** (`limit`, 50 por defecto), con los mismos campos (en el ejemplo, vacío para abreviar) |

Con `format=csv`: una fila por mes y producto (`Mes`, `Puesto`, `Código`, `Producto`, `Unidad base`, `Cantidad (unidad base)`, `Importe neto`, `Total con impuestos`, `Moneda`, `Ventas`, `Vendedores`, `ID producto`), las del top del período con `Mes` = `PERÍODO`, una fila `TOTAL MES` por mes y moneda y una `TOTAL` por moneda.

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o algún `branch_id` no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido; por ejemplo, `date_to` en un día que aún no llega | Corregir el período (hasta hoy) |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, `limit` fuera de 1 a 100, `rank_by` desconocido, más de 100 `branch_id` o parámetro desconocido | Corregir la solicitud |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta `perm:business-reporting:top_selling_products:read` o `perm:sales:sales:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context, Sales, Commercial Relationship o Product Catalog no respondieron a tiempo (30 s en JSON para este reporte) | Reintentar; si persiste, pedir menos meses o usar `format=csv` (120 s) |

## 10. Compras mes a mes

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/purchases-by-month`
**Permiso requerido:** `perm:business-reporting:purchases:read` **y** `perm:purchase:purchases:read`

### ¿Qué hace esta API?

Igual que la [API 9](#9-ventas-mes-a-mes), con compras: un bloque por mes con cuántas compras hubo, cuánto dinero (neto sin impuestos y total con impuestos) y los productos más comprados de ese mes (50 por defecto), con sus presentaciones y quiénes registraron esas compras; al final, el top del período completo.

Efectos verificados en el código: solo compras `CONFIRMED`, es decir, recibidas y pendientes de recepción (lo mismo que suma `effective_total` en la [API 5](#5-compras-del-período-de-la-empresa)), por `operation_date`; las anuladas y los borradores nunca cuentan. El primer y el último mes se recortan a `date_from` y `date_to`; un mes sin compras aparece vacío.

Antes necesita: `company_id` con membresía `ACTIVE` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/purchases-by-month?date_from=2026-01-01&date_to=2026-12-12&limit=50' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) · guía [company_id](../parametros/company-id.md) |

**Parámetros de consulta:** los mismos de la [API 9](#9-ventas-mes-a-mes) (`date_from`, `date_to`, `branch_id`, `rank_by`, `limit`, `include_presentations`, `format` y `bom`), con los mismos valores.

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`PurchasesByMonthOut`): la misma estructura que la [API 9](#9-ventas-mes-a-mes), con `report` `purchases-by-month`, `criteria.purchases_status` `CONFIRMED` y `purchases_count` en lugar de `sales_count`. Fragmento de un mes (valores ilustrativos):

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
      "presentations": [],
      "employees": [
        {"application_user_id": null, "name": "PUNTO VENTA LA SEPTIMA", "document": null, "quantity_base": "7000.0000", "amount": "1550000.00", "purchases_count": 3}
      ]
    }
  ]
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `months[].totals[].purchases_count` | integer | Compras confirmadas del mes (recibidas y pendientes de recepción) |
| `months[].totals[].amount` | string (2 decimales) | Importe neto de las líneas (subtotal menos descuento, sin impuestos) |
| `months[].totals[].total_amount` | string (2 decimales) | Total de las compras, con impuestos |
| `months[].products[].purchases_count` | integer | Compras en que aparece el producto |
| `…products[].employees[]` | array | Quienes registraron las compras del producto, con `purchases_count` en lugar de `sales_count` |

El CSV tiene las mismas columnas que el de la API 9, con `Compras` en lugar de `Ventas`.

### Posibles errores

| HTTP | Código | Motivo | Qué debe hacer el frontend |
|---|---|---|---|
| `404` | `BUSINESS_REPORTING.NOT_FOUND` | La empresa no existe, el usuario no tiene membresía `ACTIVE` o algún `branch_id` no es de la empresa | Volver a leer el contexto operativo |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`INVALID_DATE_RANGE`, `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`) | Período inválido; por ejemplo, `date_to` en un día que aún no llega | Corregir el período (hasta hoy) |
| `422` | `BUSINESS_REPORTING.VALIDATION_ERROR` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`) | Fechas ausentes o mal formadas, `limit` fuera de 1 a 100, `rank_by` desconocido, más de 100 `branch_id` o parámetro desconocido | Corregir la solicitud |
| `403` | `BUSINESS_REPORTING.FORBIDDEN` | Falta `perm:business-reporting:purchases:read` o `perm:purchase:purchases:read` | Mostrar que faltan permisos y el `trace_id` |
| `503` | `BUSINESS_REPORTING.DEPENDENCY_UNAVAILABLE` | Operational Context, Purchase, Commercial Relationship o Product Catalog no respondieron a tiempo (30 s en JSON para este reporte) | Reintentar; si persiste, pedir menos meses o usar `format=csv` (120 s) |

---

## 11. Ventas por empleado mes a mes

**Método:** `GET`
**URL:** `https://sio-business-reporting-dev.onrender.com/api/v1/companies/{company_id}/reports/sales-by-employee`
**Permiso requerido:** `perm:business-reporting:sales_by_employee:read` **y** `perm:sales:sales:read` (solo `admin` y `superadmin`)

### ¿Qué hace esta API?

Muestra, mes por mes, el ranking de empleados por **número de ventas**: quién vendió más veces, cuánto dinero (neto sin impuestos y total con impuestos), su ticket promedio, qué parte de las ventas del mes hizo, sus productos más vendidos (10 por defecto) con sus presentaciones y, por cada sucursal donde vendió, sus ventas allí y los productos que más vendió en esa sucursal. Al final trae el ranking del período completo, que no es la suma de los meses.

Efectos verificados en el código: solo ventas `CONFIRMED` por `operation_date`. El empleado es el vendedor de la venta o, si no tiene, quien la registró; si la venta no tiene ninguno de los dos, se agrupa por el nombre guardado en la venta. Las devoluciones restan al vendedor de la venta original en el mes en que ocurren. En empate de ventas va primero quien vendió más dinero. Es información de desempeño de las personas: el permiso del reporte solo lo tiene el grupo `admin` (y el superadministrador); el grupo `Ventas` recibe `403`.

Antes necesita: `company_id` con membresía `ACTIVE` y el período.

### ¿Cómo se realiza la solicitud?

```bash
curl -X GET \
  'https://sio-business-reporting-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/reports/sales-by-employee?date_from=2026-01-01&date_to=2026-12-12&products_limit=10' \
  -H 'Authorization: Bearer TU_ACCESS_TOKEN' \
  -H 'Accept: application/json'
```

### Parámetros de la solicitud

**Parámetros de ruta:**

| Nombre | Tipo | Obligatorio | Descripción | Ejemplo | Origen |
|---|---|---|---|---|---|
| `company_id` | UUID | Sí | Empresa del reporte | `550e8400-e29b-41d4-a716-446655440000` | `memberships[].company_id` de la [API 5 de Acceso y contexto operativo](acceso-y-contexto-operativo.md#5-consultar-las-empresas-y-sucursales-del-usuario) · guía [company_id](../parametros/company-id.md) |

**Parámetros de consulta:**

| Nombre | Tipo | Obligatorio | Descripción | Valores | Ejemplo |
|---|---|---|---|---|---|
| `date_from` | date | Sí | Primer día del período | `AAAA-MM-DD` | `&date_from=2026-01-01` |
| `date_to` | date | Sí | Último día del período, no posterior a hoy | `AAAA-MM-DD` | `&date_to=2026-12-12` |
| `branch_id` | UUID (repetible) | No | Solo esas sucursales (máximo 100) | UUID de una sucursal de la empresa | `&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7` |
| `limit` | integer | No; por defecto `50` | Empleados por mes y del período | De `1` a `100` | `&limit=20` |
| `products_limit` | integer | No; por defecto `10` | Productos de cada empleado | De `0` a `100`; `0` no los trae | `&products_limit=5` |
| `include_presentations` | boolean | No; por defecto `true` | Desglose por presentación de esos productos | `true` o `false` | `&include_presentations=false` |
| `include_branch_products` | boolean | No; por defecto `true` | Productos que el empleado más vendió en cada sucursal | `true` o `false` | `&include_branch_products=false` |
| `format` | string | No; por defecto `json` | Formato de la respuesta | `json` o `csv` | `&format=csv` |
| `bom` | boolean | No; por defecto `true` | Marca de orden de bytes del CSV | `true` o `false` | `&bom=false` |

**Encabezados:** `Authorization` (obligatorio) y `Accept: application/json` (opcional).

**Cuerpo de la solicitud:** no requiere Body.

### Respuesta exitosa

`200 OK` (`SalesByEmployeeOut`; valores ilustrativos, un solo mes y un solo empleado):

```json
{
  "report": "sales-by-employee",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-31",
  "generated_at": "2026-12-12T18:00:00Z",
  "criteria": {
    "sales_status": "CONFIRMED",
    "date_basis": "operation_date",
    "rank_by": "count",
    "limit": 50,
    "products_limit": 10
  },
  "branch_ids": [],
  "months": [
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
  ],
  "totals": [
    {
      "currency_code": "COP",
      "sales_count": 20749,
      "amount": "496496979.49",
      "total_amount": "512911425.03",
      "employees_count": 30
    }
  ],
  "employees": []
}
```

| Campo | Tipo | Significado para el frontend |
|---|---|---|
| `months[]` | array | Un bloque por mes calendario; el primero y el último se recortan a `date_from` y `date_to`; un mes sin ventas trae `totals` y `employees` vacíos |
| `months[].totals[].employees_count` | integer | Empleados distintos con ventas en el mes |
| `months[].employees[].rank` | integer | Puesto en el mes por número de ventas |
| `…employees[].sales_count` | integer | Ventas confirmadas del empleado |
| `…employees[].amount` | string (2 decimales) | Importe neto (sin impuestos), descontadas las devoluciones |
| `…employees[].total_amount` | string (2 decimales) | Total con impuestos, descontadas las devoluciones |
| `…employees[].average_ticket` | string (2 decimales) | Ticket promedio: `total_amount ÷ sales_count` |
| `…employees[].share_percentage` | string (4 decimales) | Ventas del empleado ÷ ventas del mes × 100 |
| `…employees[].products_count` | integer | Productos distintos que vendió |
| `…employees[].branches[]` | array | Ventas y total por sucursal, de más a menos ventas; `branch_code` y `branch_name` vienen `null` si la sucursal no está en el alcance |
| `…employees[].branches[].products[]` | array | Los productos que el empleado más vendió **en esa sucursal** (mismo formato que `products[]`, sin `presentations`); para ver qué vende cada vendedor en cada sede |
| `…employees[].products[]` | array | Sus productos más vendidos, de más a menos ventas, con unidad base, cantidad, importe, `sales_count` y `presentations` |
| `totals[]`, `employees[]` | array | Totales y ranking del período completo |

CSV: una fila por mes y empleado (con sus sucursales en la columna `Sucursales / Cantidad`) seguida de una fila por cada uno de sus productos generales (columna `Sucursal` = `TODAS`) y de los de cada sucursal (`Sucursal` = su código), con la cantidad y la unidad base en `Sucursales / Cantidad`; las del período con `Mes` = `PERÍODO`, una fila `TOTAL MES` por mes y una `TOTAL` por moneda.

### Posibles errores

Además de los comunes del módulo:

| Código | Caso | Qué hacer |
|---|---|---|
| `403 BUSINESS_REPORTING.FORBIDDEN` | El usuario no es administrador (por ejemplo, solo del grupo `Ventas`) | Mostrar que el reporte es solo para administración |
| `422` `PERIOD_TOO_LONG`, `DATE_IN_FUTURE`, `INVALID_DATE_RANGE` | Período inválido | Corregir las fechas |
| `422` por `limit` o `products_limit` | Fuera de rango | Usar los rangos de la tabla |

---

## Dependencias con otros módulos

- [Ventas](ventas.md) produce las ventas `CONFIRMED` que alimentan las API 1 a 4, 9 y 11; una venta anulada deja de contar en el período. No existe reporte por cliente: ninguna de las 411 operaciones agrupa ventas por `company_customer_id`; la relación con el cliente se consulta venta a venta en Ventas.
- [Compras](compras.md) produce las compras confirmadas, recibidas y anuladas de las API 5 y 6 (y las confirmadas de la API 10); `purchase_id` abre el detalle de cada compra. Confirmar y recibir son pasos distintos: solo la categoría `RECEIVED` es mercancía en inventario.
- [Inventario](inventario.md) produce los movimientos que explican las API 7 y 8; el kardex de Inventario da el detalle movimiento a movimiento, y las consultas de existencias actuales, productos bajo el mínimo e indicadores del tablero son de Product Inventory Query y están documentadas allí.
- [Productos y precios](productos-y-precios.md) aporta el `company_product_id`, el código y el nombre de los productos, y Product Catalog la unidad base en la que se expresan las cantidades.
- [Administración empresarial](administracion-empresarial.md): la membresía, la zona horaria de la empresa y de las sucursales (que fija el corte de los días) y los nombres de sucursal salen de Operational Context.
- [Acceso y contexto operativo](acceso-y-contexto-operativo.md): el usuario necesita el permiso del reporte y el permiso de lectura del servicio dueño en su token; en el realm de desarrollo los tienen los grupos `superadmin` y `admin` (además cada grupo de área para los reportes de su área: `Ventas` los productos más vendidos y las ventas por sucursal, `Compras` las compras e `Inventario` la evolución de existencias). Ventas por empleado ([API 11](#11-ventas-por-empleado-mes-a-mes)) solo lo tienen `superadmin` y `admin`.
