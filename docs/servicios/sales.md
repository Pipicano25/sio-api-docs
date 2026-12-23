# Sales API

> **Autor:** pipicano25 Anderson Daniel Pipicano Ruiz

[← Índice](../index.md) · [Autenticación](../guias/autenticacion.md) · [Permisos](../guias/permisos.md) · [Errores](../guias/errores.md) · [Parámetros](../parametros/README.md)

## Introducción

Sales registra las **ventas** de una empresa: se crean en borrador, se les agregan líneas, se **confirman** (lo que asigna el número consecutivo y descuenta las existencias en Inventory) y pueden **anularse** (lo que revierte la salida). El vendedor nunca envía precios: los resuelve Commercial Relationship según la lista de precios aplicable. También administra las secuencias de numeración y expone agregaciones de solo lectura para reportes.

## Responsabilidad

- Ciclo de vida de la venta: `DRAFT` → `CONFIRMED` → `CANCELLED` (o `DRAFT` → `CANCELLED`).
- Validar referencias (cliente, productos, presentaciones, método de pago) contra sus servicios propietarios y congelar *snapshots* al confirmar.
- Coordinar con Inventory la salida de mercancía y su reverso mediante operaciones idempotentes y reconciliables.
- Numerar las ventas con secuencias por empresa o sucursal.
- Ventas del MVP: **de contado**, sin descuentos ni impuestos adicionales; el precio de lista es el importe final.

## Datos del servicio

| Campo | Valor |
|---|---|
| URL base | `https://sio-sales-dev.onrender.com/api/v1` |
| Salud | `https://sio-sales-dev.onrender.com/health/live`, `/health/ready` |
| Swagger / OpenAPI | [/docs](https://sio-sales-dev.onrender.com/docs) · [/openapi.json](https://sio-sales-dev.onrender.com/openapi.json) |
| Formato de error | Problem Details con `code` `SALES.*` y `trace_id`; `400` usa `MALFORMED_BODY` |
| Operaciones en el contrato desplegado | 23 (21 de negocio + 2 de salud) |
| Verificación | OpenAPI de Render del 2026-10-19 cruzado con `services/sales-service` |

## Autenticación y permisos

Todas las rutas salvo `/health/*` exigen `Authorization: Bearer <ACCESS_TOKEN>` de un **usuario humano**: un token de cuenta de servicio recibe `403 SALES.FORBIDDEN` en todas las rutas de negocio aunque tenga permisos.

| Permiso | Operaciones | Grupos de la plantilla |
|---|---|---|
| `perm:sales:sales:create` | Crear venta | `superadmin`, `admin`, `Ventas` (`perm:sales:all:*`) |
| `perm:sales:sales:read` | Listar, consultar, disponibilidad, agregaciones | `superadmin`, `admin`, `Ventas` |
| `perm:sales:sales:update` | Editar cabecera, **confirmar** | `superadmin`, `admin`, `Ventas` |
| `perm:sales:sales:delete` | **Anular** | `superadmin`, `admin`, `Ventas` |
| `perm:sales:sale_details:create` / `read` / `update` / `delete` | Líneas | `superadmin`, `admin`, `Ventas` |
| `perm:sales:sale_operations:read` | Operaciones de confirmación y anulación | `superadmin`, `admin`, `Ventas` |
| `perm:sales:sale_sequences:create` / `read` / `update` | Secuencias | `superadmin`, `admin`, `Ventas` |
| `perm:sales:sales:read-profitability` | Añade costo y margen a las respuestas de venta y líneas; obligatorio (con `read`) en la operación 29 | `superadmin`, `admin` (vía `perm:sales:all:all`; los comodines `read` **no** lo cubren). Los grupos de área (`Compras`, `Ventas`, `Inventario`) **no** lo tienen |

## Alcance de datos

| Regla | Detalle |
|---|---|
| Empresa | Membresía `ACTIVE` en `company_id` evaluada en Operational Context con el token del usuario; sin ella, `404 SALES.NOT_FOUND`. Las lecturas y las secuencias solo exigen membresía (una empresa inactiva se puede consultar) |
| Sucursal (escrituras sobre ventas) | Además, el usuario debe tener acceso a la sucursal de la venta: `BRANCH_INACTIVE` o `COMPANY_INACTIVE` producen `403 SALES.BRANCH_ACCESS_DENIED`; una sucursal de otra empresa, `404`. No exige asignación a la sucursal (enmienda 2026-11-19: la membresía `ACTIVE` da acceso a todas las sucursales activas; `BRANCH_NOT_ASSIGNED` y `USER_BRANCH_INACTIVE` ya no se producen) |
| Operational Context con `403` | `403 SALES.OPERATIONAL_ACCESS_DENIED` (falta `perm:operational-context:application_users:read`) |

## Conceptos clave

| Concepto | Detalle |
|---|---|
| Estados de la venta | `DRAFT` (editable), `CONFIRMED` (numerada; existencias descontadas), `CANCELLED` (anulada; conserva el número si estaba confirmada) |
| `version` | Entero de concurrencia de la venta. Es **opcional** en toda escritura (cuerpos de `PUT`, alta de línea, confirmación, anulación, secuencias y el `?version=` del `DELETE` de línea): si se envía y no coincide → `409 SALES.VERSION_CONFLICT`; si no se envía, se aplica sobre lo vigente. Cada cambio la incrementa. La confirmación y la (in)activación de secuencias aceptan `{}` o ningún cuerpo |
| `PUT` parcial | El cuerpo de `PUT` (cabecera, línea, secuencia) lleva solo los campos que cambian; un campo ausente no cambia; `null` borra un campo opcional y en uno obligatorio responde `422`. Cuerpo vacío `{}` o solo con `version` → `422`; campo desconocido → `422`. Las validaciones se hacen sobre el registro combinado; si nada cambia, no se escribe ni sube la versión |
| Precio | Lo resuelve Commercial Relationship (`applicable-prices/resolve`) con la lista pedida en la línea (`price_list_id`) o la predeterminada. Se guarda como `unit_price`, `price_list_id`, `price_list_item_id`, `price_source` (`PRICE_LIST_ITEM`) y `price_list_requested`. Enviar `unit_price` produce `422 UNIT_PRICE_NOT_ALLOWED` |
| Importes | Cadenas decimales: cantidades con 4 decimales, dinero con 2. `discount_amount` y `tax_amount` deben ser `0` (MVP) |
| Cantidad base | `quantity × base_quantity_factor_snapshot` de la presentación; es la que se descuenta en Inventory |
| Operaciones (`sale_operations`) | Cada confirmación o anulación crea una operación `CONFIRM` o `CANCEL` con estado `PENDING` → `SUCCEEDED` o `FAILED`. Mientras exista una `PENDING`, la venta tiene `pending_operation_id` y toda escritura responde `409 SALES.OPERATION_IN_PROGRESS` |
| Idempotencia | Confirmación y anulación exigen `Idempotency-Key` ([Primeros pasos §6](../guias/primeros-pasos.md#6-idempotencia-en-operaciones-de-negocio)) |
| Fecha de negocio | `operation_date` y `due_date` las fija el servicio al confirmar (fecha del día en la zona horaria de la sucursal). No se envían |
| Numeración | Al confirmar se asigna `number` (`prefix` + `separator` + número con `number_length` dígitos) desde la secuencia activa de la sucursal o, si no hay, de la empresa. Crear secuencias es **opcional**: cada sucursal nueva recibe `FV-<código>` (por ejemplo `FV-PPAL-000001`) y, si aún no tiene ninguna, la confirmación la crea antes de la salida de Inventory (operación 24). Es numeración interna, sin resolución DIAN (pendiente) |

Ejemplo de `PUT` parcial (solo cambia `observations`, sin `version`):

```bash
curl -sS -X PUT 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"observations": "Cliente recoge en tienda"}'
```

## Tabla de endpoints

| # | Método | Ruta relativa | Descripción | Permiso | Clase | Ficha |
|---|---|---|---|---|---|---|
| 1 | `GET` | `/health/live` (sin prefijo) | Proceso vivo | Ninguno | `READ` | [Ver](#1-get-healthlive) |
| 2 | `GET` | `/health/ready` (sin prefijo) | Proceso y base de datos listos | Ninguno | `READ` | [Ver](#2-get-healthready) |
| 3 | `POST` | `/companies/{company_id}/sales` | Crear venta en borrador | `perm:sales:sales:create` | `WRITE` | [Ver](#3-post-companiescompany_idsales) |
| 4 | `GET` | `/companies/{company_id}/sales` | Listar ventas | `perm:sales:sales:read` | `READ` | [Ver](#4-get-companiescompany_idsales) |
| 5 | `GET` | `/companies/{company_id}/sales/{sale_id}` | Consultar venta con líneas | `perm:sales:sales:read` | `READ` | [Ver](#5-get-companiescompany_idsalessale_id) |
| 6 | `PUT` | `/companies/{company_id}/sales/{sale_id}` | Editar cabecera del borrador | `perm:sales:sales:update` | `WRITE` | [Ver](#6-put-companiescompany_idsalessale_id) |
| 7 | `POST` | `/companies/{company_id}/sales/{sale_id}/details` | Agregar línea | `perm:sales:sale_details:create` | `WRITE` | [Ver](#7-post-companiescompany_idsalessale_iddetails) |
| 8 | `GET` | `/companies/{company_id}/sales/{sale_id}/details` | Líneas de la venta | `perm:sales:sale_details:read` | `READ` | [Ver](#8-get-companiescompany_idsalessale_iddetails) |
| 9 | `PUT` | `/companies/{company_id}/sales/{sale_id}/details/{detail_id}` | Modificar línea | `perm:sales:sale_details:update` | `WRITE` | [Ver](#9-put-companiescompany_idsalessale_iddetailsdetail_id) |
| 10 | `DELETE` | `/companies/{company_id}/sales/{sale_id}/details/{detail_id}` | Eliminar línea | `perm:sales:sale_details:delete` | `WRITE` | [Ver](#10-delete-companiescompany_idsalessale_iddetailsdetail_id) |
| 11 | `POST` | `/companies/{company_id}/sales/{sale_id}/confirmation` | Confirmar y descontar inventario | `perm:sales:sales:update` | `HIGH_RISK` | [Ver](#11-post-companiescompany_idsalessale_idconfirmation) |
| 12 | `POST` | `/companies/{company_id}/sales/{sale_id}/cancellation` | Anular (revierte la salida) | `perm:sales:sales:delete` | `HIGH_RISK` | [Ver](#12-post-companiescompany_idsalessale_idcancellation) |
| 13 | `GET` | `/companies/{company_id}/sales/{sale_id}/operations` | Operaciones de la venta | `perm:sales:sale_operations:read` | `READ` | [Ver](#13-get-companiescompany_idsalessale_idoperations) |
| 14 | `GET` | `/companies/{company_id}/sale-operations/{operation_id}` | Operación por id | `perm:sales:sale_operations:read` | `READ` | [Ver](#14-get-companiescompany_idsale-operationsoperation_id) |
| 15 | `GET` | `/companies/{company_id}/sales/{sale_id}/availability` | Disponibilidad de existencias (sin reservar) | `perm:sales:sales:read` | `READ` | [Ver](#15-get-companiescompany_idsalessale_idavailability) |
| 16 | `POST` | `/companies/{company_id}/sale-sequences` | Crear secuencia | `perm:sales:sale_sequences:create` | `WRITE` | [Ver](#16-post-companiescompany_idsale-sequences) |
| 17 | `GET` | `/companies/{company_id}/sale-sequences` | Listar secuencias | `perm:sales:sale_sequences:read` | `READ` | [Ver](#17-get-companiescompany_idsale-sequences) |
| 18 | `GET` | `/companies/{company_id}/sale-sequences/{sequence_id}` | Consultar secuencia | `perm:sales:sale_sequences:read` | `READ` | [Ver](#18-get-companiescompany_idsale-sequencessequence_id) |
| 19 | `PUT` | `/companies/{company_id}/sale-sequences/{sequence_id}` | Modificar secuencia | `perm:sales:sale_sequences:update` | `WRITE` | [Ver](#19-put-companiescompany_idsale-sequencessequence_id) |
| 20 | `POST` | `/companies/{company_id}/sale-sequences/{sequence_id}/deactivate` | Desactivar secuencia | `perm:sales:sale_sequences:update` | `HIGH_RISK` | [Ver](#20-post-companiescompany_idsale-sequencessequence_iddeactivate) |
| 21 | `POST` | `/companies/{company_id}/sale-sequences/{sequence_id}/reactivate` | Activar secuencia | `perm:sales:sale_sequences:update` | `WRITE` | [Ver](#21-post-companiescompany_idsale-sequencessequence_idreactivate) |
| 22 | `GET` | `/companies/{company_id}/sales-aggregates/by-product` | Ventas efectivas por producto | `perm:sales:sales:read` | `READ` | [Ver](#22-get-companiescompany_idsales-aggregatesby-product) |
| 23 | `GET` | `/companies/{company_id}/sales-aggregates/by-branch` | Ventas efectivas por sucursal | `perm:sales:sales:read` | `READ` | [Ver](#23-get-companiescompany_idsales-aggregatesby-branch) |
| 24 | `POST` | `/companies/{company_id}/sale-sequences:ensure-branch` | Dejar numeración a una sucursal (`FV-<código>` si no tiene) | `perm:sales:sale_sequences:create` | `WRITE` | [Ver](#24-post-companiescompany_idsale-sequencesensure-branch) |
| 25 | `DELETE` | `/companies/{company_id}/sale-sequences/{sequence_id}` | Descartar una secuencia nunca usada (deshacer el alta de una sucursal) | `perm:sales:sale_sequences:create` | `HIGH_RISK` | [Ver](#25-delete-companiescompany_idsale-sequencessequence_id) |
| 26 | `GET` | `/companies/{company_id}/sales-aggregates/by-seller` | Ventas efectivas por vendedor, con sus productos principales | `perm:sales:sales:read` | `READ` | [Ver](#26-get-companiescompany_idsales-aggregatesby-seller) |
| 27 | `GET` | `/companies/{company_id}/sales-aggregates/by-status` | Ventas por estado: resumen y las más recientes de cada uno | `perm:sales:sales:read` | `READ` | [Ver](#27-get-companiescompany_idsales-aggregatesby-status) |
| 28 | `GET` | `/companies/{company_id}/sales-aggregates/performance` | Rendimiento de ventas y ticket promedio por vendedor, sucursal o cajero | `perm:sales:sales:read` | `READ` | [Ver](#28-get-companiescompany_idsales-aggregatesperformance) |
| 29 | `GET` | `/companies/{company_id}/sales-aggregates/profitability` | Rentabilidad y margen bruto por producto o de la empresa | `perm:sales:sales:read` + `perm:sales:sales:read-profitability` | `READ` | [Ver](#29-get-companiescompany_idsales-aggregatesprofitability) |

## Objetos

### `SaleResponse`

Cada `*_id` va seguido, en el JSON, del campo o los campos que dicen qué es. Los datos congelados (`*_snapshot`, `number`) se guardan en la venta; los nombres marcados como **leído al responder** se consultan en lote al armar la respuesta (una vez por empresa, sucursal, lista de precios distinta y una sola vez para todos los usuarios) y quedan en `null` si la dependencia no responde o no los encuentra: la lectura nunca falla por un nombre.

| Campo | Tipo | Significado |
|---|---|---|
| `id` | UUID | `sale_id` |
| `company_id` | UUID | Empresa |
| `company_name` | string \| null | Nombre de la organización de la empresa (Party Identity); leído al responder |
| `branch_id` | UUID | Sucursal |
| `branch_code`, `branch_name` | string \| null | Código y nombre de la sucursal (Operational Context); leídos al responder |
| `company_customer_id` | UUID | [Cliente](../parametros/customer-id.md) |
| `customer_name_snapshot`, `customer_identification_snapshot` | string | Nombre e identificación del cliente congelados |
| `customer_payment_condition_id` | UUID \| null | Siempre `null` en el MVP (ventas de contado) |
| `payment_condition_code_snapshot` | string | Código de la condición de pago congelado (contado) |
| `payment_terms_days_snapshot` | integer | Días de plazo (0 en contado) |
| `payment_method_id` | UUID \| null | [Método de pago](../parametros/payment-method-id.md) declarado |
| `payment_method_code_snapshot`, `payment_method_name_snapshot` | string \| null | Código y nombre del método de pago congelados |
| `due_date` | date | Vencimiento; se fija al confirmar |
| `sale_sequence_id` | UUID \| null | Secuencia usada; `null` hasta confirmar |
| `number`, `sequence_value` | — | Número de documento y valor del contador; `null` hasta confirmar |
| `status` | `DRAFT` \| `CONFIRMED` \| `CANCELLED` | Estado |
| `operation_date` | date | Fecha de negocio (se fija al confirmar; en borrador es provisional) |
| `currency_code` | string | Moneda de la venta |
| `observations` | string \| null | ≤ 2000 |
| `subtotal`, `discount_total`, `tax_total`, `total` | string (decimal) | Totales |
| `has_unknown_cost` | boolean \| null | Solo con `read-profitability`: alguna línea sin costo conocido |
| `inventory_operation_id` | UUID \| null | Salida aplicada en Inventory |
| `inventory_operation_description` | string \| null | `Salida del inventario por la venta` cuando hay salida; si no, `null` |
| `created_by_user_id` | UUID \| null | `application_user_id` del vendedor: quien registró la venta en SIO o, en una venta importada, el vendedor del ERP si su cédula existe en SIO (si no, `null`) |
| `created_by_name` | string \| null | Nombre visible del vendedor (Operational Context), leído al responder; en una venta importada cuyo vendedor no tiene usuario en SIO, el nombre copiado del ERP |
| `cancelled_by_user_id` | UUID \| null | `application_user_id` de quien anuló |
| `cancelled_by_name` | string \| null | Nombre visible de quien anuló (Operational Context); leído al responder |
| `cancelled_at`, `cancellation_reason` | — | Datos de anulación |
| `pending_operation_id` | UUID \| null | Operación en curso; si no es `null`, no se puede escribir |
| `pending_operation_type` | `CONFIRM` \| `CANCEL` \| null | Tipo de la operación en curso |
| `version` | integer | Concurrencia |
| `created_at`, `updated_at`, `created_by`, `updated_by` | — | Trazabilidad (`sub`) |
| `lines` | array<`SaleDetailResponse`> \| null | En la consulta individual y en respuestas de escritura; en el listado solo con `include_lines=true` |

### `SaleDetailResponse`

| Campo | Tipo | Significado |
|---|---|---|
| `id` | UUID | `detail_id` |
| `sale_id` | UUID | Venta de la línea |
| `sale_number` | string \| null | Número de la venta; `null` mientras es borrador |
| `line_number` | integer | Número de línea |
| `company_product_id` | UUID | [Producto](../parametros/company-product-id.md) |
| `product_code_snapshot`, `product_name_snapshot` | string | Código y nombre del producto congelados |
| `company_product_presentation_id` | UUID | [Presentación](../parametros/company-product-presentation-id.md) |
| `presentation_code_snapshot`, `presentation_name_snapshot` | string | Código y nombre de la presentación congelados |
| `price_list_id` | UUID \| null | Lista de precios con la que se resolvió el precio |
| `price_list_name` | string \| null | Nombre de la lista (Commercial Relationship); leído al responder |
| `price_list_item_id` | UUID \| null | Ítem de la lista que dio el precio |
| `price_source` | string | Qué es ese ítem: `PRICE_LIST_ITEM` (precio del ítem de la lista) o `COMPANY_PRODUCT_SALE_PRICE` (sin ítem) |
| `price_list_requested` | boolean | Si el vendedor pidió la lista en la línea |
| `base_quantity_factor_snapshot` | string | Unidades base por presentación |
| `unit_code_snapshot` | string | Unidad base congelada |
| `quantity`, `base_quantity` | string | Cantidad en presentación y en unidad base |
| `unit_price`, `discount_amount`, `tax_amount`, `subtotal`, `total` | string | Importes |
| `lot_number` | string \| null | Número de lote pedido para la salida (ya recortado); `null` si no se indicó: Inventory descuenta del lote que vence primero (FEFO) |
| `unit_cost_snapshot`, `cost_total`, `cost_known`, `gross_margin_amount`, `gross_margin_percentage` | — | Solo con `read-profitability`; costo FIFO informado por Inventory al confirmar |
| `created_at`, `updated_at`, `created_by`, `updated_by` | — | Trazabilidad |

## Operaciones

### 1. `GET /health/live`

`READ`, sin autenticación. `https://sio-sales-dev.onrender.com/health/live` → `200` `{"status": "ok"}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/health/live'
```

### 2. `GET /health/ready`

`READ`, sin autenticación. `https://sio-sales-dev.onrender.com/health/ready` → `200` `{"status": "ok"}`; `503` si la base de datos no responde.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/health/ready'
```

### 3. `POST /companies/{company_id}/sales`

| | |
|---|---|
| Clasificación | `WRITE` · crea una venta en `DRAFT` (sin efectos en inventario ni numeración) |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales` |
| Permiso | `perm:sales:sales:create` |
| Alcance | Empresa + acceso a `branch_id` |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

Cuerpo (`SaleCreateIn`; rechaza campos adicionales; recorta espacios):

| Campo | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|
| `branch_id` | UUID | Sí | Sucursal con acceso | [branch_id](../parametros/branch-id.md) |
| `company_customer_id` | UUID | Uno de los tres | Cliente de la empresa (`ACTIVE`, o `INACTIVE`: se reactiva) | [company_customer_id](../parametros/customer-id.md) |
| `person_identity_id` | UUID | Uno de los tres | Persona `ACTIVE` de Party Identity, sea o no cliente de la empresa | [Commercial Relationship 79](commercial-relationship.md#79-get-companiescompany_idcustomer-candidates) |
| `organization_identity_id` | UUID | Uno de los tres | Organización `ACTIVE` de Party Identity (no la de la propia empresa), sea o no cliente | [Commercial Relationship 79](commercial-relationship.md#79-get-companiescompany_idcustomer-candidates) con `customer_kind=ORGANIZATION` |
| `payment_method_id` | UUID | Sí | Método `ACTIVE` en Payment Reference | [payment_method_id](../parametros/payment-method-id.md) |
| `observations` | string \| null | No | ≤ 2000 | — |
| `lines[]` | array | No (puede crearse vacía) | Máx. 100 líneas (`LINES_LIMIT_EXCEEDED`) | — |
| `lines[].company_product_id` | UUID | No | Opcional desde 2026-12-06: si se omite, es el producto de la presentación (cada presentación es de un solo producto). Si se envía, debe ser el de la presentación (`422 PRESENTATION_OF_OTHER_PRODUCT`). Producto `ACTIVE`, vendible, con control de inventario | [company_product_id](../parametros/company-product-id.md) |
| `lines[].company_product_presentation_id` | UUID | Sí | Presentación `ACTIVE` y vendible del mismo producto | [company_product_presentation_id](../parametros/company-product-presentation-id.md) |
| `lines[].price_list_id` | UUID \| null | No | Lista de precios de la empresa aplicable al cliente; sin ella, la predeterminada | Listas de precios en Commercial Relationship |
| `lines[].quantity` | number \| string | Sí | > 0, hasta 4 decimales, < 10¹⁴ (`QUANTITY_NOT_POSITIVE`, `TOO_MANY_DECIMALS`, `AMOUNT_OUT_OF_RANGE`) | — |
| `lines[].discount_amount` | number \| string | No | Debe ser `0` | — |
| `lines[].tax_amount` | number \| string | No | Debe ser `0` | — |
| `lines[].lot_number` | string \| null | No | 1–120 caracteres; se recortan los espacios de los extremos; vacío o solo espacios → `422`; más de 120 → `422`. Opcional: con él, Inventory descuenta de ese lote al confirmar; sin él, descuenta automáticamente del lote que vence primero (FEFO). Ver [ficha 11](#11-post-companiescompany_idsalessale_idconfirmation) | Lotes del producto en Inventory |

Campos **rechazados** con `422` si se envían: `operation_date`, `due_date`, `customer_payment_condition_id`, `payment_condition_code_snapshot`, `payment_terms_days_snapshot` y `lines[].unit_price`.

```json
{
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "observations": "Venta mostrador",
  "lines": [
    {
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "quantity": "2"
    }
  ]
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
    "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
    "observations": "Venta mostrador",
    "lines": [
      {
        "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
        "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
        "quantity": "2"
      }
    ]
  }'
```

Respuesta `201` (`SaleResponse` con `lines`; valores ilustrativos):

```json
{
  "id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Venta mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:50:00Z",
  "updated_at": "2026-10-19T15:50:00Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2.0000",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0.00",
      "tax_amount": "0.00",
      "subtotal": "1600.00",
      "total": "1600.00",
      "created_at": "2026-10-19T15:50:00Z",
      "updated_at": "2026-10-19T15:50:00Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

Reglas de negocio (verificadas en el código):

- Cliente: exactamente uno de `company_customer_id`, `person_identity_id` u `organization_identity_id` (ninguno → `422 CUSTOMER_REQUIRED`; más de uno → `422 CUSTOMER_REFERENCE_AMBIGUOUS`). Con la persona o la organización, o con un cliente `INACTIVE`, Sales pide a Commercial Relationship con su identidad técnica ([CR 80](commercial-relationship.md#80-post-companiescompany_idcompany-customersensure)) que lo deje activo: si no era cliente lo registra con código `CLI-<número de documento>` y su nombre completo o razón social; si estaba inactivo lo reactiva. La venta guarda ese `company_customer_id`. Identidad inexistente o la organización de la propia empresa → `422` (`PERSON_IDENTITY_NOT_FOUND`, `ORGANIZATION_IDENTITY_NOT_FOUND`, `SELF_RELATIONSHIP_NOT_ALLOWED`); identidad inactiva → `409` (`PERSON_IDENTITY_INACTIVE`, `ORGANIZATION_IDENTITY_INACTIVE`). Confirmar la venta no reactiva: un cliente inactivo al confirmar → `409 CUSTOMER_NOT_ELIGIBLE`.
- Todo o nada (desde la regla D29): si el borrador falla después de registrar o reactivar el cliente (por ejemplo, un medio de pago o una línea inválidos), Sales lo deshace en Commercial Relationship: el cliente registrado se borra y el reactivado vuelve a quedar inactivo. Un cliente que ya estaba activo no se toca. El error del paso que falló lleva `rollback` (`complete`, `undone`, `kept`) y su mensaje termina en «Se deshizo lo que esta solicitud alcanzó a crear o cambiar: no quedó ningún registro guardado.»; si no se pudo deshacer, en «No se pudo deshacer todo; quedó guardado: …», y `kept` nombra el cliente. Una caída pasajera de Commercial Relationship se reintenta (3 intentos) antes de fallar.
- Referencias: una referencia inexistente, de otra empresa o incoherente (presentación de otro producto) → `422 SALES.VALIDATION_ERROR`; una referencia existente pero no utilizable (cliente bloqueado, producto no vendible o sin control de inventario, presentación inactiva, método de pago inactivo, lista no aplicable, sin precio vigente, otra moneda) → `409 SALES.REFERENCES_NOT_ELIGIBLE`. Si hay ambas clases, se informa el `422`.
- Precio: una sola resolución por venta en Commercial Relationship; solo se acepta un precio explícito de la presentación (`PRICE_LIST_ITEM`). Sin precio vigente → `409`.
- Importes: `subtotal = quantity × unit_price`; `total = subtotal` (sin descuentos ni impuestos).
- Los *snapshots* de cliente, producto y presentación se capturan al crear o modificar; se vuelven a validar al confirmar.

Errores: `403 FORBIDDEN` / `BRANCH_ACCESS_DENIED` / `OPERATIONAL_ACCESS_DENIED`; `404 NOT_FOUND`; `409 REFERENCES_NOT_ELIGIBLE`; `422 VALIDATION_ERROR` con `errors[].code` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`, `LINES_LIMIT_EXCEEDED`, `QUANTITY_NOT_POSITIVE`, `TOO_MANY_DECIMALS`, `AMOUNT_OUT_OF_RANGE`, `UNIT_PRICE_NOT_ALLOWED`, `OPERATION_DATE_NOT_ALLOWED`, `PAYMENT_CONDITION_NOT_ALLOWED`…); `503 DEPENDENCY_UNAVAILABLE` (`dependency`: `database`, `operational-context`, `commercial-relationship`, `product-catalog`, `party-identity`, `inventory`, `keycloak`).

Dependencias: Operational Context (acceso), Commercial Relationship (cliente, productos, presentaciones, precio), Party Identity (identificación del cliente), Payment Reference (método de pago), Audit (evento).

### 4. `GET /companies/{company_id}/sales`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales` |
| Permiso | `perm:sales:sales:read` |

| Parámetro | Dónde | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | Membresía | [company_id](../parametros/company-id.md) |
| `page`, `page_size` | query | integer | No | 1–100, por defecto 20 | — |
| `status` | query | string | No | `DRAFT`, `CONFIRMED` o `CANCELLED` | — |
| `branch_id` | query | UUID | No | — | [branch_id](../parametros/branch-id.md) |
| `company_customer_id` | query | UUID | No | — | [company_customer_id](../parametros/customer-id.md) |
| `operation_date_from`, `operation_date_to` | query | date | No | — | — |
| `number` | query | string | No | 1–80 caracteres; número de documento | `number` de una venta confirmada |
| `include_lines` | query | boolean | No | Por defecto `false` | `true` trae las líneas de cada venta de la página (leídas en una sola consulta) |

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales?status=CONFIRMED&branch_id=7c9e6679-7425-40de-944b-e07fc1f90ae7&page_size=20&include_lines=true' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`SalePage`): `items[]` de `SaleResponse`, más `page`, `page_size`, `total_records`, `total_pages`. Sin `include_lines` (o con `false`) cada venta trae `lines: null`; con `include_lines=true` trae sus líneas (`SaleDetailResponse`). Los nombres de empresa, sucursal, usuarios y listas de precios se leen una vez por página. Con `read-profitability` cada venta incluye `has_unknown_cost`. Orden de la lista: `operation_date` descendente, `created_at` descendente e `id` (verificado en el repositorio).

Ejemplo de respuesta `200` (`SalePage` con `include_lines=true`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "company_name": "Droguería Ficticia S.A.S.",
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "PPAL",
      "branch_name": "Sede Principal",
      "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
      "customer_name_snapshot": "Ana Pérez",
      "customer_identification_snapshot": "CC 1012345678",
      "customer_payment_condition_id": null,
      "payment_condition_code_snapshot": "CASH",
      "payment_terms_days_snapshot": 0,
      "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
      "payment_method_code_snapshot": "CASH",
      "payment_method_name_snapshot": "Efectivo",
      "due_date": "2026-10-19",
      "sale_sequence_id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f",
      "number": "V-000123",
      "sequence_value": 123,
      "status": "CONFIRMED",
      "operation_date": "2026-10-19",
      "currency_code": "COP",
      "observations": "Entrega en mostrador",
      "subtotal": "1600.00",
      "discount_total": "0.00",
      "tax_total": "0.00",
      "total": "1600.00",
      "has_unknown_cost": false,
      "inventory_operation_id": "3d4e5f6a-7b8c-4d9e-8f0a-1b2c3d4e5f6a",
      "inventory_operation_description": "Salida del inventario por la venta",
      "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "created_by_name": "Operario Ficticio",
      "cancelled_by_user_id": null,
      "cancelled_by_name": null,
      "cancelled_at": null,
      "cancellation_reason": null,
      "pending_operation_id": null,
      "pending_operation_type": null,
      "version": 1,
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "lines": [
        {
          "id": "ce488045-ed3f-4b6c-81d2-68ee8c3fe7a0",
          "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
          "sale_number": "V-000123",
          "line_number": 1,
          "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
          "product_code_snapshot": "PRD-0001",
          "product_name_snapshot": "Acetaminofén 500 mg",
          "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
          "presentation_code_snapshot": "UN",
          "presentation_name_snapshot": "Unidad",
          "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
          "price_list_name": "Lista General",
          "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
          "price_source": "PRICE_LIST_ITEM",
          "price_list_requested": false,
          "base_quantity_factor_snapshot": "1.00000000",
          "unit_code_snapshot": "UN",
          "quantity": "2",
          "base_quantity": "2.0000",
          "unit_price": "800.00",
          "discount_amount": "0",
          "tax_amount": "0",
          "subtotal": "1600.00",
          "total": "1600.00",
          "unit_cost_snapshot": "500.00",
          "cost_total": null,
          "cost_known": true,
          "gross_margin_amount": "600.00",
          "gross_margin_percentage": "37.50",
          "created_at": "2026-10-19T15:04:05Z",
          "updated_at": "2026-10-19T15:04:05Z",
          "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
          "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
        }
      ]
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 5. `GET /companies/{company_id}/sales/{sale_id}`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}`; permiso `perm:sales:sales:read`. `sale_id` es el `id` devuelto al crear o listar.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `SaleResponse` **con `lines`** (y, con `read-profitability`, costo y margen por línea). `404 SALES.NOT_FOUND` si no existe, es de otra empresa o el usuario no tiene membresía.

Ejemplo de respuesta `200` (`SaleResponse`; valores ilustrativos):

```json
{
  "id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f",
  "number": "V-000123",
  "sequence_value": 123,
  "status": "CONFIRMED",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "has_unknown_cost": false,
  "inventory_operation_id": "3d4e5f6a-7b8c-4d9e-8f0a-1b2c3d4e5f6a",
  "inventory_operation_description": "Salida del inventario por la venta",
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": "V-000123",
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "subtotal": "1600.00",
      "total": "1600.00",
      "unit_cost_snapshot": "500.00",
      "cost_total": null,
      "cost_known": true,
      "gross_margin_amount": "600.00",
      "gross_margin_percentage": "37.50",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 6. `PUT /companies/{company_id}/sales/{sale_id}`

| | |
|---|---|
| Clasificación | `WRITE` · solo en `DRAFT` |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}` |
| Permiso | `perm:sales:sales:update` |
| Alcance | Empresa + acceso a la sucursal actual y a la nueva |

Cuerpo (`SaleUpdateIn`, parcial; todos opcionales): `branch_id` (UUID), `company_customer_id`, `person_identity_id` u `organization_identity_id` (UUID; para cambiar el cliente, uno solo: más de uno → `422 CUSTOMER_REFERENCE_AMBIGUOUS`; se registra o se reactiva como al crear y, como al crear, se deshace si la edición falla después: todo o nada) y `payment_method_id` (UUID), que no admiten `null`; `observations` (≤ 2000; `null` la borra) y `version` (≥ 1, opcional). Rechaza campos adicionales y los campos prohibidos de la operación 3.

```json
{
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "observations": "Cliente recoge en tienda",
  "version": 1
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X PUT 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
    "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
    "observations": "Cliente recoge en tienda",
    "version": 1
  }'
```

Respuesta `200`: `SaleResponse` con `lines` y `version` incrementada. Reglas: cambiar de cliente o sucursal vuelve a validar referencias y a resolver precios de las líneas. Errores: `409 INVALID_STATUS` (no es `DRAFT`), `409 VERSION_CONFLICT`, `409 OPERATION_IN_PROGRESS`, `409 REFERENCES_NOT_ELIGIBLE`, `422`, `403`, `404`.

Ejemplo de respuesta `200` (`SaleResponse`; valores ilustrativos):

```json
{
  "id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "has_unknown_cost": false,
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "subtotal": "1600.00",
      "total": "1600.00",
      "unit_cost_snapshot": "500.00",
      "cost_total": null,
      "cost_known": true,
      "gross_margin_amount": "600.00",
      "gross_margin_percentage": "37.50",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 7. `POST /companies/{company_id}/sales/{sale_id}/details`

| | |
|---|---|
| Clasificación | `WRITE` · agrega una línea a un borrador |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/details` |
| Permiso | `perm:sales:sale_details:create` |

Cuerpo (`LineCreateIn`): los campos de `lines[]` de la operación 3 y `version` de la venta (≥ 1, opcional). Basta la presentación: `company_product_id` es opcional y, si se omite, se toma de ella (2026-12-06).

```json
{
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "price_list_id": null,
  "quantity": "3.5",
  "version": 2
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/details' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "price_list_id": null,
    "quantity": "3.5",
    "version": 2
  }'
```

Respuesta `201`: la **venta completa** (`SaleResponse` con `lines`) con la nueva línea y totales recalculados. Máximo 100 líneas por venta. Errores como en la operación 6.

Ejemplo de respuesta `201` (`SaleResponse`; valores ilustrativos):

```json
{
  "id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "has_unknown_cost": false,
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "subtotal": "1600.00",
      "total": "1600.00",
      "unit_cost_snapshot": "500.00",
      "cost_total": null,
      "cost_known": true,
      "gross_margin_amount": "600.00",
      "gross_margin_percentage": "37.50",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 8. `GET /companies/{company_id}/sales/{sale_id}/details`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/details`; permiso `perm:sales:sale_details:read`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/details' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: **array** de `SaleDetailResponse` (sin envoltura de paginación). `404` si la venta no está en el alcance.

Ejemplo de respuesta `200` (`None`; valores ilustrativos):

```json
[
  {
    "id": "cb3f20d2-d67f-4944-8a4d-97bc9aa54f94",
    "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
    "sale_number": "V-000123",
    "line_number": 1,
    "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
    "product_code_snapshot": "PRD-0001",
    "product_name_snapshot": "Acetaminofén 500 mg",
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "presentation_code_snapshot": "UN",
    "presentation_name_snapshot": "Unidad",
    "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
    "price_list_name": "Lista General",
    "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
    "price_source": "PRICE_LIST_ITEM",
    "price_list_requested": false,
    "base_quantity_factor_snapshot": "1.00000000",
    "unit_code_snapshot": "UN",
    "quantity": "2",
    "base_quantity": "2.0000",
    "unit_price": "800.00",
    "discount_amount": "0",
    "tax_amount": "0",
    "subtotal": "1600.00",
    "total": "1600.00",
    "unit_cost_snapshot": "500.00",
    "cost_total": null,
    "cost_known": true,
    "gross_margin_amount": "600.00",
    "gross_margin_percentage": "37.50",
    "created_at": "2026-10-19T15:04:05Z",
    "updated_at": "2026-10-19T15:04:05Z",
    "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
    "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
  }
]
```

### 9. `PUT /companies/{company_id}/sales/{sale_id}/details/{detail_id}`

`WRITE`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/details/{detail_id}`; permiso `perm:sales:sale_details:update`. `detail_id` es el `id` de la línea. Cuerpo (`LineUpdateIn`, parcial; todos opcionales): `company_product_id`, `company_product_presentation_id`, `quantity`, `discount_amount`, `tax_amount` (no admiten `null`), `price_list_id`, `lot_number` (número de lote, 1–120 caracteres recortados; vacío o más largo → `422`; `null` lo borra y la venta vuelve a descontar del lote que vence primero) y `version` (opcional); `unit_price` sigue rechazado. Cambia solo los campos enviados (producto, presentación, lista o cantidad) y vuelve a resolver el precio. Si se envía otra `company_product_presentation_id` sin `company_product_id`, el producto pasa a ser el de la nueva presentación (2026-12-06).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/details/f9b730a5-216e-4723-882a-387c3ae071ef' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
    "quantity": "2",
    "discount_amount": "0",
    "tax_amount": "0",
    "version": 1
  }'
```
Respuesta `200`: venta completa. Errores como en la operación 6.

Ejemplo de respuesta `200` (`SaleResponse`; valores ilustrativos):

```json
{
  "id": "f9b730a5-216e-4723-882a-387c3ae071ef",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "has_unknown_cost": false,
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "subtotal": "1600.00",
      "total": "1600.00",
      "unit_cost_snapshot": "500.00",
      "cost_total": null,
      "cost_known": true,
      "gross_margin_amount": "600.00",
      "gross_margin_percentage": "37.50",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 10. `DELETE /companies/{company_id}/sales/{sale_id}/details/{detail_id}`

`WRITE`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/details/{detail_id}?version=3`; permiso `perm:sales:sale_details:delete`. La versión va como **parámetro de consulta** `version` (opcional, ≥ 1; si se envía y no coincide → `409 VERSION_CONFLICT`).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS -X DELETE 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/details/f9b730a5-216e-4723-882a-387c3ae071ef?version=1' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: venta completa sin la línea; las líneas restantes **no** se renumeran y una línea nueva toma el menor número libre (verificado en el código). Errores: `409 INVALID_STATUS`, `VERSION_CONFLICT`, `OPERATION_IN_PROGRESS`; `404`.

Ejemplo de respuesta `200` (`SaleResponse`; valores ilustrativos):

```json
{
  "id": "f9b730a5-216e-4723-882a-387c3ae071ef",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "has_unknown_cost": false,
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "subtotal": "1600.00",
      "total": "1600.00",
      "unit_cost_snapshot": "500.00",
      "cost_total": null,
      "cost_known": true,
      "gross_margin_amount": "600.00",
      "gross_margin_percentage": "37.50",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 11. `POST /companies/{company_id}/sales/{sale_id}/confirmation`

| | |
|---|---|
| Clasificación | `HIGH_RISK` · asigna número consecutivo, fija la fecha de negocio y **descuenta existencias** en Inventory |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/confirmation` |
| Permiso | `perm:sales:sales:update` |
| Alcance | Empresa + acceso a la sucursal |
| Cabeceras | `Authorization`, `Content-Type: application/json`, **`Idempotency-Key`** (obligatoria; 1–150 caracteres ASCII imprimibles sin espacios) |

Cuerpo (`VersionIn`): `{"version": 3}`, con `version` opcional; se acepta `{}` o ningún cuerpo.

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/confirmation' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"version": 3}'
```

Respuesta `200`: `SaleResponse` con `status: "CONFIRMED"`, `number`, `sequence_value`, `sale_sequence_id`, `operation_date`, `due_date`, `inventory_operation_id` y, con `read-profitability`, los costos FIFO y márgenes por línea.

Ejemplo de respuesta `200` (`SaleResponse`; valores ilustrativos):

```json
{
  "id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f",
  "number": "V-000123",
  "sequence_value": 123,
  "status": "CONFIRMED",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "has_unknown_cost": false,
  "inventory_operation_id": "3d4e5f6a-7b8c-4d9e-8f0a-1b2c3d4e5f6a",
  "inventory_operation_description": "Salida del inventario por la venta",
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": "V-000123",
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "subtotal": "1600.00",
      "total": "1600.00",
      "unit_cost_snapshot": "500.00",
      "cost_total": null,
      "cost_known": true,
      "gross_margin_amount": "600.00",
      "gross_margin_percentage": "37.50",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

Secuencia verificada en el código:

1. Acceso a la sucursal; idempotencia (la clave queda ligada a la venta, al tipo de operación y al usuario); si hay una operación en curso, `409 OPERATION_IN_PROGRESS`; después, versión (si se envió).
2. Revalidación de cliente, productos, presentaciones y usuario operativo, y **nueva resolución del precio** con la intención original de cada línea. Si el precio, la lista o el ítem cambiaron → `409 SALES.PRICES_CHANGED` sin efectos: el frontend debe mostrar los nuevos precios y pedir confirmación de nuevo (la venta actualizada se obtiene con la operación 5).
3. Consulta informativa de existencias; la barrera real es Inventory. Sin existencias suficientes → `409 SALES.INSUFFICIENT_STOCK`; si Inventory rechaza por otra causa → `409 SALES.INVENTORY_REJECTED`.
4. Se busca la secuencia activa de la sucursal o, si no hay, de la empresa, para el período de la fecha del día en la zona horaria de la sucursal. Sin secuencia se crea la de la sucursal (`FV-<código>`, operación 24) y se sigue; solo si no se puede (su serie está desactivada o Operational Context no informa el código) → `409 SEQUENCE_NOT_CONFIGURED`. Agotada → `409 SEQUENCE_EXHAUSTED`.
5. Se registra la operación `CONFIRM` `PENDING`, se fijan `operation_date` y `due_date`, se congelan los *snapshots* y se envía la salida a Inventory con la clave = `id` de la operación.
6. Con la salida aplicada se copian los costos FIFO, se calcula el margen, se asigna el número y la venta pasa a `CONFIRMED`.

**Descuento por lote (FEFO)** (desde 2026-12-22): no hace falta indicar el lote. Cada línea sin `lot_number` se envía a Inventory como antes y este descuenta automáticamente del lote que vence primero (FEFO; los lotes sin fecha, al final) y, si no alcanza, sigue con el siguiente. La línea con `lot_number` lleva además esa clave e Inventory descuenta de ese lote. Si el lote no existe para el producto en la sucursal, la confirmación responde `409 SALES.INVENTORY_REJECTED` con `details.inventory_code: "LOT_NOT_FOUND"`; si el lote no tiene existencias suficientes, con `details.inventory_code: "LOT_INSUFFICIENT_STOCK"` (en `details.inventory_status`, el estado que dio Inventory). En los dos casos la operación `CONFIRM` queda `FAILED` y la venta sigue en `DRAFT`: corrija o quite el `lot_number` de la línea (operación 9) y confirme con una clave nueva.

Respuesta cuando el lote indicado no existe (`409`; valores ilustrativos, el resto de campos según el formato de error común):

```json
{
  "status": 409,
  "code": "SALES.INVENTORY_REJECTED",
  "detail": "Inventory rechazó la operación de la venta.",
  "details": {
    "inventory_code": "LOT_NOT_FOUND",
    "inventory_status": 422
  }
}
```

Otros errores: `422 SALES.SALE_WITHOUT_LINES` (borrador sin líneas), `422 IDEMPOTENCY_KEY_REQUIRED`, `409 IDEMPOTENCY_KEY_CONFLICT` (misma clave con otro cuerpo u otra venta), `409 INVALID_STATUS` (no es `DRAFT`), `409 VERSION_CONFLICT`, `409 OPERATION_NOT_APPLIED`, `503`. Si Inventory no responde, la operación queda `PENDING` y la venta con `pending_operation_id`: consulte la operación 13 o 14 hasta que el conciliador la resuelva; repetir la misma `Idempotency-Key` devuelve el mismo resultado.

Efectos secundarios: salida de inventario en la sucursal (Inventory), consumo de un número de la secuencia, evento de auditoría. **Nunca se consume un número sin confirmar la venta**: si la numeración falla tras aplicar la salida, el servicio pide el reverso (compensación).

### 12. `POST /companies/{company_id}/sales/{sale_id}/cancellation`

| | |
|---|---|
| Clasificación | `HIGH_RISK` · anula la venta y, si estaba confirmada, **revierte la salida de inventario** |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/cancellation` |
| Permiso | `perm:sales:sales:delete` |
| Cabeceras | `Authorization`, `Content-Type: application/json`, **`Idempotency-Key`** |

Cuerpo (`CancelIn`): `version` (≥ 1, opcional) y `reason` (obligatorio, sin espacios en blanco solos, ≤ 1000 caracteres).

```json
{
  "version": 4,
  "reason": "Cliente desistió de la compra"
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/cancellation' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Idempotency-Key: 31b95ed2-e521-4ee6-8e96-af1c71670acd' \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 4,
    "reason": "Cliente desistió de la compra"
  }'
```

Respuesta `200`: `SaleResponse` con `status: "CANCELLED"`, `cancelled_by_user_id`, `cancelled_at` y `cancellation_reason`. Una venta confirmada **conserva su `number`**.

Ejemplo de respuesta `200` (`SaleResponse`; valores ilustrativos):

```json
{
  "id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería Ficticia S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_customer_id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "customer_name_snapshot": "Ana Pérez",
  "customer_identification_snapshot": "CC 1012345678",
  "customer_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "due_date": "2026-10-19",
  "sale_sequence_id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f",
  "number": "V-000123",
  "sequence_value": 123,
  "status": "CANCELLED",
  "operation_date": "2026-10-19",
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "has_unknown_cost": false,
  "inventory_operation_id": "3d4e5f6a-7b8c-4d9e-8f0a-1b2c3d4e5f6a",
  "inventory_operation_description": "Salida del inventario por la venta",
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario Ficticio",
  "cancelled_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "cancelled_by_name": "Operario Ficticio",
  "cancelled_at": "2026-10-19T16:00:00Z",
  "cancellation_reason": "Solicitud del cliente",
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
      "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
      "sale_number": "V-000123",
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_name": "Lista General",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "price_source": "PRICE_LIST_ITEM",
      "price_list_requested": false,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "base_quantity": "2.0000",
      "unit_price": "800.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "subtotal": "1600.00",
      "total": "1600.00",
      "unit_cost_snapshot": "500.00",
      "cost_total": null,
      "cost_known": true,
      "gross_margin_amount": "600.00",
      "gross_margin_percentage": "37.50",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

Reglas: `DRAFT` → `CANCELLED` en una transacción local sin Inventory (la operación `CANCEL` queda `SUCCEEDED` como traza). `CONFIRMED` → operación `CANCEL` `PENDING`, reverso en Inventory de exactamente `inventory_operation_id` y después `CANCELLED`; si el reverso falla, la operación queda `FAILED` y la venta sigue `CONFIRMED`. La anulación no revalida cliente ni productos. Una venta ya `CANCELLED` → `409 INVALID_STATUS`. Errores: `422 REASON_REQUIRED`, `422 IDEMPOTENCY_KEY_REQUIRED`, `409 IDEMPOTENCY_KEY_CONFLICT`, `409 VERSION_CONFLICT`, `409 OPERATION_IN_PROGRESS`, `409 INVENTORY_REJECTED`, `403`, `404`, `503`.

### 13. `GET /companies/{company_id}/sales/{sale_id}/operations`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/operations`; permiso `perm:sales:sale_operations:read`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/operations' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: **array** de `OperationResponse`:

| Campo | Tipo | Significado |
|---|---|---|
| `id` | UUID | `operation_id`; es también la clave enviada a Inventory |
| `sale_id` | UUID | Venta |
| `operation_type` | `CONFIRM` \| `CANCEL` | Tipo |
| `status` | `PENDING` \| `SUCCEEDED` \| `FAILED` | Estado |
| `correlation_id` | UUID | Correlación con Inventory y Audit |
| `error_code`, `error_details` | string \| null, object \| null | Causa del fallo |
| `inventory_operation_id` | UUID \| null | Salida o reverso aplicado en Inventory |
| `started_at`, `updated_at`, `completed_at` | date-time | Tiempos |

```json
[
  {
    "id": "0b1c2d3e-4f5a-4b6c-8d7e-9f0a1b2c3d4e",
    "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
    "operation_type": "CONFIRM",
    "status": "SUCCEEDED",
    "correlation_id": "2f3e4d5c-6b7a-4899-8a1b-2c3d4e5f6a7b",
    "error_code": null,
    "error_details": null,
    "inventory_operation_id": "3c4d5e6f-7a8b-4c9d-8e0f-1a2b3c4d5e6f",
    "started_at": "2026-10-19T16:00:00Z",
    "updated_at": "2026-10-19T16:00:02Z",
    "completed_at": "2026-10-19T16:00:02Z"
  }
]
```

Úsalo para mostrar el estado de una confirmación o anulación que quedó `PENDING` (por ejemplo, si Inventory no respondió).

### 14. `GET /companies/{company_id}/sale-operations/{operation_id}`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-operations/{operation_id}`; permiso `perm:sales:sale_operations:read`. `operation_id` = `pending_operation_id` de la venta o `id` de la operación 13.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-operations/1741498a-d933-4d84-899c-9b85ba801695' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `OperationResponse`; `404` si no existe o es de otra empresa.

Ejemplo de respuesta `200` (`OperationResponse`; valores ilustrativos):

```json
{
  "id": "1741498a-d933-4d84-899c-9b85ba801695",
  "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "operation_type": "CONFIRM",
  "status": "SUCCEEDED",
  "correlation_id": "d725508d-77ec-4d78-8adc-933ea0debbda",
  "error_code": null,
  "error_details": null,
  "inventory_operation_id": null,
  "started_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "completed_at": null
}
```

### 15. `GET /companies/{company_id}/sales/{sale_id}/availability`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales/{sale_id}/availability`; permiso `perm:sales:sales:read`. Consulta a Inventory las existencias disponibles para las líneas de la venta en su sucursal, **sin reservar**.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales/9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a/availability' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200` (`AvailabilityResponse`):

```json
{
  "sale_id": "9d8c7b6a-5f4e-4d3c-8b2a-1f0e9d8c7b6a",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "all_available": false,
  "products": [
    {
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "line_numbers": [1, 3],
      "required_base_quantity": "5.5000",
      "available_base_quantity": "2.0000",
      "is_available": false
    }
  ]
}
```

Las líneas del mismo producto se suman (`line_numbers`). Útil antes de confirmar; la verificación definitiva la hace Inventory al confirmar. `503` con `dependency: inventory` si Inventory no responde.

### 16. `POST /companies/{company_id}/sale-sequences`

| | |
|---|---|
| Clasificación | `WRITE` · crea una secuencia de numeración y la deja activa |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences` |
| Permiso | `perm:sales:sale_sequences:create` |
| Alcance | Empresa (solo membresía) |

Cuerpo (`SequenceIn`; rechaza campos adicionales):

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| `branch_id` | UUID \| null | No | `null` = secuencia de la empresa; con valor, de esa sucursal |
| `series_code` | string | Sí | `^[A-Z0-9_-]{1,40}$` |
| `prefix` | string | Sí | ≤ 20; letras mayúsculas y dígitos con guiones internos `^[A-Z0-9]+(-[A-Z0-9]+)*$` (por ejemplo `FV-PPAL`) |
| `separator` | enum | Sí | `-`, `/`, `.`, `_` o cadena vacía |
| `initial_number` | integer | Sí | 1 a 10¹⁷ |
| `maximum_number` | integer \| null | No | 1 a 10¹⁸; ≥ contadores existentes |
| `number_length` | integer | Sí | 1 a 18 dígitos (relleno con ceros) |
| `reset_policy` | enum | Sí | `NEVER`, `YEARLY`, `MONTHLY` |

```json
{
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "series_code": "POS-CENTRO",
  "prefix": "V",
  "separator": "-",
  "initial_number": 1,
  "maximum_number": null,
  "number_length": 6,
  "reset_policy": "YEARLY"
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "series_code": "POS-CENTRO",
    "prefix": "V",
    "separator": "-",
    "initial_number": 1,
    "maximum_number": null,
    "number_length": 6,
    "reset_policy": "YEARLY"
  }'
```

Respuesta `201` (`SequenceResponse`; valores ilustrativos):

```json
{
  "id": "4d5e6f7a-8b9c-4d0e-8f1a-2b3c4d5e6f7a",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "document_kind": "SALE",
  "series_code": "POS-CENTRO",
  "prefix": "V",
  "separator": "-",
  "initial_number": 1,
  "maximum_number": null,
  "number_length": 6,
  "reset_policy": "YEARLY",
  "is_active": true,
  "version": 1,
  "created_at": "2026-10-19T15:00:00Z",
  "updated_at": "2026-10-19T15:00:00Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "counters": []
}
```

Reglas: **a lo sumo una secuencia activa** por empresa, sucursal (o ninguna) y tipo documental; crear otra activa en el mismo alcance → `409 SALES.SEQUENCE_ALREADY_ACTIVE`. `branch_id` debe ser de la empresa (`409 REFERENCES_NOT_ELIGIBLE` o `404`). Los `counters` (`period_key`, `current_number`, `next_number_preview`) aparecen a medida que se asignan números por período (`period_key` según `reset_policy`).

### 17. `GET /companies/{company_id}/sale-sequences`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences`; permiso `perm:sales:sale_sequences:read`. Sin parámetros de consulta.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200` (`SequenceList`): `{"items": [SequenceResponse, …]}` con sus contadores, ordenadas por creación.

### 18. `GET /companies/{company_id}/sale-sequences/{sequence_id}`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences/{sequence_id}`. `200` con `SequenceResponse`; `404`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`SequenceResponse`; valores ilustrativos):

```json
{
  "id": "d9cd7378-6b8f-4e54-8171-39db2f8ebfe1",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "document_kind": "SALE",
  "series_code": "POS-01",
  "prefix": "V",
  "separator": "-",
  "initial_number": 1,
  "maximum_number": 999999,
  "number_length": 6,
  "reset_policy": "NEVER",
  "is_active": true,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "counters": [
    {
      "period_key": "2026",
      "current_number": 123,
      "next_number_preview": "V-000124"
    }
  ]
}
```

### 19. `PUT /companies/{company_id}/sale-sequences/{sequence_id}`

`WRITE`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences/{sequence_id}`; permiso `perm:sales:sale_sequences:update`. Cuerpo (`SequenceUpdateIn`, parcial): los campos de la operación 16, todos opcionales (`series_code`, `prefix`, `separator`, `initial_number`, `number_length`, `reset_policy` no admiten `null`), y `version` (opcional). Regla: tras el primer número asignado son **inmutables** `prefix`, `separator`, `number_length`, `series_code`, `reset_policy`, `initial_number` y `branch_id` → `409 SALES.SEQUENCE_IN_USE`; `maximum_number` puede cambiar si no queda por debajo de ningún contador. Los contadores no se modifican por la API.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "series_code": "POS-01",
    "prefix": "V",
    "separator": "-",
    "initial_number": 1,
    "maximum_number": 999999,
    "number_length": 6,
    "reset_policy": "NEVER",
    "version": 1
  }'
```
Respuesta `200`; errores `409 VERSION_CONFLICT`, `SEQUENCE_IN_USE`, `422`, `404`.

Ejemplo de respuesta `200` (`SequenceResponse`; valores ilustrativos):

```json
{
  "id": "d9cd7378-6b8f-4e54-8171-39db2f8ebfe1",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "document_kind": "SALE",
  "series_code": "POS-01",
  "prefix": "V",
  "separator": "-",
  "initial_number": 1,
  "maximum_number": 999999,
  "number_length": 6,
  "reset_policy": "NEVER",
  "is_active": true,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "counters": [
    {
      "period_key": "2026",
      "current_number": 123,
      "next_number_preview": "V-000124"
    }
  ]
}
```

### 20. `POST /companies/{company_id}/sale-sequences/{sequence_id}/deactivate`

`HIGH_RISK`: sin secuencia activa aplicable, la confirmación crea la automática `FV-<código>` de la sucursal; si la desactivada es justamente esa, las confirmaciones fallan con `409 SEQUENCE_NOT_CONFIGURED`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences/{sequence_id}/deactivate`; permiso `perm:sales:sale_sequences:update`. Cuerpo `{"version": 1}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```
Respuesta `200` con `is_active: false`.

Ejemplo de respuesta `200` (`SequenceResponse`; valores ilustrativos):

```json
{
  "id": "d9cd7378-6b8f-4e54-8171-39db2f8ebfe1",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "document_kind": "SALE",
  "series_code": "POS-01",
  "prefix": "V",
  "separator": "-",
  "initial_number": 1,
  "maximum_number": 999999,
  "number_length": 6,
  "reset_policy": "NEVER",
  "is_active": true,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "counters": [
    {
      "period_key": "2026",
      "current_number": 123,
      "next_number_preview": "V-000124"
    }
  ]
}
```

### 21. `POST /companies/{company_id}/sale-sequences/{sequence_id}/reactivate`

`WRITE`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences/{sequence_id}/reactivate`; permiso `perm:sales:sale_sequences:update`. Cuerpo `{"version": 2}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```
Respuesta `200` con `is_active: true`; `409 SEQUENCE_ALREADY_ACTIVE` si ya hay otra activa en el mismo alcance.

Ejemplo de respuesta `200` (`SequenceResponse`; valores ilustrativos):

```json
{
  "id": "d9cd7378-6b8f-4e54-8171-39db2f8ebfe1",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "document_kind": "SALE",
  "series_code": "POS-01",
  "prefix": "V",
  "separator": "-",
  "initial_number": 1,
  "maximum_number": 999999,
  "number_length": 6,
  "reset_policy": "NEVER",
  "is_active": true,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "counters": [
    {
      "period_key": "2026",
      "current_number": 123,
      "next_number_preview": "V-000124"
    }
  ]
}
```

### 22. `GET /companies/{company_id}/sales-aggregates/by-product`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales-aggregates/by-product` |
| Permiso | `perm:sales:sales:read` (no incluye costos: `read-profitability` no cambia la respuesta) |

| Parámetro | Tipo | Obligatorio | Validación |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | `date_to` ≥ `date_from` (`INVALID_DATE_RANGE`); ≤ 1 096 días (`PERIOD_TOO_LONG`) |
| `branch_id` | UUID, repetible | No | Máx. 100; sin él, toda la empresa |
| `order_by` | `quantity_base` \| `amount` \| `sales_count` | No (`quantity_base`) | `sales_count` ordena por ventas en que aparece el producto (en empate, por importe) |
| `limit` | integer | No (20) | 1–100 |
| `include_presentations` | boolean | No (`false`) | Desglose por presentación |
| `category_name` | string (1–120) | No | Inicio de palabra: solo los productos cuya ficha global está en una categoría en cuyo nombre ese texto empieza una palabra o en sus subcategorías (sin distinguir tildes ni mayúsculas; `tos` no encuentra «Alimentos»); `totals` pasa a ser el de esas líneas y las ventas que tienen alguna; un nombre sin coincidencias devuelve listas vacías. Las categorías de cada producto se guardan 10 minutos |
| `include_sellers` | boolean | No (`false`) | Desglose por vendedor en `sellers[]`: `seller_user_id`, `seller_name`, `seller_document`, `quantity_base`, `amount`, `sales_count`, de más a menos ventas. El vendedor es el guardado en la venta o, si no tiene, quien la registró |
| `include_branches` | boolean | No (`false`) | Desglose por sucursal en `branches[]`: `branch_id`, `quantity_base`, `amount`, `sales_count`, de mayor a menor importe. Con `include_presentations`, cada presentación trae también sus `branches[]` y, si se pidió `include_sellers`, cada una de esas sucursales trae sus `sellers[]` (sin `include_branches`, los `sellers[]` van en la presentación); todo con `quantity` en la unidad de la presentación. Cada presentación trae además su `sales_count`. Cada producto trae además, siempre, `first_sale_date`, `last_sale_date`, `customers_count` (clientes distintos: el cliente de la empresa o, en lo importado, su identificación) y `returned_quantity_base` (unidades base devueltas en el período, ya descontadas) |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales-aggregates/by-product?date_from=2026-10-01&date_to=2026-10-19' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`ByProductOut`; valores ilustrativos):

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "branch_ids": [],
  "sales_status": "CONFIRMED",
  "order_by": "quantity_base",
  "items": [
    {
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code": "PRD-0001",
      "product_name": "Acetaminofén 500 mg",
      "currency_code": "COP",
      "quantity_base": "1200.0000",
      "amount": "960000.00",
      "sales_count": 85,
      "presentations": [
        {
          "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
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
    {"currency_code": "COP", "amount": "4350000.00", "sales_count": 310}
  ]
}
```

Reglas: solo ventas `CONFIRMED` con `operation_date` en el período (las anuladas se excluyen por su estado actual; los borradores nunca cuentan). `quantity_base` = Σ `quantity × base_quantity_factor_snapshot`; `amount` = Σ (`subtotal − discount_amount`). `totals` cubre todas las ventas efectivas del alcance, no solo las filas devueltas. Lo consume Business Reporting.

### 23. `GET /companies/{company_id}/sales-aggregates/by-branch`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales-aggregates/by-branch`; permiso `perm:sales:sales:read`. Parámetros: `date_from`, `date_to` (obligatorios; mismas reglas) y `branch_id` repetible.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales-aggregates/by-branch?date_from=2026-10-01&date_to=2026-10-19' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200` (`ByBranchOut`): `items[]` con `branch_id`, `currency_code`, `sales_count`, `total_amount` (Σ `total`), y `totals[]` por moneda. Una sucursal sin ventas efectivas **no aparece**.

Ejemplo de respuesta `200` (`ByBranchOut`; valores ilustrativos):

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "branch_ids": [
    "7c9e6679-7425-40de-944b-e07fc1f90ae7"
  ],
  "sales_status": "CONFIRMED",
  "items": [
    {
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "currency_code": "COP",
      "sales_count": 5,
      "total_amount": "1600.00"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "sales_count": 5,
      "total_amount": "1600.00"
    }
  ]
}
```

### 24. `POST /companies/{company_id}/sale-sequences:ensure-branch`

| | |
|---|---|
| Clasificación | `WRITE` |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences:ensure-branch` |
| Permiso | `perm:sales:sale_sequences:create` |
| Alcance | Membresía `ACTIVE` en la empresa, o la identidad técnica de Operational Context |

Deja numeración de ventas a una sucursal. Si la sucursal ya tiene una secuencia activa, o la empresa tiene una para todas sus sucursales, no crea nada y responde `200` con esa (`ALREADY_EXISTS`): las secuencias creadas a mano conservan su prioridad. Si no hay ninguna, crea `FV-<código de la sucursal>` (código y prefijo iguales, separador `-`, 6 dígitos, sin reinicio, sin máximo) y responde `201` (`CREATED`). Es numeración **interna**: no lleva resolución de facturación de la DIAN (prefijo, rango y vigencia autorizados), que queda pendiente para la facturación electrónica. La llama Operational Context al crear una sucursal; también la usa la confirmación cuando falta numeración.

También acepta la identidad técnica de Operational Context (token `client_credentials` del cliente `operational-context-service`, configurable con `NUMBERING_TECHNICAL_CLIENT_ID`), que usa el alta de una empresa (`POST /companies:onboard`) para dejar numeración a la sede principal cuando quien la da de alta todavía no es miembro. A esa identidad no se le exige membresía, la secuencia queda con su `sub` en `created_by` y la auditoría va sin `application_user_id`. Cualquier otra cuenta de servicio recibe `403`.

Cuerpo (`SequenceEnsureIn`): `branch_id` (UUID, obligatorio).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences:ensure-branch' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7"
  }'
```

Ejemplo de respuesta `201` (`SequenceEnsureResponse`; valores ilustrativos):

```json
{
  "result": "CREATED",
  "sequence": {
    "id": "4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b",
    "company_id": "550e8400-e29b-41d4-a716-446655440000",
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "document_kind": "SALE",
    "series_code": "FV-PPAL",
    "prefix": "FV-PPAL",
    "separator": "-",
    "initial_number": 1,
    "maximum_number": null,
    "number_length": 6,
    "reset_policy": "NEVER",
    "is_active": true,
    "version": 1,
    "created_at": "2026-11-24T15:04:05Z",
    "updated_at": "2026-11-24T15:04:05Z",
    "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
    "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
    "counters": []
  }
}
```

Errores: `422 VALIDATION_ERROR` con `BRANCH_NOT_FOUND` (sucursal de otra empresa o inexistente); `409 REFERENCES_NOT_ELIGIBLE` con `BRANCH_INACTIVE`; `409 SEQUENCE_IN_USE` si la serie `FV-<código>` existe pero alguien la desactivó (no se vuelve a crear); `409 SEQUENCE_NOT_CONFIGURED` si Operational Context no informa un código de sucursal utilizable. Si el alta de la sucursal falla después (todo o nada, desde la regla D29), Operational Context descarta la secuencia que esta operación creó con la operación 25.

### 25. `DELETE /companies/{company_id}/sale-sequences/{sequence_id}`

| | |
|---|---|
| Clasificación | `HIGH_RISK` |
| URL | `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sale-sequences/{sequence_id}` |
| Permiso | `perm:sales:sale_sequences:create` |
| Alcance | Membresía `ACTIVE` en la empresa, o la identidad técnica de Operational Context |

Descarta (borra) una secuencia recién creada que nunca se usó. La llama Operational Context, con el token de quien creó la sucursal, para deshacer el alta de una sucursal que falló después de dejarle numeración con la operación 24 (todo o nada, desde la regla D29). Solo se borra si la creó el mismo usuario, sigue en `version` 1 y nunca numeró una venta: sin contadores y sin ventas que la referencien. Una secuencia usada nunca se borra; además de la aplicación, lo impide la base de datos (disparador `tr_sale_sequences_no_delete`, migración `0005`). Queda el evento de auditoría `DELETE_SALE_SEQUENCE` con los valores previos. Sin cuerpo.

También acepta la identidad técnica de Operational Context (`operational-context-service`), que usa el alta de una empresa para deshacer la numeración de la sede principal: solo descarta las secuencias que esa misma identidad creó, sin exigir membresía. Cualquier otra cuenta de servicio recibe `403`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X DELETE 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sale-sequences/4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `204` sin cuerpo.

Errores: `404 NOT_FOUND` si la secuencia no existe en la empresa (Operational Context lo toma como ya deshecho); `409 SEQUENCE_DISCARD_NOT_ALLOWED` si la creó otro usuario, cambió (por ejemplo, se desactivó) o ya numeró alguna venta.

### 26. `GET /companies/{company_id}/sales-aggregates/by-seller`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales-aggregates/by-seller`; permiso `perm:sales:sales:read` y membresía en la empresa. Ranking de vendedores por número de ventas (en empate, por importe neto), con sus productos principales. El vendedor es `seller_user_id` o, si la venta no lo tiene (ventas hechas en SIO), quien la registró (`created_by_user_id`); sin ninguno, se agrupa por el nombre guardado en la venta. Solo ventas `CONFIRMED` por `operation_date`; las devoluciones restan al vendedor de la venta original en la fecha de la devolución. Lo usa el reporte de ventas por empleado de [Business Reporting](business-reporting.md#13-get-companiescompany_idreportssales-by-employee).

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Mismas reglas que la operación 22 (máximo 1 096 días) |
| `branch_id` | UUID (repetible, máx. 100) | No | Solo esas sucursales |
| `limit` | integer | No (`20`) | 1–100 vendedores |
| `products_limit` | integer | No (`10`) | 0–100 productos por vendedor, de más a menos ventas (en empate, por importe); `0` no los trae |
| `include_presentations` | boolean | No (`false`) | Desglose por presentación de cada producto |
| `include_branches` | boolean | No (`false`) | Ventas y total por sucursal de cada vendedor |
| `include_branch_products` | boolean | No (`false`) | Con `include_branches`, cada sucursal trae `products[]`: los `products_limit` productos que el vendedor más vendió allí (sin presentaciones) |

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales-aggregates/by-seller?date_from=2026-10-01&date_to=2026-10-31&products_limit=1&include_branches=true' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`BySellerOut`; valores ilustrativos). `amount` es el neto de las líneas (Σ `subtotal − discount_amount`, sin impuestos); `total_amount`, Σ `total` de las ventas (con impuestos); `products_count`, productos distintos; `totals[].sellers_count`, vendedores distintos del alcance. Sin costos ni márgenes.

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-31",
  "branch_ids": [],
  "sales_status": "CONFIRMED",
  "order_by": "sales_count",
  "items": [
    {
      "seller_user_id": "9b2c4e6a-1d3f-4a5b-8c7d-0e1f2a3b4c5d",
      "seller_name": "ANA GÓMEZ",
      "seller_document": "1000000001",
      "currency_code": "COP",
      "sales_count": 1336,
      "amount": "20179505.08",
      "total_amount": "21008719.00",
      "products_count": 711,
      "products": [
        {
          "company_product_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
          "product_code": "A-001",
          "product_name": "Agua sin gas 620 ml",
          "currency_code": "COP",
          "quantity_base": "120.0000",
          "amount": "168067.20",
          "sales_count": 85,
          "presentations": null,
          "sellers": null
        }
      ],
      "branches": [
        {
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "sales_count": 1336,
          "total_amount": "21008719.00"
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
      "sellers_count": 30
    }
  ]
}
```

### 27. `GET /companies/{company_id}/sales-aggregates/by-status`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales-aggregates/by-status`; permiso `perm:sales:sales:read` y membresía en la empresa. Resumen de las ventas por **estado actual**: siempre los tres estados y en este orden, `DRAFT`, `CONFIRMED` y `CANCELLED`, aunque alguno tenga 0 ventas.

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `date_from` | date | No | Desde esa `operation_date` (incluida); sin ella, sin límite |
| `date_to` | date | No | Hasta esa `operation_date` (incluida); no puede ser anterior a `date_from` (`422 INVALID_DATE_RANGE`) |
| `branch_id` | UUID (repetible) | No | Solo esas sucursales |
| `latest` | integer (0–50) | No (`50`) | Ventas más recientes por estado en `latest[]`; `0` deja solo el resumen |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales-aggregates/by-status?latest=1' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`ByStatusOut`): por estado, `sales_count`, `first_operation_date` y `last_operation_date`, `totals[]` por moneda (Σ `subtotal`, `discount_total`, `tax_total` y `total`) y `latest[]` con la cabecera de las más recientes (por `operation_date` y creación, descendente; sin líneas). Las devoluciones no cambian el estado ni los importes de la venta. `sales_count` de la raíz suma los tres estados.

Ejemplo de respuesta `200` (`ByStatusOut`; valores ilustrativos):

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": null,
  "date_to": null,
  "branch_ids": [],
  "latest_limit": 1,
  "sales_count": 312,
  "statuses": [
    {
      "status": "DRAFT",
      "sales_count": 2,
      "first_operation_date": "2026-10-18",
      "last_operation_date": "2026-10-19",
      "totals": [
        {
          "currency_code": "COP",
          "sales_count": 2,
          "subtotal": "42000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "42000.00"
        }
      ],
      "latest": [
        {
          "id": "b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d51",
          "number": null,
          "status": "DRAFT",
          "operation_date": "2026-10-19",
          "created_at": "2026-10-19T15:02:11Z",
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "customer_name": "CONSUMIDOR FINAL",
          "customer_identification": "222222222222",
          "seller_name": "Ana Pérez",
          "payment_method_name": null,
          "currency_code": "COP",
          "subtotal": "18000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "18000.00",
          "cancelled_at": null,
          "cancellation_reason": null
        }
      ]
    },
    {
      "status": "CONFIRMED",
      "sales_count": 305,
      "first_operation_date": "2026-01-02",
      "last_operation_date": "2026-10-19",
      "totals": [
        {
          "currency_code": "COP",
          "sales_count": 305,
          "subtotal": "4410000.00",
          "discount_total": "60000.00",
          "tax_total": "0.00",
          "total": "4350000.00"
        }
      ],
      "latest": [
        {
          "id": "c2d3e4f5-a6b7-4c8d-9e0f-1a2b3c4d5e62",
          "number": "FV-PPAL-000305",
          "status": "CONFIRMED",
          "operation_date": "2026-10-19",
          "created_at": "2026-10-19T14:40:03Z",
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "customer_name": "CONSUMIDOR FINAL",
          "customer_identification": "222222222222",
          "seller_name": "Luis Gómez",
          "payment_method_name": "Efectivo",
          "currency_code": "COP",
          "subtotal": "12500.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "12500.00",
          "cancelled_at": null,
          "cancellation_reason": null
        }
      ]
    },
    {
      "status": "CANCELLED",
      "sales_count": 5,
      "first_operation_date": "2026-03-11",
      "last_operation_date": "2026-10-12",
      "totals": [
        {
          "currency_code": "COP",
          "sales_count": 5,
          "subtotal": "95000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "95000.00"
        }
      ],
      "latest": [
        {
          "id": "d3e4f5a6-b7c8-4d9e-8f0a-2b3c4d5e6f73",
          "number": "FV-PPAL-000298",
          "status": "CANCELLED",
          "operation_date": "2026-10-12",
          "created_at": "2026-10-12T10:15:40Z",
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "customer_name": "CONSUMIDOR FINAL",
          "customer_identification": "222222222222",
          "seller_name": "Ana Pérez",
          "payment_method_name": "Efectivo",
          "currency_code": "COP",
          "subtotal": "21000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "21000.00",
          "cancelled_at": "2026-10-12T10:31:02Z",
          "cancellation_reason": "Cliente desistió de la compra"
        }
      ]
    }
  ]
}
```

### 28. `GET /companies/{company_id}/sales-aggregates/performance`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales-aggregates/performance`; permiso `perm:sales:sales:read` y membresía en la empresa. Rendimiento de ventas y **ticket promedio** por grupo y moneda, para el contrato analítico P1 de Business Reporting. Solo ventas `CONFIRMED` por `operation_date` (las anuladas no cuentan); las devoluciones cuentan por **su** fecha, en la sucursal de la devolución, y se atribuyen al vendedor y al cajero de la venta original. Sin paginación (los grupos son pocos).

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Fechas de operación incluidas; máximo 1 096 días (`422 PERIOD_TOO_LONG`); invertidas → `422 INVALID_DATE_RANGE` |
| `group_by` | string | No (`seller`) | `seller`, `branch`, `seller_branch`, `cashier` o `cashier_branch` |
| `branch_id` | UUID (repetible, máx. 100) | No | Solo esas sucursales |
| `seller_user_id` | UUID (repetible, máx. 100) | No | Solo las ventas de ese vendedor (`seller_user_id` o, si la venta no lo tiene, quien la registró) y las devoluciones de esas ventas. Las importadas solo con el nombre del vendedor no coinciden |
| `cashier_user_id` | UUID (repetible, máx. 100) | No | Solo las ventas de ese cajero y las devoluciones de esas ventas. Con `seller_user_id`, las que cumplen los dos |

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales-aggregates/performance?date_from=2026-10-01&date_to=2026-10-31&group_by=seller' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Solo un vendedor, por sucursal:

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales-aggregates/performance?date_from=2026-10-01&date_to=2026-10-31&group_by=seller_branch&seller_user_id=9b2c4e6a-1d3f-4a5b-8c7d-0e1f2a3b4c5d' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`PerformanceOut`; valores ilustrativos; `definitions` recortado).

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-31",
  "branch_ids": [],
  "group_by": "seller",
  "seller_user_ids": [],
  "cashier_user_ids": [],
  "sales_status": "CONFIRMED",
  "definitions": {
    "average_ticket": "net_sales / valid_transaction_count (null sin ventas). Las devoluciones restan importe pero no transacciones."
  },
  "items": [
    {
      "seller_user_id": "9b2c4e6a-1d3f-4a5b-8c7d-0e1f2a3b4c5d",
      "seller_name": "ANA GÓMEZ",
      "seller_document": "1000000001",
      "branch_id": null,
      "cashier_user_id": null,
      "cashier_name": null,
      "cashier_document": null,
      "currency_code": "COP",
      "valid_transaction_count": 1336,
      "returns_count": 4,
      "gross_sales": "20870000.00",
      "discounts": "590000.00",
      "returns_amount": "100494.92",
      "net_sales": "20179505.08",
      "tax_amount": "829213.92",
      "total_amount": "21008719.00",
      "units_sold_base": "14250.0000",
      "products_count": 711,
      "average_ticket": "15104.42",
      "average_ticket_with_tax": "15725.09"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "valid_transaction_count": 20749,
      "returns_count": 61,
      "gross_sales": "513870000.00",
      "discounts": "14820000.00",
      "returns_amount": "2553020.51",
      "net_sales": "496496979.49",
      "tax_amount": "16414445.54",
      "total_amount": "512911425.03",
      "units_sold_base": "318400.0000",
      "products_count": 3120,
      "average_ticket": "23928.72",
      "average_ticket_with_tax": "24719.81"
    }
  ]
}
```

Reglas:

- Una fila por grupo y moneda; nunca se suman monedas. Las claves que no aplican al `group_by` van en `null`. Orden: `valid_transaction_count` descendente y luego las claves (moneda, vendedor o cajero, sucursal).
- **Vendedor**: `seller_user_id` de la venta o, si no tiene, quien la registró (`created_by_user_id`); sin ninguno (ventas importadas sin usuario en SIO), se agrupa por el nombre guardado y `seller_user_id` es `null`. **Cajero**: `cashier_user_id`; sin usuario, se agrupa por el nombre guardado (`cashier_user_id: null`); sin ninguno de los dos, un grupo con ambos en `null`. Nombre y documento son los guardados más recientes del período. SIO no registra terminal de punto de venta.
- `valid_transaction_count`: ventas `CONFIRMED` del período. `gross_sales`: Σ `subtotal` de las líneas; `discounts`: Σ `discount_amount`; `returns_amount`: neto sin impuestos de lo devuelto, `round((subtotal − discount_amount) × cantidad devuelta / cantidad, 2)` de la línea vendida; `net_sales = gross_sales − discounts − returns_amount`.
- `tax_amount`: Σ `tax_amount` de las líneas vendidas menos el impuesto prorrateado de lo devuelto (`tax_amount × cantidad devuelta / cantidad`). `total_amount`: Σ `total` de las ventas menos Σ `total` de las devoluciones.
- `average_ticket = net_sales / valid_transaction_count` (sin impuestos, tras descuentos y devoluciones) y `average_ticket_with_tax = total_amount / valid_transaction_count`; `null` si no hay ventas (por ejemplo, un período con solo devoluciones). `totals` usa la misma fórmula sobre todo el alcance: los tickets y `products_count` se recalculan, no se suman.
- `units_sold_base`: unidades base vendidas menos devueltas; `products_count`: productos distintos vendidos.

### 29. `GET /companies/{company_id}/sales-aggregates/profitability`

`READ`. URL `https://sio-sales-dev.onrender.com/api/v1/companies/{company_id}/sales-aggregates/profitability`; permisos `perm:sales:sales:read` **y** `perm:sales:sales:read-profitability`, y membresía en la empresa. Sin `read-profitability` responde `403 SALES.FORBIDDEN` (el mismo cuerpo genérico de cualquier permiso que falta; un no miembro recibe antes `404`). Rentabilidad y **margen bruto** sin impuestos, para el contrato analítico P1 de Business Reporting. Mismo alcance que la operación 28.

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Mismas reglas que la operación 28 |
| `group_by` | string | No (`product`) | `product` (una fila por producto y moneda) o `company` (una por moneda) |
| `branch_id` | UUID (repetible, máx. 100) | No | Solo esas sucursales |
| `company_product_id` | UUID (repetible, máx. 100) | No | Solo esos productos de la empresa (también en `totals`) |
| `page` | integer | No (`1`) | Página, desde 1 |
| `page_size` | integer | No (`100`) | 1–500 filas por página |

```bash
curl -sS 'https://sio-sales-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/sales-aggregates/profitability?date_from=2026-10-01&date_to=2026-10-31&group_by=product&page_size=1' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`ProfitabilityOut`; valores ilustrativos; `definitions` recortado).

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-31",
  "branch_ids": [],
  "company_product_ids": [],
  "group_by": "product",
  "sales_status": "CONFIRMED",
  "valuation_method": "FIFO",
  "cost_basis": "unit_cost_snapshot at sale time",
  "taxes_included": false,
  "definitions": {
    "gross_margin_amount": "net_sales_with_known_cost − cogs."
  },
  "page": 1,
  "page_size": 1,
  "total_records": 3120,
  "total_pages": 3120,
  "items": [
    {
      "company_product_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
      "product_code": "A-001",
      "product_name": "Agua sin gas 620 ml",
      "currency_code": "COP",
      "gross_sales": "7520000.00",
      "discounts": "120000.00",
      "returns_amount": "40000.00",
      "net_sales": "7360000.00",
      "cogs": "5520000.00",
      "net_sales_with_known_cost": "7360000.00",
      "gross_margin_amount": "1840000.00",
      "gross_margin_percent": "25.0000",
      "cost_coverage_percent": "100.0000",
      "lines_count": 4210,
      "unknown_cost_lines": 0,
      "units_sold_base": "5320.0000"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "gross_sales": "513870000.00",
      "discounts": "14820000.00",
      "returns_amount": "2553020.51",
      "net_sales": "496496979.49",
      "cogs": "371000000.00",
      "net_sales_with_known_cost": "495900000.00",
      "gross_margin_amount": "124900000.00",
      "gross_margin_percent": "25.1865",
      "cost_coverage_percent": "99.8798",
      "lines_count": 33410,
      "unknown_cost_lines": 12,
      "units_sold_base": "318400.0000"
    }
  ]
}
```

Reglas:

- Todo sin impuestos. `gross_sales`, `discounts`, `returns_amount` y `net_sales` como en la operación 28.
- `cogs`: Σ `cost_total` de las líneas vendidas con `cost_known` menos el `cost_total` guardado en la devolución de esas líneas (el costo de la venta). Costo FIFO que Inventory informó al vender (`unit_cost_snapshot`); no se revalúa.
- `net_sales_with_known_cost`: ventas netas (con sus devoluciones) de las líneas con costo conocido; `gross_margin_amount = net_sales_with_known_cost − cogs`; `gross_margin_percent = gross_margin_amount / net_sales_with_known_cost × 100` (4 decimales; `null` si el denominador es 0); `cost_coverage_percent = net_sales_with_known_cost / net_sales × 100` (`null` si `net_sales` es 0). Las líneas sin costo conocido quedan fuera de `cogs` y del margen y se cuentan en `unknown_cost_lines`.
- `product_code` y `product_name` son los guardados en la línea más reciente del período. Con `group_by=company`, `company_product_id`, `product_code` y `product_name` van en `null` y hay una fila por moneda.
- Orden por `net_sales` descendente (en empate, moneda y producto); `totals` cubre todo el alcance (no solo la página) con la misma fórmula. No hay `group_by=category`: Sales no conoce la categoría principal de cada producto; Business Reporting agrupa con Product Catalog.

## Errores frecuentes

| Respuesta | Causa | Qué hacer |
|---|---|---|
| `403 SALES.FORBIDDEN` | Sin permiso o token de cuenta de servicio | Revisar permisos del grupo |
| `403 SALES.BRANCH_ACCESS_DENIED` | Sucursal o empresa inactivas (ya no se exige asignación a la sucursal) | Ofrecer solo sucursales con `allowed: true` en `/me/operational-context` |
| `404 SALES.NOT_FOUND` | Sin membresía, venta de otra empresa o inexistente | Verificar `company_id` y `sale_id` |
| `409 SALES.VERSION_CONFLICT` | `version` enviada desactualizada | Recargar la venta y repetir, o enviar sin `version` |
| `409 SALES.INVALID_STATUS` | Escritura sobre una venta que no está en `DRAFT` (o anular una ya anulada) | Bloquear la edición en la interfaz |
| `409 SALES.OPERATION_IN_PROGRESS` | Hay una operación `PENDING` | Consultar la operación y esperar |
| `409 SALES.REFERENCES_NOT_ELIGIBLE` | Cliente, producto, presentación, método de pago o lista no utilizables | Mostrar el `detail`; elegir otra referencia |
| `409 SALES.PRICES_CHANGED` | El precio cambió entre el borrador y la confirmación | Recargar la venta, mostrar precios y volver a confirmar |
| `409 SALES.INSUFFICIENT_STOCK` / `INVENTORY_REJECTED` | Inventory no pudo aplicar la salida (con `details.inventory_code` `LOT_NOT_FOUND` o `LOT_INSUFFICIENT_STOCK` si falló el lote indicado en una línea) | Revisar disponibilidad (operación 15); corregir o quitar el `lot_number` de la línea |
| `409 SALES.SEQUENCE_NOT_CONFIGURED` / `SEQUENCE_EXHAUSTED` | La numeración automática de la sucursal está desactivada (o la sucursal no tiene código), o la secuencia se agotó | Reactivar o crear una secuencia (operaciones 16 a 21) |
| `409 SALES.SEQUENCE_DISCARD_NOT_ALLOWED` | Descartar una secuencia de otro usuario, cambiada o que ya numeró ventas | Desactivarla (operación 20) en lugar de borrarla |
| `409 SALES.IDEMPOTENCY_KEY_CONFLICT` | Misma clave con otro cuerpo u otra venta | Generar una clave nueva por operación |
| `422 SALES.SALE_WITHOUT_LINES` | Confirmar un borrador vacío | Agregar líneas |
| `422 SALES.VALIDATION_ERROR` | Ver `errors[].field` y `errors[].code` | Marcar el campo |
| `503 SALES.DEPENDENCY_UNAVAILABLE` | `dependency` indica el servicio caído | Reintentar; si fue en confirmación, consultar la operación |

## Dependencias

| Servicio | Uso |
|---|---|
| Operational Context | Membresía y acceso a la sucursal (`operational-access`, con el token del usuario); código de la sucursal para la numeración automática. Al crear una sucursal llama a la operación 24 y, si el alta falla después, a la operación 25 |
| Commercial Relationship | Cliente, productos, presentaciones y resolución de precios (`applicable-prices/resolve`) |
| Product Catalog | Unidades y datos globales de los productos |
| Party Identity | Identificación del cliente para el *snapshot* |
| Payment Reference | Método de pago declarado |
| Inventory | Disponibilidad, salida al confirmar, reverso al anular, costo FIFO |
| Keycloak | Identidad técnica del servicio para algunas llamadas internas |
| Audit | Eventos de auditoría de cada cambio |

## Cobertura

| Verificación | Resultado |
|---|---|
| Operaciones en el OpenAPI desplegado | 25 (de la 26 a la 29 aún no están desplegadas en esta URL) |
| Operaciones documentadas | 29 |
| Permisos contrastados con el código | Sí (`api/sales.py`, `operations.py`, `availability.py`, `sequences.py`, `sales_aggregates.py`, `sales_analytics.py`, `profitability.py`, `identity.py`) |
| Esquemas contrastados | Sí (`api/schemas/sales.py`, `api/schemas/sales_aggregates.py`, `api/schemas/sales_analytics.py`, OpenAPI desplegado) |
| Verificado | Lista de ventas ordenada por `operation_date` desc, `created_at` desc, `id`; al eliminar una línea las demás conservan su número |
