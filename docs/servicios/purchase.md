# Purchase API

> **Autor:** pipicano25 Anderson Daniel Pipicano Ruiz

[← Índice](../index.md) · [Autenticación](../guias/autenticacion.md) · [Permisos](../guias/permisos.md) · [Errores](../guias/errores.md) · [Parámetros](../parametros/README.md)

## Introducción

Purchase registra las **compras a proveedores** de una empresa: se crean en borrador con sus líneas y costos, se **confirman** (lo que asigna el número consecutivo y congela los datos, sin mover inventario), se **reciben** (lo que ingresa la mercancía en Inventory) y pueden **anularse** (lo que revierte la entrada si ya se había recibido). También registra hitos logísticos, administra las secuencias de numeración y expone una consulta de compras del período para reportes.

## Responsabilidad

- Ciclo de vida: `DRAFT` → `CONFIRMED` (pendiente de recepción) → recibida (`receipt_status: RECEIVED`) → `CANCELLED` opcional en cualquiera de esos puntos.
- Validar referencias (proveedor, productos comprables, presentaciones, método de pago, condición de pago de contado) y congelar *snapshots* al confirmar.
- Calcular el impuesto de cada línea a partir de la **tasa de impuesto de compra que trae cada línea** (`tax_percentage`, obligatoria; la de la factura del proveedor).
- Coordinar con Inventory la entrada de mercancía y su reverso mediante operaciones idempotentes y reconciliables; tras cada recepción, informar los costos reales a Commercial Relationship para la actualización automática de precios.
- Compras del MVP: **solo de contado**, con recepción **completa** (sin recepciones parciales).

## Datos del servicio

| Campo | Valor |
|---|---|
| URL base | `https://sio-purchase-dev.onrender.com/api/v1` |
| Salud | `https://sio-purchase-dev.onrender.com/health/live`, `/health/ready` |
| Swagger / OpenAPI | [/docs](https://sio-purchase-dev.onrender.com/docs) · [/openapi.json](https://sio-purchase-dev.onrender.com/openapi.json) |
| Formato de error | Problem Details con `code` `PURCHASE.*` y `trace_id`; `400` usa `MALFORMED_BODY` |
| Operaciones en el contrato desplegado | 24 (22 de negocio + 2 de salud) |
| Verificación | OpenAPI de Render del 2026-10-19 cruzado con `services/purchase-service` |

## Autenticación y permisos

Todas las rutas salvo `/health/*` exigen `Authorization: Bearer <ACCESS_TOKEN>` de un **usuario humano**: un token de cuenta de servicio recibe `403 PURCHASE.FORBIDDEN` en todas las rutas de negocio.

| Permiso | Operaciones | Grupos de la plantilla |
|---|---|---|
| `perm:purchase:purchases:create` | Crear compra | `superadmin`, `admin`, `Compras` |
| `perm:purchase:purchases:read` | Listar, consultar, reporte del período | `superadmin`, `admin`, `Compras` |
| `perm:purchase:purchases:update` | Editar cabecera, **confirmar**, **recibir** | `superadmin`, `admin`, `Compras` |
| `perm:purchase:purchases:delete` | **Anular** | `superadmin`, `admin`, `Compras` |
| `perm:purchase:purchase_details:create` / `read` / `update` / `delete` | Líneas | `superadmin`, `admin`, `Compras` |
| `perm:purchase:purchase_line_taxes:override` | **Purchase ya no lo exige**: `tax_percentage` es obligatoria en cada línea y la envía cualquier usuario con los permisos de crear o editar líneas (incluido `Compras`). El rol sigue existiendo en Keycloak | — |
| `perm:purchase:purchase_operations:read` | Operaciones de confirmación, recepción y anulación | `superadmin`, `admin`, `Compras` |
| `perm:purchase:purchase_lifecycle_events:create` / `read` | Hitos logísticos | `superadmin`, `admin`, `Compras` |
| `perm:purchase:purchase_sequences:create` / `read` / `update` | Secuencias | `superadmin`, `admin`, `Compras` |

## Alcance de datos

| Regla | Detalle |
|---|---|
| Empresa | Membresía `ACTIVE` en `company_id` evaluada en Operational Context con el token del usuario; sin ella, `404 PURCHASE.NOT_FOUND`. Las lecturas y las secuencias solo exigen membresía |
| Sucursal (escrituras sobre compras e hitos) | Además, acceso del usuario a la sucursal de la compra: `BRANCH_INACTIVE` o `COMPANY_INACTIVE` → `403 PURCHASE.BRANCH_ACCESS_DENIED`; sucursal de otra empresa → `404`. No exige asignación a la sucursal (enmienda 2026-11-19: la membresía `ACTIVE` da acceso a todas las sucursales activas; `BRANCH_NOT_ASSIGNED` y `USER_BRANCH_INACTIVE` ya no se producen) |
| Operational Context con `403` | `403 PURCHASE.OPERATIONAL_ACCESS_DENIED` |

## Conceptos clave

| Concepto | Detalle |
|---|---|
| Estados | `status`: `DRAFT`, `CONFIRMED`, `CANCELLED`. `receipt_status` (solo desde la confirmación): `PENDING` o `RECEIVED`. Una compra `CONFIRMED` con `receipt_status: PENDING` está **pendiente de recepción**: no es mercancía recibida |
| `version` | Concurrencia optimista **opcional** en toda escritura (cuerpos de `PUT`, alta de línea, confirmación, recepción, anulación, secuencias y el `?version=` del `DELETE` de línea): si se envía y no coincide → `409 PURCHASE.VERSION_CONFLICT`; si no se envía, se aplica sobre lo vigente. La confirmación y la (in)activación de secuencias aceptan `{}` o ningún cuerpo |
| `PUT` parcial | El cuerpo de `PUT` (cabecera, línea, secuencia) lleva solo los campos que cambian; un campo ausente no cambia; `null` borra un campo opcional y en uno obligatorio responde `422`. Cuerpo vacío `{}` o solo con `version` → `422`; campo desconocido → `422`. Las validaciones se hacen sobre el registro combinado; si nada cambia, no se escribe ni sube la versión |
| Costos | El comprador envía `unit_cost` por presentación (cadena decimal, > 0). El servicio calcula `base_quantity` (`quantity × base_quantity_factor_snapshot`) e `inventory_unit_cost` (costo por unidad base), que es el que recibe Inventory |
| Impuesto | `tax_amount` lo calcula el servidor con la tasa de la línea: `ROUND_HALF_UP((subtotal − descuento) × tasa / 100, 2)`. `tax_percentage` es **obligatoria** en cada línea al crear la compra con líneas y al agregar una línea (0 a 100, hasta 4 decimales; `0` es válido): sin el campo → `422 REQUIRED`; con `null` → `422 PURCHASE_TAX_REQUIRED`. Toda línea nueva queda con `tax_percentage_source: LINE_OVERRIDE`; `PRODUCT_DEFAULT` solo aparece en líneas guardadas antes de este cambio. La `purchase_tax_percentage` del producto empresarial (Commercial Relationship) ya no se usa para calcular; puede servir para prellenar la tasa en el formulario. Si la tasa de la línea difiere de la del producto, se audita `OVERRIDE_PURCHASE_LINE_TAX`. Enviar `tax_amount` produce `422 UNKNOWN_FIELD` |
| Descuentos | `discount_amount` por línea (≥ 0, 2 decimales) |
| Totales | `subtotal` (Σ cantidad × costo − descuento), `tax_total`, `discount_total`, `total`. Cadenas decimales |
| Operaciones | `CONFIRM` (local, siempre `SUCCEEDED`), `RECEIVE` y `CANCEL` (distribuidas con Inventory; `PENDING` → `SUCCEEDED`/`FAILED`). Con una `PENDING`, `pending_operation_id` está informado y toda escritura responde `409 OPERATION_IN_PROGRESS` |
| Idempotencia | Confirmación, recepción y anulación exigen `Idempotency-Key` ([Primeros pasos §6](../guias/primeros-pasos.md#6-idempotencia-en-operaciones-de-negocio)) |
| Numeración | Al confirmar se asigna `number` desde la secuencia activa de la sucursal o, si no hay, de la empresa. Crear secuencias es **opcional**: cada sucursal nueva recibe `OC-<código>` (por ejemplo `OC-PPAL-000001`) y, si aún no tiene ninguna, la confirmación la crea (operación 26) |
| Política de ganancia | Al confirmar, cada presentación debe tener una política de ganancia aplicable en Commercial Relationship. Las que no la tienen se asignan a la política única de la lista predeterminada ([CR 90](commercial-relationship.md#90-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyassign)); si no hay política única, `409 PRICING_POLICY_NOT_CONFIGURED`. Tras recibir, Purchase envía los costos reales a Commercial Relationship para la actualización automática de precios |

Ejemplo de `PUT` parcial (solo cambia `observations`, sin `version`):

```bash
curl -sS -X PUT 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"observations": "Entrega en bodega"}'
```

## Tabla de endpoints

| # | Método | Ruta relativa | Descripción | Permiso | Clase | Ficha |
|---|---|---|---|---|---|---|
| 1 | `GET` | `/health/live` (sin prefijo) | Proceso vivo | Ninguno | `READ` | [Ver](#1-get-healthlive) |
| 2 | `GET` | `/health/ready` (sin prefijo) | Proceso y base de datos listos | Ninguno | `READ` | [Ver](#2-get-healthready) |
| 3 | `POST` | `/companies/{company_id}/purchases` | Crear compra en borrador | `perm:purchase:purchases:create` | `WRITE` | [Ver](#3-post-companiescompany_idpurchases) |
| 4 | `GET` | `/companies/{company_id}/purchases` | Listar compras (una por documento del proveedor, con su último estado) | `perm:purchase:purchases:read` | `READ` | [Ver](#4-get-companiescompany_idpurchases) |
| 5 | `GET` | `/companies/{company_id}/purchases/{purchase_id}` | Consultar compra con líneas | `perm:purchase:purchases:read` | `READ` | [Ver](#5-get-companiescompany_idpurchasespurchase_id) |
| 6 | `PUT` | `/companies/{company_id}/purchases/{purchase_id}` | Editar cabecera del borrador | `perm:purchase:purchases:update` | `WRITE` | [Ver](#6-put-companiescompany_idpurchasespurchase_id) |
| 7 | `POST` | `/companies/{company_id}/purchases/{purchase_id}/details` | Agregar línea | `perm:purchase:purchase_details:create` | `WRITE` | [Ver](#7-post-companiescompany_idpurchasespurchase_iddetails) |
| 8 | `GET` | `/companies/{company_id}/purchases/{purchase_id}/details` | Líneas de la compra | `perm:purchase:purchase_details:read` | `READ` | [Ver](#8-get-companiescompany_idpurchasespurchase_iddetails) |
| 9 | `PUT` | `/companies/{company_id}/purchases/{purchase_id}/details/{detail_id}` | Modificar línea | `perm:purchase:purchase_details:update` | `WRITE` | [Ver](#9-put-companiescompany_idpurchasespurchase_iddetailsdetail_id) |
| 10 | `DELETE` | `/companies/{company_id}/purchases/{purchase_id}/details/{detail_id}` | Eliminar línea | `perm:purchase:purchase_details:delete` | `WRITE` | [Ver](#10-delete-companiescompany_idpurchasespurchase_iddetailsdetail_id) |
| 11 | `POST` | `/companies/{company_id}/purchases/{purchase_id}/confirmation` | Confirmar (numera; no mueve inventario) | `perm:purchase:purchases:update` | `HIGH_RISK` | [Ver](#11-post-companiescompany_idpurchasespurchase_idconfirmation) |
| 12 | `POST` | `/companies/{company_id}/purchases/{purchase_id}/receipt` | Confirmar recepción completa e ingresar en Inventory | `perm:purchase:purchases:update` | `HIGH_RISK` | [Ver](#12-post-companiescompany_idpurchasespurchase_idreceipt) |
| 13 | `POST` | `/companies/{company_id}/purchases/{purchase_id}/cancellation` | Anular (revierte la entrada si estaba recibida) | `perm:purchase:purchases:delete` | `HIGH_RISK` | [Ver](#13-post-companiescompany_idpurchasespurchase_idcancellation) |
| 14 | `GET` | `/companies/{company_id}/purchases/{purchase_id}/operations` | Operaciones de la compra | `perm:purchase:purchase_operations:read` | `READ` | [Ver](#14-get-companiescompany_idpurchasespurchase_idoperations) |
| 15 | `GET` | `/companies/{company_id}/purchase-operations/{operation_id}` | Operación por id | `perm:purchase:purchase_operations:read` | `READ` | [Ver](#15-get-companiescompany_idpurchase-operationsoperation_id) |
| 16 | `POST` | `/companies/{company_id}/purchases/{purchase_id}/lifecycle-events` | Registrar hito logístico | `perm:purchase:purchase_lifecycle_events:create` | `WRITE` | [Ver](#16-post-companiescompany_idpurchasespurchase_idlifecycle-events) |
| 17 | `GET` | `/companies/{company_id}/purchases/{purchase_id}/lifecycle-events` | Línea de tiempo de hitos | `perm:purchase:purchase_lifecycle_events:read` | `READ` | [Ver](#17-get-companiescompany_idpurchasespurchase_idlifecycle-events) |
| 18 | `POST` | `/companies/{company_id}/purchase-sequences` | Crear secuencia | `perm:purchase:purchase_sequences:create` | `WRITE` | [Ver](#18-post-companiescompany_idpurchase-sequences) |
| 19 | `GET` | `/companies/{company_id}/purchase-sequences` | Listar secuencias | `perm:purchase:purchase_sequences:read` | `READ` | [Ver](#19-get-companiescompany_idpurchase-sequences) |
| 20 | `GET` | `/companies/{company_id}/purchase-sequences/{sequence_id}` | Consultar secuencia | `perm:purchase:purchase_sequences:read` | `READ` | [Ver](#20-get-companiescompany_idpurchase-sequencessequence_id) |
| 21 | `PUT` | `/companies/{company_id}/purchase-sequences/{sequence_id}` | Modificar secuencia | `perm:purchase:purchase_sequences:update` | `WRITE` | [Ver](#21-put-companiescompany_idpurchase-sequencessequence_id) |
| 22 | `POST` | `/companies/{company_id}/purchase-sequences/{sequence_id}/deactivate` | Desactivar secuencia | `perm:purchase:purchase_sequences:update` | `HIGH_RISK` | [Ver](#22-post-companiescompany_idpurchase-sequencessequence_iddeactivate) |
| 23 | `POST` | `/companies/{company_id}/purchase-sequences/{sequence_id}/reactivate` | Activar secuencia | `perm:purchase:purchase_sequences:update` | `WRITE` | [Ver](#23-post-companiescompany_idpurchase-sequencessequence_idreactivate) |
| 24 | `GET` | `/companies/{company_id}/purchase-reports/period` | Compras del período con totales por categoría | `perm:purchase:purchases:read` | `READ` | [Ver](#24-get-companiescompany_idpurchase-reportsperiod) |
| 25 | `GET` | `/companies/{company_id}/purchase-history` | Historial de un documento del proveedor: todas sus compras | `perm:purchase:purchases:read` | `READ` | [Ver](#25-get-companiescompany_idpurchase-history) |
| 26 | `POST` | `/companies/{company_id}/purchase-sequences:ensure-branch` | Dejar numeración a una sucursal (`OC-<código>` si no tiene) | `perm:purchase:purchase_sequences:create` | `WRITE` | [Ver](#26-post-companiescompany_idpurchase-sequencesensure-branch) |
| 27 | `DELETE` | `/companies/{company_id}/purchase-sequences/{sequence_id}` | Descartar una secuencia que nunca se usó (deshacer el alta de una sucursal) | `perm:purchase:purchase_sequences:create` | `HIGH_RISK` | [Ver](#27-delete-companiescompany_idpurchase-sequencessequence_id) |
| 28 | `GET` | `/companies/{company_id}/purchase-aggregates/by-product` | Compras efectivas agrupadas por producto, con totales | `perm:purchase:purchases:read` | `READ` | [Ver](#28-get-companiescompany_idpurchase-aggregatesby-product) |
| 29 | `GET` | `/companies/{company_id}/purchase-aggregates/by-status` | Compras por estado (borrador, pendiente de recibir, recibida, anulada): resumen, etapa y las más recientes | `perm:purchase:purchases:read` | `READ` | [Ver](#29-get-companiescompany_idpurchase-aggregatesby-status) |

## Objetos

### `PurchaseResponse`

Cada `*_id` lleva **justo debajo** su significado (2026-12-07): el JSON trae todo lo necesario para mostrar la compra sin
consultar otros servicios. Los nombres de empresa, sucursal, usuarios y operación pendiente se leen en lote al responder;
si Operational Context o Party Identity no responden quedan en `null` y la compra igual se devuelve.

| Campo | Tipo | Significado |
|---|---|---|
| `id` | UUID | `purchase_id` |
| `company_id` → `company_name` | UUID, string \| null | Empresa y el nombre de su organización en Party Identity (comercial o, si no tiene, razón social) |
| `branch_id` → `branch_code`, `branch_name` | UUID, string \| null | Sucursal receptora, con su código y nombre en Operational Context |
| `company_supplier_id` → `supplier_name_snapshot`, `supplier_identification_snapshot` | UUID, string | [Proveedor](../parametros/supplier-id.md) y sus datos congelados en la compra |
| `supplier_payment_condition_id` → `payment_condition_code_snapshot`, `payment_terms_days_snapshot`; `due_date` | — | Condición de pago (solo contado en el MVP: código `CASH`, 0 días) y vencimiento |
| `payment_method_id` → `payment_method_code_snapshot`, `payment_method_name_snapshot` | — | [Método de pago](../parametros/payment-method-id.md) declarado |
| `purchase_sequence_id` → `number`, `sequence_value` | — | Numeración; `null` hasta confirmar |
| `status` | `DRAFT` \| `CONFIRMED` \| `CANCELLED` | Estado |
| `operation_date` | date | Fecha de negocio (la envía el comprador) |
| `promised_delivery_at` | date-time \| null | Entrega prometida |
| `supplier_document_number` | string \| null | Número de factura o documento del proveedor |
| `currency_code` | string | Moneda |
| `observations` | string \| null | ≤ 2000 |
| `subtotal`, `discount_total`, `tax_total`, `total` | string | Totales |
| `inventory_operation_id` → `inventory_operation_description` | UUID \| null, string \| null | Entrada aplicada en Inventory (tras la recepción) y el texto fijo `Entrada al inventario por la recepción de la compra`; ambos `null` sin recepción |
| `receipt_status` | `PENDING` \| `RECEIVED` \| null | Estado de recepción; `null` en borrador |
| `received_at`; `received_by_user_id` → `received_by_name` | — | Datos de la recepción y el nombre visible de quien recibió |
| `created_by_user_id` → `created_by_name` | UUID, string \| null | `application_user_id` del comprador y su nombre visible |
| `cancelled_by_user_id` → `cancelled_by_name`; `cancelled_at`, `cancellation_reason` | — | Datos de anulación y el nombre visible de quien anuló |
| `pending_operation_id` → `pending_operation_type` | UUID \| null, `CONFIRM` \| `RECEIVE` \| `CANCEL` \| null | Operación distribuida en curso y su tipo |
| `version`, `created_at`, `updated_at`, `created_by`, `updated_by` | — | Concurrencia y trazabilidad |
| `lines` | array<`PurchaseDetailResponse`> \| null | En la consulta individual y en las respuestas de escritura |

Los nombres visibles de usuarios salen de `contract.v1_application_users`; el código y nombre de la sucursal, de
`contract.v1_branches`; la organización de la empresa, de `contract.v1_companies` y `contract.v1_organization_identities`.

### `PurchaseDetailResponse`

| Campo | Tipo | Significado |
|---|---|---|
| `id` | UUID | Línea |
| `purchase_id` → `purchase_number` | UUID, string \| null | Compra de la línea y su número oficial (`null` mientras es borrador) |
| `line_number` | integer | Orden de la línea |
| `company_product_id` → `product_code_snapshot`, `product_name_snapshot` | — | [Producto](../parametros/company-product-id.md) y sus datos congelados |
| `company_product_presentation_id` → `presentation_code_snapshot`, `presentation_name_snapshot` | — | [Presentación](../parametros/company-product-presentation-id.md) y sus datos congelados |
| `supplier_product_id` → `supplier_product_description`, `supplier_lead_time_snapshot_hours` | UUID \| null, string \| null | Producto del proveedor en Commercial Relationship (`supplier-products`), si se indicó; `Producto del proveedor para <producto> (<presentación>)` y su plazo de entrega congelado |
| `base_quantity_factor_snapshot`, `unit_code_snapshot` | string | Factor y unidad base congelados |
| `quantity`, `unit_cost`, `discount_amount`, `tax_amount`, `subtotal`, `total` | string | Importes de la línea |
| `expiry_date` | date \| null | Fecha de vencimiento del producto recibido (`AAAA-MM-DD`); `null` si no se registró |
| `lot_number` | string \| null | Número de lote del producto recibido (ya recortado); `null` si no se registró. Al recibir la compra se envía a Inventory; sin él, Inventory crea un lote automático `AUTO-…` |
| `tax_percentage`, `tax_percentage_source` | string \| null, `PRODUCT_DEFAULT` \| `LINE_OVERRIDE` \| null | Tasa aplicada y su origen: `LINE_OVERRIDE` en toda línea nueva; `PRODUCT_DEFAULT` o `null` solo en líneas guardadas antes de que la tasa fuera obligatoria |
| `warnings` | array<string> | Avisos no bloqueantes de la línea (por ejemplo presentación sin política de ganancia) |
| `base_quantity`, `inventory_unit_cost` | string | Cantidad y costo por unidad base enviados a Inventory |
| `created_at`, `updated_at`, `created_by`, `updated_by` | — | Trazabilidad |

### `PurchaseListItemResponse`

Cada compra del listado con `include_lines=true`: todos los campos de `PurchaseResponse` (con el nombre de cada id),
más `supplier_name` (igual a `supplier_name_snapshot`), `confirmed_at` (cuándo se confirmó; `null` si no) y `lines`.

## Operaciones

### 1. `GET /health/live`

`READ`, sin autenticación. `https://sio-purchase-dev.onrender.com/health/live` → `200` `{"status": "ok"}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/health/live'
```

### 2. `GET /health/ready`

`READ`, sin autenticación. `https://sio-purchase-dev.onrender.com/health/ready` → `200` `{"status": "ok"}`; `503` si la base de datos no responde.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/health/ready'
```

### 3. `POST /companies/{company_id}/purchases`

| | |
|---|---|
| Clasificación | `WRITE` · crea una compra en `DRAFT` |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases` |
| Permiso | `perm:purchase:purchases:create` |
| Alcance | Empresa + acceso a `branch_id` |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

Cuerpo (`PurchaseCreateIn`; rechaza campos adicionales):

| Campo | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|
| `branch_id` | UUID | Sí | Sucursal con acceso | [branch_id](../parametros/branch-id.md) |
| `company_supplier_id` | UUID | Uno de los dos | Proveedor ya asociado; si está `INACTIVE` o `BLOCKED` se reactiva o desbloquea | [company_supplier_id](../parametros/supplier-id.md) |
| `organization_identity_id` | UUID | Uno de los dos | Organización `ACTIVE` de Party Identity, asociada o no; se asocia como proveedor al crear el borrador. Con los dos campos o ninguno → `422 SUPPLIER_REQUIRED` | [organization_identity_id](../parametros/organization-identity-id.md); `supplier-candidates` en Commercial Relationship ([CR 77](commercial-relationship.md#77-get-companiescompany_idsupplier-candidates)) |
| `operation_date` | date | Sí | Fecha de negocio | — |
| `supplier_payment_condition_id` | UUID \| null | No | Condición del proveedor cuyo tipo sea de contado (`CASH`); otra → `409 PAYMENT_CONDITION_NOT_AVAILABLE` | `supplier-payment-conditions` en Commercial Relationship |
| `payment_method_id` | UUID | Sí | Método `ACTIVE` | [payment_method_id](../parametros/payment-method-id.md) |
| `promised_delivery_at` | date-time \| null | No | **Con zona horaria** | — |
| `supplier_document_number` | string \| null | No | 1–100 | Factura del proveedor |
| `observations` | string \| null | No | ≤ 2000 | — |
| `lines[]` | array | No | Máx. 100 (`LINES_LIMIT_EXCEEDED`); una presentación a lo sumo en una línea | — |
| `lines[].company_product_id` | UUID | No | Opcional: se deriva de `company_product_presentation_id`. Si llega, debe ser el de la presentación (si no, `422 PRESENTATION_OF_OTHER_PRODUCT` en `lines[i].company_product_presentation_id`); producto `ACTIVE`, comprable, con control de inventario. No va con `global_product_presentation_id` | [company_product_id](../parametros/company-product-id.md) |
| `lines[].company_product_presentation_id` | UUID | Una de las dos formas | Presentación `ACTIVE` y comprable de la empresa; de ella sale el producto de la línea. Inexistente o de otra empresa → `422 PRESENTATION_NOT_FOUND` | [company_product_presentation_id](../parametros/company-product-presentation-id.md) |
| `lines[].global_product_presentation_id` | UUID | Una de las dos formas | Presentación del catálogo global; la compra la adopta en la empresa (con su producto) si aún no la tiene. Va **sola**, sin `company_product_id` ni `company_product_presentation_id`; mezclarla con alguno de ellos, o no enviar ninguna presentación → `422 PRESENTATION_REQUIRED` («Envíe company_product_presentation_id o global_product_presentation_id.») | `GET /products/{id}/presentations` en Product Catalog |
| `lines[].supplier_product_id` | UUID \| null | No | Producto del proveedor, del mismo proveedor y producto | `supplier-products` en Commercial Relationship |
| `lines[].quantity` | number \| string | Sí | > 0, hasta 4 decimales | — |
| `lines[].unit_cost` | number \| string | Sí | > 0 por presentación; el costo por unidad base resultante debe ser > 0 (`BASE_UNIT_COST_NOT_POSITIVE`) | — |
| `lines[].discount_amount` | number \| string | No (0) | ≥ 0 | — |
| `lines[].expiry_date` | date \| null | No | Fecha válida `AAAA-MM-DD` (si no, `422`); opcional, para productos que vencen | Empaque del producto |
| `lines[].lot_number` | string \| null | No | 1–120 caracteres; se recortan los espacios de los extremos; vacío o solo espacios → `422`; más de 120 → `422`. Opcional; al recibir la compra se envía a Inventory (sin él, Inventory crea un lote automático `AUTO-…` con el `expiry_date`, si se dio; ver [ficha 12](#12-post-companiescompany_idpurchasespurchase_idreceipt)) | Empaque del producto o factura del proveedor |
| `lines[].tax_percentage` | string \| number | Sí | 0 a 100, hasta 4 decimales (`TAX_PERCENTAGE_OUT_OF_RANGE`); `0` es válido; sin el campo → `422 REQUIRED`; `null` → `422 PURCHASE_TAX_REQUIRED` | Formulario (tasa de la factura del proveedor; se puede prellenar con la del producto) |

`tax_amount` **no** se acepta (`422 UNKNOWN_FIELD`): lo calcula el servidor.

```json
{
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "operation_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "supplier_document_number": "FV-8891",
  "lines": [
    {
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "quantity": "10",
      "unit_cost": "50000.00",
      "tax_percentage": "19"
    }
  ]
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
    "operation_date": "2026-10-19",
    "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
    "supplier_document_number": "FV-8891",
    "lines": [
      {
        "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
        "quantity": "10",
        "unit_cost": "50000.00",
        "tax_percentage": "19"
      }
    ]
  }'
```

Respuesta `201` (`PurchaseResponse` con `lines`; valores ilustrativos):

```json
{
  "id": "4a5b6c7d-8e9f-4a0b-9c1d-2e3f4a5b6c7d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Ejemplo S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "TRANSFER",
  "payment_method_name_snapshot": "Transferencia bancaria",
  "purchase_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": "FV-8891",
  "currency_code": "COP",
  "observations": null,
  "subtotal": "500000.00",
  "discount_total": "0.00",
  "tax_total": "95000.00",
  "total": "595000.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": null,
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
  "cancelled_by_user_id": null,
  "cancelled_by_name": null,
  "cancelled_at": null,
  "cancellation_reason": null,
  "pending_operation_id": null,
  "pending_operation_type": null,
  "version": 1,
  "created_at": "2026-10-19T16:10:00Z",
  "updated_at": "2026-10-19T16:10:00Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "lines": [
    {
      "id": "5b6c7d8e-9f0a-4b1c-8d2e-3f4a5b6c7d8e",
      "purchase_id": "4a5b6c7d-8e9f-4a0b-9c1d-2e3f4a5b6c7d",
      "purchase_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "CJ100",
      "presentation_name_snapshot": "Caja x 100",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "100.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "10.0000",
      "unit_cost": "50000.00",
      "discount_amount": "0.00",
      "tax_amount": "95000.00",
      "tax_percentage": "19.0000",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "500000.00",
      "total": "595000.00",
      "base_quantity": "1000.0000",
      "inventory_unit_cost": "595.00",
      "created_at": "2026-10-19T16:10:00Z",
      "updated_at": "2026-10-19T16:10:00Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

Reglas de negocio: referencia inexistente, de otra empresa o incoherente (presentación de otro producto, producto de otro proveedor) → `422 PURCHASE.VALIDATION_ERROR`; existente pero no utilizable (proveedor inactivo o bloqueado, producto no comprable o sin control de inventario, presentación inactiva, método inactivo, condición no vigente, otra moneda) → `409 PURCHASE.REFERENCES_NOT_ELIGIBLE`. Una presentación repetida en dos líneas → `409 DUPLICATE_PRESENTATION_IN_PURCHASE`. La tasa de impuesto de cada línea es la que envía el cliente (`tax_percentage`); la del producto empresarial no se usa para calcular. `inventory_unit_cost` = (subtotal de la línea − descuento) ÷ `base_quantity`, redondeado a 4 decimales (`ROUND_HALF_UP`), **sin impuestos** (verificado en el código): es el costo que Inventory usa en las capas FIFO.

Adopción desde la compra (2026-12-06): cada línea con `global_product_presentation_id` se adopta antes de validar la compra con [CR 88](commercial-relationship.md#88-post-companiescompany_idcompany-product-presentationsensure) (identidad técnica de Purchase; el usuario que compra queda como autor), con los mismos valores automáticos de «Adoptar todo el catálogo». Si la empresa ya la tiene, la línea usa la suya y no se adopta nada. La respuesta trae siempre los ids de la empresa (`company_product_id`, `company_product_presentation_id`). Si una presentación global no se puede adoptar, el error va en `lines[i].global_product_presentation_id` con el motivo de Commercial Relationship como código: `GLOBAL_NOT_FOUND` o `PRODUCT_MISMATCH` → `422`; `NOT_ELIGIBLE` (producto global incompleto, por ejemplo sin categoría), `GLOBAL_INACTIVE`, `COMPANY_PRODUCT_INACTIVE`, `DUPLICATE_INTERNAL_CODE`, `DUPLICATE_SKU`, `PRODUCT_REJECTED` o `DEPENDENCY_UNAVAILABLE` → `409 REFERENCES_NOT_ELIGIBLE`. Una presentación global repetida, o que resulte la misma de otra línea, → `409 DUPLICATE_PRESENTATION_IN_PURCHASE`. Guardada la compra, lo adoptado entra en la política de ganancia de la lista predeterminada de la empresa si esa lista tiene **una sola** política activa ([CR 90](commercial-relationship.md#90-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyassign)), así la compra se puede confirmar sin asignarlo a mano; si no hay política única o Commercial Relationship no responde, la compra queda guardada igual y esas líneas traen el aviso `PRICING_POLICY_NOT_CONFIGURED`. Se hace después de guardar porque una asignación a una política no se borra y la compra fallida no podría deshacer lo adoptado.

Todo o nada (regla D29): si el borrador asocia, reactiva o desbloquea el proveedor en Commercial Relationship, o adopta presentaciones, y después falla (por ejemplo, la condición de pago es de otro proveedor), Purchase deshace ese cambio antes de responder. El error lleva `rollback` (`complete`, `undone`, `kept`) y su `detail` termina en «Se deshizo lo que esta solicitud alcanzó a crear o cambiar: no quedó ningún registro guardado.»; si no se pudo deshacer, dice «No se pudo deshacer todo; quedó guardado: …» con el proveedor o lo adoptado. En `undone` y `kept`, la pieza del proveedor es `supplier` y la de la adopción, `presentations` (se deshace con [CR 89](commercial-relationship.md#89-post-companiescompany_idcompany-product-presentationsensureundo)). Una caída pasajera de Commercial Relationship se reintenta tres veces. Si el proveedor ya estaba activo y no se adoptó nada, el error sale sin `rollback`.

Respuesta `422` (extracto: organización nueva con la condición de pago de otro proveedor):

```json
{
  "code": "PURCHASE.VALIDATION_ERROR",
  "detail": "La solicitud contiene datos inválidos. Se deshizo lo que esta solicitud alcanzó a crear o cambiar: no quedó ningún registro guardado.",
  "errors": [
    {
      "field": "supplier_payment_condition_id",
      "message": "La condición de pago pertenece a otro proveedor.",
      "code": "PAYMENT_CONDITION_OF_OTHER_SUPPLIER"
    }
  ],
  "rollback": {"complete": true, "undone": ["supplier"], "kept": []}
}
```

Errores: `403 FORBIDDEN` / `BRANCH_ACCESS_DENIED` / `OPERATIONAL_ACCESS_DENIED`; `404`; `409`; `422` con `errors[].code` (`REQUIRED`, `INVALID_FORMAT`, `UNKNOWN_FIELD`, `LINES_LIMIT_EXCEEDED`, `QUANTITY_NOT_POSITIVE`, `TOO_MANY_DECIMALS`, `AMOUNT_OUT_OF_RANGE`, `TAX_PERCENTAGE_OUT_OF_RANGE`, `PURCHASE_TAX_REQUIRED`, `BASE_UNIT_COST_NOT_POSITIVE`, `PRESENTATION_REQUIRED`…); `503` (`dependency`: `database`, `operational-context`, `commercial-relationship`, `product-catalog`, `party-identity`, `payment-reference`, `inventory`, `keycloak`).

### 4. `GET /companies/{company_id}/purchases`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases` |
| Permiso | `perm:purchase:purchases:read` |

| Parámetro | Dónde | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | Membresía | [company_id](../parametros/company-id.md) |
| `page`, `page_size` | query | integer | No | 1–100, por defecto 20 | — |
| `status` | query | string | No | `DRAFT`, `CONFIRMED`, `CANCELLED` | — |
| `branch_id` | query | UUID | No | — | [branch_id](../parametros/branch-id.md) |
| `company_supplier_id` | query | UUID | No | — | [company_supplier_id](../parametros/supplier-id.md) |
| `operation_date_from`, `operation_date_to` | query | date | No | `to` ≥ `from` (`INVALID_DATE_RANGE`) | — |
| `number` | query | string | No | 1–80 | `number` de una compra confirmada |
| `include_lines` | query | boolean | No | Por defecto `false`; con `true` cada compra sale **completa** (`PurchaseListItemResponse`): todos los campos de `GET /purchases/{purchase_id}` con el nombre de cada id y sus `lines`, más `supplier_name` y `confirmed_at` | — |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Una fila por documento del proveedor: por cada `supplier_document_number`, sin importar el proveedor, sale solo la compra creada más recientemente entre las que cumplen los demás filtros; las compras sin documento salen cada una. `status` filtra por el estado de esa última compra. Todas las compras de un documento: ficha 25.

Respuesta `200` (`PurchasePage`): `items[]` de `PurchaseSummaryResponse` (resumen: número, documento del proveedor, proveedor y su identificación `supplier_identification_snapshot` (p. ej. `NIT 900123456-7`), estado, recepción, fecha, moneda, total, `created_by_user_id`, `created_by_name`, quien la registró (`registered_by_user_id` y `registered_by_name`: el usuario de SIO o, en una compra importada, el del ERP) y las fechas `created_at`, `confirmed_at`, `received_at` y `cancelled_at`), más la paginación. El detalle completo es la ficha 5 o este mismo listado con `include_lines=true`. `created_by_name` se lee de `contract.v1_application_users` de Operational Context; si no responde queda en `null` y el listado igual se devuelve. Orden: `operation_date` descendente, `created_at` descendente e `id` (verificado en el repositorio).

Ejemplo de respuesta `200` (`PurchasePage`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "number": "C-000045",
      "supplier_document_number": null,
      "supplier_name": "Distribuidora Farma S.A.S.",
      "supplier_identification_snapshot": "NIT 900123456-7",
      "status": "CONFIRMED",
      "receipt_status": "PENDING",
      "operation_date": "2026-10-19",
      "currency_code": "COP",
      "total": "1600.00",
      "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "created_by_name": "Operario DAO",
      "registered_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "registered_by_name": "Operario DAO",
      "created_at": "2026-10-19T15:04:05Z",
      "confirmed_at": "2026-10-19T15:10:00Z",
      "received_at": null,
      "cancelled_at": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

Con `include_lines=true` la respuesta es `PurchaseFullPage`: cada compra sale completa (`PurchaseListItemResponse`), igual
que en la ficha 5 (con el nombre debajo de cada id y sus líneas), más `supplier_name` y `confirmed_at`. Los nombres se
leen en lote para toda la página: una lectura de usuarios, una por sucursal distinta y una por organización distinta.
Sin el parámetro la respuesta no cambia.

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases?page_size=20&include_lines=true' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` con `include_lines=true` (`PurchaseFullPage`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "company_name": "Droguería DAO S.A.S.",
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "branch_code": "PPAL",
      "branch_name": "Sede Principal",
      "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
      "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
      "supplier_identification_snapshot": "NIT 900123456-8",
      "supplier_payment_condition_id": null,
      "payment_condition_code_snapshot": "CASH",
      "payment_terms_days_snapshot": 0,
      "due_date": "2026-10-19",
      "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
      "payment_method_code_snapshot": "CASH",
      "payment_method_name_snapshot": "Efectivo",
      "purchase_sequence_id": "4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b",
      "number": "C-000045",
      "sequence_value": 45,
      "status": "CONFIRMED",
      "operation_date": "2026-10-19",
      "promised_delivery_at": null,
      "supplier_document_number": null,
      "currency_code": "COP",
      "observations": "Entrega en mostrador",
      "subtotal": "1600.00",
      "discount_total": "0.00",
      "tax_total": "0.00",
      "total": "1600.00",
      "inventory_operation_id": null,
      "inventory_operation_description": null,
      "receipt_status": "PENDING",
      "received_at": null,
      "received_by_user_id": null,
      "received_by_name": null,
      "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "created_by_name": "Operario DAO",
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
      "supplier_name": "Distribuidora Farma S.A.S.",
      "confirmed_at": "2026-10-19T15:10:00Z",
      "lines": [
        {
          "id": "b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6",
          "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
          "purchase_number": "C-000045",
          "line_number": 1,
          "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
          "product_code_snapshot": "PRD-0001",
          "product_name_snapshot": "Acetaminofén 500 mg",
          "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
          "presentation_code_snapshot": "UN",
          "presentation_name_snapshot": "Unidad",
          "supplier_product_id": null,
          "supplier_product_description": null,
          "supplier_lead_time_snapshot_hours": null,
          "base_quantity_factor_snapshot": "1.00000000",
          "unit_code_snapshot": "UN",
          "quantity": "2",
          "unit_cost": "500.00",
          "discount_amount": "0",
          "tax_amount": "0",
          "tax_percentage": "19",
          "tax_percentage_source": "LINE_OVERRIDE",
          "warnings": [],
          "subtotal": "1600.00",
          "total": "1600.00",
          "base_quantity": "2.0000",
          "inventory_unit_cost": "500.00",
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

### 5. `GET /companies/{company_id}/purchases/{purchase_id}`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}`; permiso `perm:purchase:purchases:read`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PurchaseResponse` **con `lines`**. `404` si no existe, es de otra empresa o no hay membresía.

Ejemplo de respuesta `200` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": "4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b",
  "number": "C-000045",
  "sequence_value": 45,
  "status": "CONFIRMED",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": "PENDING",
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": "C-000045",
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 6. `PUT /companies/{company_id}/purchases/{purchase_id}`

`WRITE`, solo en `DRAFT`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}`; permiso `perm:purchase:purchases:update`. Cuerpo (`PurchaseUpdateIn`, parcial; todos opcionales): los campos de cabecera de la operación 3 (`branch_id`, `company_supplier_id`, `organization_identity_id`, `operation_date`, `payment_method_id` no admiten `null`; `company_supplier_id` y `organization_identity_id` no van juntos y cambiar el proveedor lo asocia, reactiva o desbloquea igual que al crear, y se deshace si la edición falla después (todo o nada, ver la operación 3); `supplier_payment_condition_id`, `promised_delivery_at`, `supplier_document_number`, `observations` se borran con `null`) y `version` (opcional).

```json
{
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "operation_date": "2026-10-20",
  "supplier_payment_condition_id": null,
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "promised_delivery_at": "2026-10-25T14:00:00Z",
  "supplier_document_number": "FV-8891",
  "observations": "Entrega en bodega",
  "version": 1
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X PUT 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
    "operation_date": "2026-10-20",
    "supplier_payment_condition_id": null,
    "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
    "promised_delivery_at": "2026-10-25T14:00:00Z",
    "supplier_document_number": "FV-8891",
    "observations": "Entrega en bodega",
    "version": 1
  }'
```

Respuesta `200`: compra completa con `version` incrementada. Cambiar de proveedor revalida las líneas (`supplier_product_id` debe ser del nuevo proveedor). Errores: `409 INVALID_STATUS`, `VERSION_CONFLICT`, `OPERATION_IN_PROGRESS`, `REFERENCES_NOT_ELIGIBLE`; `422`; `403`; `404`.

Ejemplo de respuesta `200` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": null,
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 7. `POST /companies/{company_id}/purchases/{purchase_id}/details`

`WRITE`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/details`; permiso `perm:purchase:purchase_details:create`. Cuerpo (`LineCreateIn`): los campos de `lines[]` de la operación 3, también `global_product_presentation_id`, que adopta la presentación (y, guardada la línea, la mete en la política única de la lista predeterminada) y se deshace si agregar la línea falla después (con `tax_percentage` **obligatoria**: sin el campo → `422 REQUIRED` en `tax_percentage`; `null` → `422 PURCHASE_TAX_REQUIRED`) y `version` de la compra (opcional).

```json
{
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "supplier_product_id": null,
  "quantity": "5",
  "unit_cost": "48000.00",
  "discount_amount": "0",
  "tax_percentage": "19",
  "version": 2
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/details' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "supplier_product_id": null,
    "quantity": "5",
    "unit_cost": "48000.00",
    "discount_amount": "0",
    "tax_percentage": "19",
    "version": 2
  }'
```

Respuesta `201`: compra completa con la línea nueva. Máximo 100 líneas; `409 DUPLICATE_PRESENTATION_IN_PURCHASE` si la presentación ya está en otra línea.

Ejemplo de respuesta `201` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": null,
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 8. `GET /companies/{company_id}/purchases/{purchase_id}/details`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/details`; permiso `perm:purchase:purchase_details:read`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/details' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: **array** de `PurchaseDetailResponse`.

Ejemplo de respuesta `200` (`None`; valores ilustrativos):

```json
[
  {
    "id": "cb3f20d2-d67f-4944-8a4d-97bc9aa54f94",
    "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
    "purchase_number": "C-000045",
    "line_number": 1,
    "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
    "product_code_snapshot": "PRD-0001",
    "product_name_snapshot": "Acetaminofén 500 mg",
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "presentation_code_snapshot": "UN",
    "presentation_name_snapshot": "Unidad",
    "supplier_product_id": null,
    "supplier_product_description": null,
    "supplier_lead_time_snapshot_hours": null,
    "base_quantity_factor_snapshot": "1.00000000",
    "unit_code_snapshot": "UN",
    "quantity": "2",
    "unit_cost": "500.00",
    "discount_amount": "0",
    "tax_amount": "0",
    "tax_percentage": "19",
    "tax_percentage_source": "LINE_OVERRIDE",
    "warnings": [],
    "subtotal": "1600.00",
    "total": "1600.00",
    "base_quantity": "2.0000",
    "inventory_unit_cost": "500.00",
    "created_at": "2026-10-19T15:04:05Z",
    "updated_at": "2026-10-19T15:04:05Z",
    "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
    "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
  }
]
```

### 9. `PUT /companies/{company_id}/purchases/{purchase_id}/details/{detail_id}`

`WRITE`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/details/{detail_id}`; permiso `perm:purchase:purchase_details:update`. Cuerpo (`LineUpdateIn`, parcial; todos opcionales): `company_product_id`, `company_product_presentation_id`, `quantity`, `unit_cost`, `discount_amount`, `tax_percentage` (no admiten `null`: `422 INVALID_FORMAT`), `supplier_product_id`, `expiry_date` (fecha de vencimiento; `null` la borra), `lot_number` (número de lote, 1–120 caracteres recortados; vacío o más largo → `422`; `null` lo borra) y `version` (opcional). Si cambia `company_product_presentation_id` sin `company_product_id`, el producto de la línea se recalcula desde la presentación nueva (si llegan los dos y no coinciden → `422 PRESENTATION_OF_OTHER_PRODUCT`). Cambia solo los campos enviados y recalcula el impuesto con la tasa de la línea: si se omite `tax_percentage`, se conserva la guardada; una línea de un borrador anterior que quedó sin tasa exige enviarla (`422 PURCHASE_TAX_REQUIRED`).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/details/f9b730a5-216e-4723-882a-387c3ae071ef' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "quantity": "2",
    "unit_cost": "500.00",
    "discount_amount": "0",
    "tax_percentage": "19",
    "version": 1
  }'
```
Respuesta `200`: compra completa.

Ejemplo de respuesta `200` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "f9b730a5-216e-4723-882a-387c3ae071ef",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": null,
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 10. `DELETE /companies/{company_id}/purchases/{purchase_id}/details/{detail_id}`

`WRITE`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/details/{detail_id}?version=3`; permiso `perm:purchase:purchase_details:delete`. `version` como parámetro de consulta (≥ 1), opcional: si se envía y no coincide → `409 VERSION_CONFLICT`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS -X DELETE 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/details/f9b730a5-216e-4723-882a-387c3ae071ef?version=1' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: compra completa sin la línea.

Ejemplo de respuesta `200` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "f9b730a5-216e-4723-882a-387c3ae071ef",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": null,
  "number": null,
  "sequence_value": null,
  "status": "DRAFT",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": null,
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": null,
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 11. `POST /companies/{company_id}/purchases/{purchase_id}/confirmation`

| | |
|---|---|
| Clasificación | `HIGH_RISK` · asigna el número consecutivo y congela la compra; **no mueve inventario** |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/confirmation` |
| Permiso | `perm:purchase:purchases:update` |
| Cabeceras | `Authorization`, `Content-Type: application/json`, **`Idempotency-Key`** |

Cuerpo (`VersionIn`): `{"version": 3}`, con `version` opcional; se acepta `{}` o ningún cuerpo.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/confirmation' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Idempotency-Key: 94419401-f0a8-48c6-8808-8e6d93d898fc' \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Respuesta `200`: `PurchaseResponse` con `status: "CONFIRMED"`, `receipt_status: "PENDING"`, `number`, `sequence_value`, `purchase_sequence_id` y *snapshots* congelados.

Ejemplo de respuesta `200` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": "4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b",
  "number": "C-000045",
  "sequence_value": 45,
  "status": "CONFIRMED",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": "PENDING",
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": "C-000045",
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

Secuencia verificada en el código: acceso a la sucursal e idempotencia; validación completa de referencias (solo contado, método de pago, presentaciones, costos) fuera de transacción; después, en una transacción: revalida estado, versión, líneas y operación en curso, refresca y congela *snapshots* y `due_date`, asigna el número del período y pasa a `CONFIRMED`; la operación `CONFIRM` queda `SUCCEEDED`. La confirmación es **local y atómica**: un error de numeración responde `409` sin efectos.

Errores propios: `422 PURCHASE_WITHOUT_LINES`; `409 PURCHASE_TAX_NOT_CONFIGURED` («Una o más líneas no tienen tasa de impuesto de compra: configure la tasa del producto (0 es válido) o ajuste la de la línea antes de confirmar.»; `errors[]` indica las líneas): solo ocurre con borradores anteriores a la tasa obligatoria cuyas líneas quedaron sin tasa; se corrige guardando la línea con `tax_percentage` (operación 9); `409 PURCHASE_TAX_CHANGED` (la tasa predeterminada del producto cambió desde que se guardó la línea: vuelva a guardar la línea): solo en líneas antiguas con origen `PRODUCT_DEFAULT`, nunca en líneas nuevas; `409 PRICING_POLICY_NOT_CONFIGURED` (presentaciones sin política de ganancia aplicable en una lista activa y vigente de la moneda de la compra, y que no se pudieron asignar porque la lista predeterminada no tiene una sola política activa: configúrela en Commercial Relationship); `409 SEQUENCE_NOT_CONFIGURED` (solo si no hay secuencia y no se puede crear la de la sucursal: su serie `OC-<código>` está desactivada o Operational Context no informa el código) / `SEQUENCE_EXHAUSTED`; `409 DUPLICATE_PRESENTATION_IN_PURCHASE`; `409 INVALID_STATUS`, `VERSION_CONFLICT`, `OPERATION_IN_PROGRESS`, `IDEMPOTENCY_KEY_CONFLICT`, `REFERENCES_NOT_ELIGIBLE`; `422 IDEMPOTENCY_KEY_REQUIRED`. En todos los casos el borrador se conserva.

Asignación a la política predeterminada (2026-12-06, todo o nada D29): antes de revisar la cobertura, la confirmación mete las presentaciones sin política en la única política activa de la lista predeterminada ([CR 90](commercial-relationship.md#90-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyassign)). Si la confirmación falla después (por ejemplo `APPLICATION_USER_INACTIVE` o `SEQUENCE_NOT_CONFIGURED`), esas asignaciones se cierran con [CR 91](commercial-relationship.md#91-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyunassign) y el error trae `rollback` con la pieza `pricing_policy`. Si no se asignó nada, el error sale sin `rollback`.

### 12. `POST /companies/{company_id}/purchases/{purchase_id}/receipt`

| | |
|---|---|
| Clasificación | `HIGH_RISK` · **ingresa la mercancía en Inventory** (entrada en unidad base con costo) |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/receipt` |
| Permiso | `perm:purchase:purchases:update` |
| Cabeceras | `Authorization`, `Content-Type: application/json`, **`Idempotency-Key`** |

Cuerpo (`ReceiptIn`, opcional desde 2026-12-06): `{"version": 4, "full_receipt_confirmed": true}`, `{}` o ningún cuerpo; los dos campos son opcionales. Enviar la recepción ya declara que se recibió **toda** la compra, así que `full_receipt_confirmed` omitido vale `true`; no hay recepciones parciales ni por línea. Enviar `false` se rechaza con `422 FULL_RECEIPT_NOT_CONFIRMED` (verificado en el código).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/receipt' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Idempotency-Key: aa29bb14-1269-4404-84bd-7605c5b42329' \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "full_receipt_confirmed": true
  }'
```

Respuesta `200`: `PurchaseResponse` con `receipt_status: "RECEIVED"`, `received_at`, `received_by_user_id`, `inventory_operation_id`.

Ejemplo de respuesta `200` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": "4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b",
  "number": "C-000045",
  "sequence_value": 45,
  "status": "CONFIRMED",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": "5f6a7b8c-9d0e-4f1a-8b2c-3d4e5f6a7b8c",
  "inventory_operation_description": "Entrada al inventario por la recepción de la compra",
  "receipt_status": "RECEIVED",
  "received_at": "2026-10-19T16:30:00Z",
  "received_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "received_by_name": "Operario DAO",
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": "C-000045",
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

Reglas: la compra debe estar `CONFIRMED`, no recibida, sin operación en curso y, si se envía `version`, con la versión vigente; los costos congelados deben ser positivos. No se revalidan proveedor ni productos (Inventory valida los productos al aplicar la entrada). Se registra la operación `RECEIVE` `PENDING` cuyo `id` es la clave de la entrada en Inventory; con la entrada aplicada se completa. Si Inventory no responde, la operación queda `PENDING` y la respuesta es `503` con el `operation_id`: reintente con la **misma** `Idempotency-Key` o consulte la operación (14/15); nunca habrá dos entradas. Tras la recepción, en la misma transacción se registran los costos reales para la actualización automática de precios en Commercial Relationship.

**Lote y vencimiento** (desde 2026-12-22): cada línea viaja a Inventory con `lot_number` si tiene lote y con `expiry_date` (`AAAA-MM-DD`) si tiene fecha de vencimiento, cada uno por su lado; una línea sin ninguno de los dos se envía como antes, sin esas claves. Con `lot_number`, Inventory crea el lote del producto en la sucursal o reutiliza el que ya existe con ese número, y lo enlaza al movimiento de entrada. Si la línea no trae lote, Inventory crea un lote automático (`AUTO-…`) con el vencimiento, si se dio, para que las ventas puedan descontar por lote (FEFO: primero el que vence antes). Si el lote ya existe en Inventory con **otra** fecha de vencimiento, Inventory rechaza toda la entrada y la recepción responde `409 PURCHASE.INVENTORY_REJECTED` con `details.inventory_code: "LOT_EXPIRY_MISMATCH"`; la operación `RECEIVE` queda `FAILED` y la compra sigue `CONFIRMED` sin recibir. Como las líneas de una compra confirmada ya no se pueden editar, reintentar envía el mismo lote y vuelve a fallar: hay que anular la compra (ficha 13) y registrarla de nuevo con el lote o la fecha correctos.

Ejemplo: crear la compra con una línea con lote y vencimiento (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
    "operation_date": "2026-10-19",
    "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
    "lines": [
      {
        "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
        "quantity": "10",
        "unit_cost": "50000.00",
        "tax_percentage": "19",
        "lot_number": "L-2027-0315",
        "expiry_date": "2027-03-15"
      }
    ]
  }'
```

Ejemplo: corregir el lote de una línea del borrador antes de confirmar (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/details/b1a1e4be-5fb8-42b0-81c5-ca85b2fdcea6' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "lot_number": "L-2027-0316",
    "expiry_date": "2027-03-16"
  }'
```

Respuesta de la recepción cuando el lote ya existe en Inventory con otra fecha (`409`; valores ilustrativos, el resto de campos según el formato de error común):

```json
{
  "code": "PURCHASE.INVENTORY_REJECTED",
  "details": {
    "inventory_code": "LOT_EXPIRY_MISMATCH",
    "inventory_status": 422
  }
}
```

Errores: `409 INVALID_STATUS` (no confirmada o ya recibida), `409 INVENTORY_REJECTED` (con `details.inventory_code`, p. ej. `LOT_EXPIRY_MISMATCH`), `409 OPERATION_IN_PROGRESS`, `409 VERSION_CONFLICT`, `409 IDEMPOTENCY_KEY_CONFLICT`, `403 BRANCH_ACCESS_DENIED`, `503`.

### 13. `POST /companies/{company_id}/purchases/{purchase_id}/cancellation`

| | |
|---|---|
| Clasificación | `HIGH_RISK` · anula la compra y, si estaba recibida, **revierte la entrada de inventario** |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/cancellation` |
| Permiso | `perm:purchase:purchases:delete` |
| Cabeceras | `Authorization`, `Content-Type: application/json`, **`Idempotency-Key`** |

Cuerpo (`CancelIn`): `version` (≥ 1, opcional) y `reason` (obligatorio, no vacío, ≤ 1000).

Reglas: `DRAFT` o `CONFIRMED` pendiente de recepción → `CANCELLED` en una transacción local sin Inventory (conserva el número si lo tiene). `CONFIRMED` recibida → operación `CANCEL` `PENDING`, reverso exacto de `inventory_operation_id` y después `CANCELLED` (conserva número y datos de recepción); si el reverso falla, `FAILED` y la compra sigue `CONFIRMED`; si la mercancía ya se consumió, `409 INVENTORY_ALREADY_CONSUMED`. No revalida proveedor ni productos. Errores: `422 REASON_REQUIRED`, `409 INVALID_STATUS` (ya anulada), `VERSION_CONFLICT`, `OPERATION_IN_PROGRESS`, `IDEMPOTENCY_KEY_CONFLICT`, `INVENTORY_REJECTED`, `403`, `404`, `503`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/cancellation' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Idempotency-Key: 1172772c-e6c5-4e3a-87f3-a2d0f4775be3' \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "reason": "Solicitud del cliente"
  }'
```

Ejemplo de respuesta `200` (`PurchaseResponse`; valores ilustrativos):

```json
{
  "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "company_name": "Droguería DAO S.A.S.",
  "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "branch_code": "PPAL",
  "branch_name": "Sede Principal",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "supplier_name_snapshot": "Distribuidora Farma S.A.S.",
  "supplier_identification_snapshot": "NIT 900123456-8",
  "supplier_payment_condition_id": null,
  "payment_condition_code_snapshot": "CASH",
  "payment_terms_days_snapshot": 0,
  "due_date": "2026-10-19",
  "payment_method_id": "b7c8d9e0-f1a2-4b3c-8d4e-5f6a7b8c9d05",
  "payment_method_code_snapshot": "CASH",
  "payment_method_name_snapshot": "Efectivo",
  "purchase_sequence_id": "4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b",
  "number": "C-000045",
  "sequence_value": 45,
  "status": "CANCELLED",
  "operation_date": "2026-10-19",
  "promised_delivery_at": null,
  "supplier_document_number": null,
  "currency_code": "COP",
  "observations": "Entrega en mostrador",
  "subtotal": "1600.00",
  "discount_total": "0.00",
  "tax_total": "0.00",
  "total": "1600.00",
  "inventory_operation_id": null,
  "inventory_operation_description": null,
  "receipt_status": "PENDING",
  "received_at": null,
  "received_by_user_id": null,
  "received_by_name": null,
  "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "created_by_name": "Operario DAO",
  "cancelled_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "cancelled_by_name": "Operario DAO",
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
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_number": "C-000045",
      "line_number": 1,
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "product_code_snapshot": "PRD-0001",
      "product_name_snapshot": "Acetaminofén 500 mg",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "presentation_code_snapshot": "UN",
      "presentation_name_snapshot": "Unidad",
      "supplier_product_id": null,
      "supplier_product_description": null,
      "supplier_lead_time_snapshot_hours": null,
      "base_quantity_factor_snapshot": "1.00000000",
      "unit_code_snapshot": "UN",
      "quantity": "2",
      "unit_cost": "500.00",
      "discount_amount": "0",
      "tax_amount": "0",
      "tax_percentage": "19",
      "tax_percentage_source": "LINE_OVERRIDE",
      "warnings": [],
      "subtotal": "1600.00",
      "total": "1600.00",
      "base_quantity": "2.0000",
      "inventory_unit_cost": "500.00",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
    }
  ]
}
```

### 14. `GET /companies/{company_id}/purchases/{purchase_id}/operations`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/operations`; permiso `perm:purchase:purchase_operations:read`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/operations' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: **array** de `OperationResponse` con `id`, `purchase_id`, `operation_type` (`CONFIRM`, `RECEIVE`, `CANCEL`), `status` (`PENDING`, `SUCCEEDED`, `FAILED`), `correlation_id`, `error_code`, `error_details`, `inventory_operation_id`, `started_at`, `updated_at`, `completed_at`.

```json
[
  {
    "id": "6c7d8e9f-0a1b-4c2d-8e3f-4a5b6c7d8e9f",
    "purchase_id": "4a5b6c7d-8e9f-4a0b-9c1d-2e3f4a5b6c7d",
    "operation_type": "RECEIVE",
    "status": "SUCCEEDED",
    "correlation_id": "2f3e4d5c-6b7a-4899-8a1b-2c3d4e5f6a7b",
    "error_code": null,
    "error_details": null,
    "inventory_operation_id": "7d8e9f0a-1b2c-4d3e-8f4a-5b6c7d8e9f0a",
    "started_at": "2026-10-20T09:00:00Z",
    "updated_at": "2026-10-20T09:00:03Z",
    "completed_at": "2026-10-20T09:00:03Z"
  }
]
```

### 15. `GET /companies/{company_id}/purchase-operations/{operation_id}`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-operations/{operation_id}`; permiso `perm:purchase:purchase_operations:read`. `operation_id` = `pending_operation_id` o `id` de la operación 14.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-operations/1741498a-d933-4d84-899c-9b85ba801695' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `OperationResponse`; `404`.

Ejemplo de respuesta `200` (`OperationResponse`; valores ilustrativos):

```json
{
  "id": "1741498a-d933-4d84-899c-9b85ba801695",
  "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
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

### 16. `POST /companies/{company_id}/purchases/{purchase_id}/lifecycle-events`

| | |
|---|---|
| Clasificación | `WRITE` · registra un hito logístico inmutable (no cambia `version` ni `status`) |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/lifecycle-events` |
| Permiso | `perm:purchase:purchase_lifecycle_events:create` |
| Alcance | Empresa + acceso a la sucursal de la compra |

Cuerpo (`LifecycleEventIn`; rechaza campos adicionales):

| Campo | Tipo | Obligatorio | Validación |
|---|---|---|---|
| `event_type` | enum | Sí | `ORDERED`, `SUPPLIER_DISPATCHED`, `ARRIVED`, `RECEIVED`, `AVAILABLE_FOR_SALE` |
| `occurred_at` | date-time | Sí | No más de 5 min en el futuro (`EVENT_IN_FUTURE`); coherente con el orden de los hitos vigentes (`EVENT_OUT_OF_ORDER`, con `conflicting_event_type`) |
| `source` | enum | Sí | `USER`, `SUPPLIER`, `INTEGRATION`, `SYSTEM` |
| `notes` | string \| null | No | ≤ 2000 |

Estados en los que se admite cada hito: `ORDERED`, `SUPPLIER_DISPATCHED` y `ARRIVED` en `DRAFT` o `CONFIRMED`; `RECEIVED` y `AVAILABLE_FOR_SALE` solo en `CONFIRMED` **y después de la recepción** (operación 12). Fuera de eso, `409 PURCHASE.EVENT_NOT_ALLOWED_IN_STATUS` (o `PURCHASE_NOT_RECEIVED`). Un hito erróneo se corrige registrando otro del mismo tipo, que pasa a ser el vigente.

```json
{
  "event_type": "SUPPLIER_DISPATCHED",
  "occurred_at": "2026-10-20T08:30:00Z",
  "source": "SUPPLIER",
  "notes": "Guía 12345"
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/lifecycle-events' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "event_type": "SUPPLIER_DISPATCHED",
    "occurred_at": "2026-10-20T08:30:00Z",
    "source": "SUPPLIER",
    "notes": "Guía 12345"
  }'
```

Respuesta `201` (`LifecycleEventResponse`): `id`, `purchase_id`, `event_type`, `occurred_at`, `recorded_by_user_id`, `source`, `notes`, `created_at`, `created_by`, `is_current`.

Ejemplo de respuesta `201` (`LifecycleEventResponse`; valores ilustrativos):

```json
{
  "id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "event_type": "RECEIVED",
  "occurred_at": "2026-10-19T15:04:05Z",
  "recorded_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "source": "USER",
  "notes": "Nota ilustrativa",
  "created_at": "2026-10-19T15:04:05Z",
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "is_current": true
}
```

### 17. `GET /companies/{company_id}/purchases/{purchase_id}/lifecycle-events`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchases/{purchase_id}/lifecycle-events`; permiso `perm:purchase:purchase_lifecycle_events:read`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchases/4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e/lifecycle-events' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200` (`TimelineResponse`):

```json
{
  "items": [
    {
      "id": "8e9f0a1b-2c3d-4e4f-8a5b-6c7d8e9f0a1b",
      "purchase_id": "4a5b6c7d-8e9f-4a0b-9c1d-2e3f4a5b6c7d",
      "event_type": "ORDERED",
      "occurred_at": "2026-10-19T16:30:00Z",
      "recorded_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "source": "USER",
      "notes": null,
      "created_at": "2026-10-19T16:30:05Z",
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "is_current": true
    }
  ],
  "current": {"ORDERED": "8e9f0a1b-2c3d-4e4f-8a5b-6c7d8e9f0a1b"},
  "intervals": [],
  "total_lead_time_hours": null
}
```

`current` mapea cada tipo de hito a su registro vigente; `intervals[]` (`from`, `to`, `hours`) son los tiempos entre hitos vigentes consecutivos y `total_lead_time_hours` el total (`null` hasta tener los extremos).

### 18. `POST /companies/{company_id}/purchase-sequences`

`WRITE`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences`; permiso `perm:purchase:purchase_sequences:create`. Cuerpo (`SequenceIn`), respuesta (`SequenceResponse` con `document_kind: "PURCHASE"`) y reglas **idénticas** a las secuencias de Sales ([ver Sales, operación 16](sales.md#16-post-companiescompany_idsale-sequences)): `branch_id` opcional, `series_code` `^[A-Z0-9_-]{1,40}$`, `prefix` (≤ 20, letras mayúsculas y dígitos con guiones internos: `^[A-Z0-9]+(-[A-Z0-9]+)*$`, por ejemplo `OC-PPAL`), `separator` (`-`, `/`, `.`, `_`, vacío), `initial_number` (1–10¹⁷), `maximum_number` (opcional, ≤ 10¹⁸), `number_length` (1–18), `reset_policy` (`NEVER`, `YEARLY`, `MONTHLY`). A lo sumo una secuencia activa por alcance (`409 SEQUENCE_ALREADY_ACTIVE`).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences' \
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
    "reset_policy": "NEVER"
  }'
```

Ejemplo de respuesta `201` (`SequenceResponse`; valores ilustrativos):

```json
{
  "id": "bf15e2c9-5389-48a2-8013-a5528d8e92c8",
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

### 19. `GET /companies/{company_id}/purchase-sequences`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences`; permiso `perm:purchase:purchase_sequences:read`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200` (`SequenceList`): `{"items": [SequenceResponse, …]}` con `counters[]` (`period_key`, `current_number`, `next_number_preview`).

### 20. `GET /companies/{company_id}/purchase-sequences/{sequence_id}`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences/{sequence_id}`. `200` con `SequenceResponse`; `404`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1' \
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

### 21. `PUT /companies/{company_id}/purchase-sequences/{sequence_id}`

`WRITE`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences/{sequence_id}`; permiso `perm:purchase:purchase_sequences:update`. Cuerpo (`SequenceUpdateIn`, parcial): campos de la operación 18, todos opcionales (`series_code`, `prefix`, `separator`, `initial_number`, `number_length`, `reset_policy` no admiten `null`), y `version` (opcional). Tras el primer número asignado, el formato es inmutable (`409 SEQUENCE_IN_USE`); solo `maximum_number` puede cambiar sin quedar por debajo de un contador.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1' \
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

### 22. `POST /companies/{company_id}/purchase-sequences/{sequence_id}/deactivate`

`HIGH_RISK` (sin secuencia activa aplicable, la confirmación crea la automática `OC-<código>` de la sucursal; si la desactivada es justamente esa, falla con `409 SEQUENCE_NOT_CONFIGURED`). URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences/{sequence_id}/deactivate`; cuerpo `{"version": 1}` (`version` opcional; se acepta `{}` o ningún cuerpo); respuesta `200` con `is_active: false`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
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

### 23. `POST /companies/{company_id}/purchase-sequences/{sequence_id}/reactivate`

`WRITE`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences/{sequence_id}/reactivate`; cuerpo `{"version": 2}` (`version` opcional; se acepta `{}` o ningún cuerpo); respuesta `200` con `is_active: true`; `409 SEQUENCE_ALREADY_ACTIVE` si ya hay otra activa en el mismo alcance.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences/d9cd7378-6b8f-4e54-8171-39db2f8ebfe1/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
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

### 24. `GET /companies/{company_id}/purchase-reports/period`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-reports/period` |
| Permiso | `perm:purchase:purchases:read` (solo membresía; sin asignación a la sucursal) |

| Parámetro | Tipo | Obligatorio | Validación |
|---|---|---|---|
| `date_from`, `date_to` | date | Sí | Inclusivas; `to` ≥ `from`; ≤ 1 096 días |
| `branch_id` | UUID, repetible | No | Máx. 100 |
| `category` | repetible | No | `RECEIVED`, `PENDING_RECEIPT`, `CANCELLED` (máx. 3) |
| `page`, `page_size` | integer | No | `page_size` 1–100, por defecto **50** |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-reports/period?date_from=2026-10-01&date_to=2026-10-19&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`PeriodPage`; valores ilustrativos):

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-19",
  "branch_ids": [],
  "items": [
    {
      "id": "4a5b6c7d-8e9f-4a0b-9c1d-2e3f4a5b6c7d",
      "operation_date": "2026-10-19",
      "received_at": "2026-10-20T09:00:03Z",
      "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "supplier_name": "Distribuidora Ejemplo S.A.S.",
      "supplier_identification_snapshot": "NIT 900123456-7",
      "supplier_identification": "NIT 900123456-8",
      "number": "C-000045",
      "supplier_document_number": "FV-8891",
      "status": "CONFIRMED",
      "category": "RECEIVED",
      "receipt_status": "RECEIVED",
      "currency_code": "COP",
      "total": "595000.00"
    }
  ],
  "totals": [
    {
      "currency_code": "COP",
      "received_count": 1,
      "received_total": "595000.00",
      "pending_receipt_count": 0,
      "pending_receipt_total": "0.00",
      "cancelled_count": 0,
      "cancelled_total": "0.00",
      "effective_total": "595000.00"
    }
  ],
  "page": 1,
  "page_size": 50,
  "total_records": 1,
  "total_pages": 1
}
```

Reglas: compras no `DRAFT` por `operation_date`; `category` deriva del estado: `RECEIVED` (confirmada y recibida), `PENDING_RECEIPT` (confirmada sin recibir), `CANCELLED` (anulada, aunque se hubiera recibido). `totals` es del período completo por moneda; `effective_total` = recibidas + pendientes. Orden: `operation_date`, `number`, `id`. Lo consume Business Reporting.

### 25. `GET /companies/{company_id}/purchase-history`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-history` |
| Permiso | `perm:purchase:purchases:read` |

Todas las compras que llevan un documento del proveedor (`supplier_document_number`), incluidas las anuladas, de la más reciente a la más antigua: es el historial del documento que el listado (ficha 4) resume en una fila.

| Parámetro | Dónde | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | Membresía | [company_id](../parametros/company-id.md) |
| `supplier_document_number` | query | string | Sí | 1–100, coincidencia exacta | `supplier_document_number` de una fila del listado (ficha 4) |
| `company_supplier_id` | query | UUID | No | — | Limita a un proveedor (dos proveedores pueden usar el mismo número) · [company_supplier_id](../parametros/supplier-id.md) |
| `page`, `page_size` | query | integer | No | 1–100, por defecto 20 | — |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS -G 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-history' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  --data-urlencode 'supplier_document_number=FV-8891'
```

Respuesta `200` (`PurchasePage`, los mismos campos de la ficha 4; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "number": "C-000045",
      "supplier_document_number": "FV-8891",
      "supplier_name": "Distribuidora Farma S.A.S.",
      "supplier_identification_snapshot": "NIT 900123456-7",
      "status": "CONFIRMED",
      "receipt_status": "PENDING",
      "operation_date": "2026-10-19",
      "currency_code": "COP",
      "total": "1600.00",
      "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "created_by_name": "Operario DAO",
      "registered_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "registered_by_name": "Operario DAO",
      "created_at": "2026-10-19T15:04:05Z",
      "confirmed_at": "2026-10-19T15:10:00Z",
      "received_at": null,
      "cancelled_at": null
    },
    {
      "id": "0a1b2c3d-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
      "number": null,
      "supplier_document_number": "FV-8891",
      "supplier_name": "Distribuidora Farma S.A.S.",
      "supplier_identification_snapshot": "NIT 900123456-7",
      "status": "CANCELLED",
      "receipt_status": null,
      "operation_date": "2026-10-19",
      "currency_code": "COP",
      "total": "1600.00",
      "created_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "created_by_name": "Operario DAO",
      "registered_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "registered_by_name": "Operario DAO",
      "created_at": "2026-10-19T14:50:00Z",
      "confirmed_at": null,
      "received_at": null,
      "cancelled_at": "2026-10-19T14:55:00Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 2,
  "total_pages": 1
}
```

Errores: sin `supplier_document_number` → `422 PURCHASE.VALIDATION_ERROR`; sin membresía en la empresa → `404 PURCHASE.NOT_FOUND`. Un documento que no está en ninguna compra devuelve `items: []`.

### 26. `POST /companies/{company_id}/purchase-sequences:ensure-branch`

| | |
|---|---|
| Clasificación | `WRITE` |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences:ensure-branch` |
| Permiso | `perm:purchase:purchase_sequences:create` |
| Alcance | Membresía `ACTIVE` en la empresa, o la identidad técnica de Operational Context |

Deja numeración de compras a una sucursal. Si la sucursal ya tiene una secuencia activa, o la empresa tiene una para todas sus sucursales, no crea nada y responde `200` con esa (`ALREADY_EXISTS`): las secuencias creadas a mano conservan su prioridad. Si no hay ninguna, crea `OC-<código de la sucursal>` (código y prefijo iguales, separador `-`, 6 dígitos, sin reinicio, sin máximo) y responde `201` (`CREATED`). La llama Operational Context al crear una sucursal; también la usa la confirmación cuando falta numeración.

También acepta la identidad técnica de Operational Context (token `client_credentials` del cliente `operational-context-service`, configurable con `NUMBERING_TECHNICAL_CLIENT_ID`), que usa el alta de una empresa (`POST /companies:onboard`) para dejar numeración a la sede principal cuando quien la da de alta todavía no es miembro. A esa identidad no se le exige membresía, la secuencia queda con su `sub` en `created_by` y la auditoría va sin `application_user_id`. Cualquier otra cuenta de servicio recibe `403`.

Cuerpo (`SequenceEnsureIn`): `branch_id` (UUID, obligatorio).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences:ensure-branch' \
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
    "document_kind": "PURCHASE",
    "series_code": "OC-PPAL",
    "prefix": "OC-PPAL",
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

Errores: `422 VALIDATION_ERROR` con `BRANCH_NOT_FOUND` (sucursal de otra empresa o inexistente); `409 REFERENCES_NOT_ELIGIBLE` con `BRANCH_INACTIVE`; `409 SEQUENCE_IN_USE` si la serie `OC-<código>` existe pero alguien la desactivó (no se vuelve a crear); `409 SEQUENCE_NOT_CONFIGURED` si Operational Context no informa un código de sucursal utilizable.

### 27. `DELETE /companies/{company_id}/purchase-sequences/{sequence_id}`

| | |
|---|---|
| Clasificación | `HIGH_RISK` |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-sequences/{sequence_id}` |
| Permiso | `perm:purchase:purchase_sequences:create` |
| Alcance | Membresía `ACTIVE` en la empresa, o la identidad técnica de Operational Context |

Borra una secuencia recién creada que nunca asignó números. La llama Operational Context, con el token de quien creó la sucursal, para deshacer la numeración que dejó la operación 26 cuando el alta de la sucursal falla después (todo o nada, regla D29). Solo se puede borrar si la creó el mismo usuario (`created_by` igual al `sub` del token), no cambió desde entonces (`version` 1), no tiene contadores y ninguna compra la usa. Una secuencia que ya numeró una compra tampoco se puede borrar en la base de datos (disparador `tr_purchase_sequences_no_delete`). Deja el evento de auditoría `DELETE_PURCHASE_SEQUENCE` con los valores anteriores. Sin cuerpo.

También acepta la identidad técnica de Operational Context (`operational-context-service`), que usa el alta de una empresa para deshacer la numeración de la sede principal: solo descarta las secuencias que esa misma identidad creó, sin exigir membresía. Cualquier otra cuenta de servicio recibe `403`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X DELETE 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-sequences/4e5f6a7b-8c9d-4e0f-9a1b-2c3d4e5f6a7b' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `204` sin cuerpo.

Errores: `404 NOT_FOUND` si la secuencia no existe en la empresa (Operational Context lo toma como ya deshecho); `409 SEQUENCE_DISCARD_NOT_ALLOWED` («Solo se puede descartar una secuencia recién creada por el mismo usuario, sin cambios y que nunca asignó números ni la usa ninguna compra.»); `403 FORBIDDEN` sin el permiso; `403 OPERATIONAL_ACCESS_DENIED` o `404` sin membresía.

### 28. `GET /companies/{company_id}/purchase-aggregates/by-product`

| | |
|---|---|
| Clasificación | `READ` |
| URL | `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-aggregates/by-product` |
| Permiso | `perm:purchase:purchases:read` |
| Alcance | Membresía `ACTIVE` en la empresa (sin asignación a la sucursal) |

Agrupa por producto y moneda las compras efectivas del período: solo `CONFIRMED` (recibidas y pendientes de recepción); las anuladas y los borradores nunca cuentan. Es la fuente del reporte «Compras mes a mes» de [Business Reporting](business-reporting.md#12-get-companiescompany_idreportspurchases-by-month), que la llama una vez por mes.

| Parámetro | Tipo | Obligatorio | Valores |
|---|---|---|---|
| `date_from`, `date_to` | date `AAAA-MM-DD` | Sí | Ambos incluidos, por `operation_date`; `date_to` ≥ `date_from` (`INVALID_DATE_RANGE`); máximo 1 096 días (`PERIOD_TOO_LONG`) |
| `branch_id` | UUID, repetible | No | Máx. 100; sin él, toda la empresa |
| `order_by` | `amount` \| `quantity_base` \| `purchases_count` | No (`amount`) | `amount` ordena por importe dentro de cada moneda; `quantity_base`, por cantidad en unidad base; `purchases_count`, por compras en que aparece el producto (en empate, por importe) |
| `limit` | integer | No (20) | 1–100 |
| `include_presentations` | boolean | No (`false`) | Agrega el desglose por presentación |
| `include_employees` | boolean | No (`false`) | Agrega en `employees[]` quién registró las compras del producto: `application_user_id`, `name`, `document`, `quantity_base`, `amount`, `purchases_count`, de más a menos compras |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-aggregates/by-product?date_from=2026-10-01&date_to=2026-10-31&limit=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`ByProductOut`; valores ilustrativos):

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-31",
  "branch_ids": [],
  "purchases_status": "CONFIRMED",
  "order_by": "amount",
  "items": [
    {
      "company_product_id": "3f1e2d4c-5b6a-4789-9abc-def012345678",
      "product_code": "A-001",
      "product_name": "Acetaminofén 500 mg",
      "currency_code": "COP",
      "quantity_base": "4000.0000",
      "amount": "1149640.00",
      "purchases_count": 2,
      "presentations": null
    }
  ],
  "totals": [
    {"currency_code": "COP", "purchases_count": 25, "amount": "19574122.70", "total_amount": "20422329.47"}
  ]
}
```

Cálculos: `quantity_base` = Σ `quantity × base_quantity_factor_snapshot`; `amount` = Σ (`subtotal − discount_amount`) de las líneas, sin impuestos; `purchases_count` = compras distintas que incluyen el producto. Código y nombre son los de la línea más reciente del período. `totals` cubre todas las compras efectivas del alcance (no solo los productos devueltos): `amount` es el neto de sus líneas y `total_amount` la suma de su `total`, con impuestos (igual a `effective_total` de la operación 24).

Errores: `422 VALIDATION_ERROR` por fechas, `limit`, `order_by` o un parámetro desconocido; `403 FORBIDDEN` sin el permiso; `404` sin membresía en la empresa.

### 29. `GET /companies/{company_id}/purchase-aggregates/by-status`

`READ`. URL `https://sio-purchase-dev.onrender.com/api/v1/companies/{company_id}/purchase-aggregates/by-status`; permiso `perm:purchase:purchases:read` y membresía en la empresa. Resumen de las compras por estado (`state`), siempre los cuatro y en este orden, aunque alguno tenga 0 compras:

| `state` | Significado |
|---|---|
| `DRAFT` | Borrador |
| `PENDING_RECEIPT` | Confirmada, pero la mercancía aún no se ha recibido |
| `RECEIVED` | Confirmada y recibida: la mercancía ya está en la empresa |
| `CANCELLED` | Anulada (aunque se hubiera recibido) |
 Como el [listado](#4-get-companiescompany_idpurchases), cuenta solo la última compra de cada documento del proveedor (`supplier_document_number`); las compras sin documento cuentan cada una.

| Parámetro | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `date_from` | date | No | Desde esa `operation_date` (incluida); sin ella, sin límite |
| `date_to` | date | No | Hasta esa `operation_date` (incluida); no puede ser anterior a `date_from` (`422 INVALID_DATE_RANGE`) |
| `branch_id` | UUID (repetible) | No | Solo esas sucursales |
| `latest` | integer (0–50) | No (`50`) | Compras más recientes por estado en `latest[]`; `0` deja solo el resumen |

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-purchase-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/purchase-aggregates/by-status?date_from=2026-10-01&date_to=2026-10-31&latest=1' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Respuesta `200` (`ByStatusOut`): en `statuses[]`, por estado, `state`, `purchases_count`, `received_count` (con recepción física; en `CANCELLED`, las que se recibieron antes de anularse), `first_operation_date` y `last_operation_date`, `totals[]` por moneda (Σ `subtotal`, `discount_total`, `tax_total` y `total`), `last_events[]` (compras por su último evento logístico: `ORDERED`, `SUPPLIER_DISPATCHED`, `ARRIVED`, `RECEIVED`, `AVAILABLE_FOR_SALE`; `null` = sin eventos) y `latest[]` con la cabecera de las más recientes, su `state`, el `status` del documento (`DRAFT`, `CONFIRMED` o `CANCELLED`), su `receipt_status` (`RECEIVED`, `PENDING` o `null`), `received_at` y su `last_event`, sin líneas.

Ejemplo de respuesta `200` (`ByStatusOut`; valores ilustrativos):

```json
{
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "date_from": "2026-10-01",
  "date_to": "2026-10-31",
  "branch_ids": [],
  "latest_limit": 1,
  "purchases_count": 44,
  "statuses": [
    {
      "state": "DRAFT",
      "purchases_count": 1,
      "received_count": 0,
      "first_operation_date": "2026-10-20",
      "last_operation_date": "2026-10-20",
      "totals": [
        {
          "currency_code": "COP",
          "purchases_count": 1,
          "subtotal": "300000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "300000.00"
        }
      ],
      "last_events": [
        {
          "last_event": null,
          "purchases_count": 1
        }
      ],
      "latest": [
        {
          "id": "e4f5a6b7-c8d9-4e0f-8a1b-3c4d5e6f7a84",
          "number": null,
          "state": "DRAFT",
          "status": "DRAFT",
          "receipt_status": null,
          "last_event": null,
          "operation_date": "2026-10-20",
          "created_at": "2026-10-20T09:12:00Z",
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "supplier_name": "DISTRIBUIDORA EJEMPLO S.A.S.",
          "supplier_identification": "900123456-7",
          "supplier_document_number": null,
          "supplier_invoice_number": null,
          "registered_by_name": "Carlos Ruiz",
          "currency_code": "COP",
          "subtotal": "300000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "300000.00",
          "received_at": null,
          "cancelled_at": null,
          "cancellation_reason": null
        }
      ]
    },
    {
      "state": "PENDING_RECEIPT",
      "purchases_count": 3,
      "received_count": 0,
      "first_operation_date": "2026-10-17",
      "last_operation_date": "2026-10-19",
      "totals": [
        {
          "currency_code": "COP",
          "purchases_count": 3,
          "subtotal": "1150000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "1150000.00"
        }
      ],
      "last_events": [
        {
          "last_event": "ORDERED",
          "purchases_count": 3
        }
      ],
      "latest": [
        {
          "id": "f5a6b7c8-d9e0-4f1a-9b2c-4d5e6f7a8b95",
          "number": "OC-PPAL-000041",
          "state": "PENDING_RECEIPT",
          "status": "CONFIRMED",
          "receipt_status": "PENDING",
          "last_event": "ORDERED",
          "operation_date": "2026-10-19",
          "created_at": "2026-10-19T16:20:45Z",
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "supplier_name": "DISTRIBUIDORA EJEMPLO S.A.S.",
          "supplier_identification": "900123456-7",
          "supplier_document_number": "FE-88231",
          "supplier_invoice_number": "FE-88231",
          "registered_by_name": "Carlos Ruiz",
          "currency_code": "COP",
          "subtotal": "520000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "520000.00",
          "received_at": null,
          "cancelled_at": null,
          "cancellation_reason": null
        }
      ]
    },
    {
      "state": "RECEIVED",
      "purchases_count": 38,
      "received_count": 38,
      "first_operation_date": "2026-10-01",
      "last_operation_date": "2026-10-18",
      "totals": [
        {
          "currency_code": "COP",
          "purchases_count": 38,
          "subtotal": "17300000.00",
          "discount_total": "120000.00",
          "tax_total": "410000.00",
          "total": "17590000.00"
        }
      ],
      "last_events": [
        {
          "last_event": "RECEIVED",
          "purchases_count": 38
        }
      ],
      "latest": [
        {
          "id": "b7c8d9e0-f1a2-4b3c-9d4e-6f7a8b9cad07",
          "number": "OC-PPAL-000040",
          "state": "RECEIVED",
          "status": "CONFIRMED",
          "receipt_status": "RECEIVED",
          "last_event": "RECEIVED",
          "operation_date": "2026-10-18",
          "created_at": "2026-10-18T10:02:00Z",
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "supplier_name": "DISTRIBUIDORA EJEMPLO S.A.S.",
          "supplier_identification": "900123456-7",
          "supplier_document_number": "FE-88190",
          "supplier_invoice_number": "FE-88190",
          "registered_by_name": "Carlos Ruiz",
          "currency_code": "COP",
          "subtotal": "520000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "520000.00",
          "received_at": "2026-10-18T15:40:00Z",
          "cancelled_at": null,
          "cancellation_reason": null
        }
      ]
    },
    {
      "state": "CANCELLED",
      "purchases_count": 2,
      "received_count": 1,
      "first_operation_date": "2026-10-04",
      "last_operation_date": "2026-10-15",
      "totals": [
        {
          "currency_code": "COP",
          "purchases_count": 2,
          "subtotal": "410000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "410000.00"
        }
      ],
      "last_events": [
        {
          "last_event": "RECEIVED",
          "purchases_count": 1
        },
        {
          "last_event": null,
          "purchases_count": 1
        }
      ],
      "latest": [
        {
          "id": "a6b7c8d9-e0f1-4a2b-8c3d-5e6f7a8b9ca6",
          "number": "OC-PPAL-000033",
          "state": "CANCELLED",
          "status": "CANCELLED",
          "receipt_status": "RECEIVED",
          "last_event": "RECEIVED",
          "operation_date": "2026-10-15",
          "created_at": "2026-10-15T11:05:10Z",
          "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
          "supplier_name": "DISTRIBUIDORA EJEMPLO S.A.S.",
          "supplier_identification": "900123456-7",
          "supplier_document_number": "FE-87990",
          "supplier_invoice_number": "FE-87990",
          "registered_by_name": "Carlos Ruiz",
          "currency_code": "COP",
          "subtotal": "250000.00",
          "discount_total": "0.00",
          "tax_total": "0.00",
          "total": "250000.00",
          "received_at": "2026-10-15T15:00:00Z",
          "cancelled_at": "2026-10-16T08:30:00Z",
          "cancellation_reason": "Factura con precios errados"
        }
      ]
    }
  ]
}
```

## Errores frecuentes

| Respuesta | Causa | Qué hacer |
|---|---|---|
| `422 PURCHASE.VALIDATION_ERROR` con `PURCHASE_TAX_REQUIRED` o `REQUIRED` en `tax_percentage` | La línea no trae tasa de impuesto (o la trae en `null`) | Enviar `tax_percentage` en cada línea (0 a 100; `0` es válido), por ejemplo prellenada con la `purchase_tax_percentage` del producto |
| `403 PURCHASE.BRANCH_ACCESS_DENIED` | Sucursal o empresa inactivas | Ofrecer solo sucursales con `allowed: true` |
| `409 PURCHASE.PURCHASE_TAX_NOT_CONFIGURED` | Solo borradores anteriores a la tasa obligatoria: alguna línea quedó sin tasa | Volver a guardar la línea con `tax_percentage` (operación 9) |
| `409 PURCHASE.PURCHASE_TAX_CHANGED` | Solo líneas antiguas con origen `PRODUCT_DEFAULT`: la tasa del producto cambió tras guardarlas | Volver a guardar la línea con `tax_percentage` |
| `409 PURCHASE.PRICING_POLICY_NOT_CONFIGURED` | Presentación sin política de ganancia aplicable | Configurar la política en Commercial Relationship |
| `409 PURCHASE.DUPLICATE_PRESENTATION_IN_PURCHASE` | Misma presentación en dos líneas | Unificar la línea |
| `409 PURCHASE.INVALID_STATUS` | Escritura fuera de `DRAFT`, recepción sin confirmar o ya recibida, anular una anulada | Bloquear la acción según `status` y `receipt_status` |
| `409 PURCHASE.INVENTORY_ALREADY_CONSUMED` | Anular una compra recibida cuya mercancía ya salió | No es anulable; registrar un ajuste de inventario |
| `409 …VERSION_CONFLICT` / `OPERATION_IN_PROGRESS` / `IDEMPOTENCY_KEY_CONFLICT` | Concurrencia | Recargar; esperar la operación; clave nueva |
| `422 PURCHASE.PURCHASE_WITHOUT_LINES` | Confirmar sin líneas | Agregar líneas |
| `503` con `operation_id` en la recepción | Inventory no respondió | Reintentar con la misma `Idempotency-Key` o consultar la operación |

## Dependencias

| Servicio | Uso |
|---|---|
| Operational Context | Membresía y acceso a la sucursal; código de la sucursal para la numeración automática. Al crear una sucursal llama a la operación 26 y, si el alta falla después, a la 27 para deshacerla |
| Commercial Relationship | Proveedor, productos, presentaciones, productos del proveedor, condiciones de pago, tasa de impuesto de compra, políticas de ganancia; recibe los costos de cada recepción |
| Product Catalog | Unidades y datos globales |
| Party Identity | Identificación del proveedor para el *snapshot* |
| Payment Reference | Método de pago declarado |
| Inventory | Entrada al recibir y reverso al anular |
| Keycloak, Audit | Identidad técnica y eventos de auditoría |

## Cobertura

| Verificación | Resultado |
|---|---|
| Operaciones en el OpenAPI desplegado | 26 (de la 27 a la 29 aún no están desplegadas en esta URL) |
| Operaciones documentadas | 29 |
| Permisos contrastados con el código | Sí (`api/purchases.py`, `operations.py`, `lifecycle_events.py`, `sequences.py`, `purchase_reports.py`, `identity.py`) |
| Esquemas contrastados | Sí (`api/schemas/purchases.py`, `domain/lifecycle.py`, `domain/status.py`, OpenAPI desplegado) |
| Verificado | Lista de compras ordenada por `operation_date` desc, `created_at` desc, `id`; `full_receipt_confirmed: false` → `422 FULL_RECEIPT_NOT_CONFIRMED`; `inventory_unit_cost` sin impuestos |
