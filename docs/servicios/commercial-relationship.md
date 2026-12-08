# Commercial Relationship API

> **Autor:** pipicano25 Anderson Daniel Pipicano Ruiz

[← Índice](../index.md) · [Autenticación](../guias/autenticacion.md) · [Permisos](../guias/permisos.md) · [Errores](../guias/errores.md) · [Parámetros](../parametros/README.md)

## Introducción

Commercial Relationship guarda **lo que cada empresa decide comercialmente**: qué productos del catálogo global adopta (productos y presentaciones empresariales), con qué clientes y proveedores se relaciona, qué productos le suministra cada proveedor y con qué condiciones de pago, y a qué precio vende (listas de precios, precios por presentación, políticas de ganancia y actualización automática de precios tras cada compra). Ventas, Compras, Inventario y Product Inventory Query dependen de este servicio.

## Responsabilidad

- Productos empresariales y presentaciones empresariales (adopción de productos y presentaciones globales de Product Catalog) con su tasa de impuesto de compra.
- Clientes y proveedores de la empresa (sobre identidades de Party Identity); bloqueo de proveedores.
- Productos de proveedor y condiciones de pago de proveedor (tipos de Payment Reference).
- Listas de precios, precios por presentación con vigencia, resolución del precio aplicable a una venta.
- Políticas de ganancia por lista y aplicaciones automáticas de precio a partir de los costos de cada recepción de compra.

## Datos del servicio

| Campo | Valor |
|---|---|
| URL base | `https://sio-commercial-relationship-dev.onrender.com/api/v1` |
| Salud | `https://sio-commercial-relationship-dev.onrender.com/health/live`, `/health/ready` |
| Swagger / OpenAPI | [/docs](https://sio-commercial-relationship-dev.onrender.com/docs) · [/openapi.json](https://sio-commercial-relationship-dev.onrender.com/openapi.json) |
| Formato de error | Problem Details con `code` `COMMERCIAL_RELATIONSHIP.*` y `trace_id` |
| Operaciones en el contrato desplegado | 76 (74 de negocio + 2 de salud); el código local suma 2 para la compra con cualquier proveedor (fichas 77 y 78) y 2 para la venta a cualquier cliente (fichas 79 y 80), aún sin desplegar |
| Verificación | OpenAPI de Render del 2026-10-19 cruzado con `services/commercial-relationship-service` |

## Autenticación y permisos

Todas las rutas salvo `/health/*` exigen `Authorization: Bearer <ACCESS_TOKEN>`. Permisos `perm:commercial-relationship:{recurso}:{accion}`; acciones `read`, `create`, `update` (modificar, reactivar, desbloquear) y `delete` (inactivar, bloquear), salvo las indicadas:

| Recurso | Operaciones | Grupos con lectura (plantilla) | Grupos con escritura |
|---|---|---|---|
| `company_products` | 3–10, resumen de empresas (25), adopción de todo el catálogo (86, 87; la 86 exige también `company_product_presentations:create`) | Todos los grupos | `superadmin`, `admin` (incluido `delete`) |
| `company_product_purchase_taxes` (`update`) | Tasa de impuesto de compra (11, 12) | — | `superadmin` (`perm:all:all:all`), `admin` (`perm:commercial-relationship:all:update`) |
| `company_customers` | 13–18 | Todos | `superadmin`, `admin`; `Ventas` lee y crea (`company_customers:create`); `Compras` solo lee |
| `company_suppliers` | 19–24, 82 (`update`) | Todos | `superadmin`, `admin` (incluido `block`, que usa `delete`) |
| `company_product_presentations` | 26–33 | Todos | `superadmin`, `admin` |
| `supplier_products` | 34–39 | Todos | Ídem |
| `supplier_payment_conditions` | 40–45 | Todos | Ídem |
| `price_lists` | 46–51, 81 (`create`) | Todos | Ídem |
| `price_list_items` | 52–58, resolución de precio (59) | Todos | Ídem |
| `pricing_policy_coverage` (`read`) | Cobertura (60) | `superadmin`, `admin` (comodines) | — |
| `pricing_policies` | 61–70, 81 (`create` y `update`) | `superadmin`, `admin` | `superadmin`, `admin` (incluido `delete`) |
| `automatic_price_update_requests` (`submit`) | 71 | — | Solo identidad técnica de Purchase |
| `automatic_price_applications` (`read`, `resolve`) | 72–74 | `superadmin`, `admin` | `resolve`: `superadmin`, `admin` (explícito) |
| `platform:lookup` | Lecturas por UUID sin membresía | Cuentas técnicas | — |

Los grupos de área leen los recursos de la empresa que necesita su área (salvo políticas de ganancia, su cobertura y las actualizaciones automáticas de precio); solo `Ventas` escribe, al crear clientes.

## Alcance de datos

| Regla | Detalle |
|---|---|
| Empresa | Toda ruta `/companies/{company_id}/…` exige membresía `ACTIVE` del usuario, evaluada en Operational Context (`operational-access`) con su token; sin ella, `404 NOT_FOUND` aunque el cuerpo sea inválido. Operational Context con `403` → `403 OPERATIONAL_ACCESS_DENIED` |
| Recursos por UUID (`/company-products/{id}`, …) | Si no existe → `404` sin consultar Operational Context; si existe, se evalúa la membresía en su `company_id` |
| Lecturas técnicas | Una cuenta de servicio con `platform:lookup` lee por UUID sin membresía (nunca escribe) |
| Escrituras | Exigen empresa `ACTIVE` (`422 COMPANY_INACTIVE`), salvo inactivar |
| Party Identity con `403` | `403 PARTY_IDENTITY_ACCESS_DENIED` |

## Convenciones comunes

- Listas paginadas (`page` ≥ 1, `page_size` 1–100, por defecto 20) con `items`, `page`, `page_size`, `total_records`, `total_pages`. Filtro `status`: `ACTIVE`, `INACTIVE`, `ALL` (proveedores también `BLOCKED`); sin filtro, todas las listas aplican `ACTIVE` por defecto (verificado en el repositorio base del servicio: `status` nulo se sustituye por `ACTIVE`).
- `version` (≥ 1) es **opcional** en todas las escrituras (`PUT`, acciones de estado, impuesto de compra, cambio de precio, acciones de políticas y resolución de aplicaciones): si se envía y no coincide → `409 VERSION_CONFLICT`; si no se envía, se aplica sobre lo vigente. Inactivar/reactivar/desbloquear (`VersionRequest`) aceptan `{"version": n}`, `{}` o ningún cuerpo; transición inválida → `409 INVALID_STATUS_TRANSITION`.
- `PUT` es **parcial**, se admite en cualquier estado y nunca cambia `status`: el cuerpo lleva solo los campos que cambian; un campo ausente no cambia; `null` borra un campo opcional y en uno obligatorio responde `422`. Cuerpo vacío `{}` o solo con `version` → `422`. Las validaciones (vigencias, unicidad, predeterminados, referencias) se aplican sobre el registro combinado; si nada cambia, no se escribe ni sube la versión.
- Todos los modelos rechazan campos adicionales (`422`); `422 IMMUTABLE_FIELD` para campos inmutables.
- Importes y porcentajes son cadenas decimales en las respuestas; en las solicitudes se aceptan número o texto.
- Referencias a otros servicios: inexistentes o de otra empresa → `422` (`GLOBAL_PRODUCT_NOT_FOUND`, `PERSON_IDENTITY_NOT_FOUND`, `ORGANIZATION_IDENTITY_NOT_FOUND`, `COMPANY_PRODUCT_NOT_FOUND`, `COMPANY_SUPPLIER_NOT_FOUND`, `PRESENTATION_NOT_FOUND`, `PAYMENT_CONDITION_TYPE_NOT_FOUND`, `PRICE_LIST_NOT_FOUND`…); existentes pero inactivas o no elegibles → `422` (`*_INACTIVE`, `GLOBAL_PRODUCT_NOT_ELIGIBLE`, `COMPANY_SUPPLIER_BLOCKED`, `PRESENTATION_OF_OTHER_PRODUCT`, `PRESENTATION_NOT_PURCHASABLE`, `PRESENTATION_NOT_SELLABLE`, `CURRENCY_NOT_SUPPORTED`…).
- `503 DEPENDENCY_UNAVAILABLE` con `dependency` (`operational-context`, `product-catalog`, `party-identity`, `payment-reference`, `database`).

Ejemplo de `PUT` parcial (solo cambia `display_name`, sin `version`):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"display_name": "Acetaminofén 500 mg x 10 tabletas"}'
```

## Tabla de endpoints

| # | Método | Ruta relativa | Descripción | Permiso (`perm:commercial-relationship:…`) | Clase | Ficha |
|---|---|---|---|---|---|---|
| 1 | `GET` | `/health/live` (sin prefijo) | Proceso vivo | Ninguno | `READ` | [Ver](#1-get-healthlive) |
| 2 | `GET` | `/health/ready` (sin prefijo) | Base de datos lista | Ninguno | `READ` | [Ver](#2-get-healthready) |
| 3 | `GET` | `/companies/{company_id}/company-products` | Listar productos empresariales | `company_products:read` | `READ` | [Ver](#3-get-companiescompany_idcompany-products) |
| 4 | `POST` | `/companies/{company_id}/company-products` | Adoptar producto global | `company_products:create` | `WRITE` | [Ver](#4-post-companiescompany_idcompany-products) |
| 5 | `POST` | `/companies/{company_id}/company-products/search` | Buscar con continuación por posición | `company_products:read` | `READ` | [Ver](#5-post-companiescompany_idcompany-productssearch) |
| 6 | `POST` | `/company-products/batch-lookup` | Productos por lotes | `company_products:read` | `READ` | [Ver](#6-post-company-productsbatch-lookup) |
| 7 | `GET` | `/company-products/{company_product_id}` | Consultar producto | `company_products:read` | `READ` | [Ver](#7-get-company-productscompany_product_id) |
| 8 | `PUT` | `/company-products/{company_product_id}` | Modificar producto | `company_products:update` | `WRITE` | [Ver](#8-put-company-productscompany_product_id) |
| 9 | `POST` | `/company-products/{company_product_id}/deactivate` | Inactivar producto | `company_products:delete` | `HIGH_RISK` | [Ver](#9-post-company-productscompany_product_iddeactivate) |
| 10 | `POST` | `/company-products/{company_product_id}/reactivate` | Reactivar producto | `company_products:update` | `WRITE` | [Ver](#10-post-company-productscompany_product_idreactivate) |
| 11 | `PUT` | `/company-products/{company_product_id}/purchase-tax` | Tasa de impuesto de compra | `company_product_purchase_taxes:update` | `WRITE` | [Ver](#11-put-company-productscompany_product_idpurchase-tax) |
| 12 | `POST` | `/companies/{company_id}/company-products/purchase-taxes/batch` | Tasas de hasta 100 productos | `company_product_purchase_taxes:update` | `WRITE` | [Ver](#12-post-companiescompany_idcompany-productspurchase-taxesbatch) |
| 13 | `GET` | `/companies/{company_id}/company-customers` | Listar clientes | `company_customers:read` | `READ` | [Ver](#13-get-companiescompany_idcompany-customers) |
| 14 | `POST` | `/companies/{company_id}/company-customers` | Incorporar cliente | `company_customers:create` | `WRITE` | [Ver](#14-post-companiescompany_idcompany-customers) |
| 15 | `GET` | `/company-customers/{company_customer_id}` | Consultar cliente | `company_customers:read` | `READ` | [Ver](#15-get-company-customerscompany_customer_id) |
| 16 | `PUT` | `/company-customers/{company_customer_id}` | Modificar cliente | `company_customers:update` | `WRITE` | [Ver](#16-put-company-customerscompany_customer_id) |
| 17 | `POST` | `/company-customers/{company_customer_id}/deactivate` | Inactivar cliente | `company_customers:delete` | `HIGH_RISK` | [Ver](#17-post-company-customerscompany_customer_iddeactivate) |
| 18 | `POST` | `/company-customers/{company_customer_id}/reactivate` | Reactivar cliente | `company_customers:update` | `WRITE` | [Ver](#18-post-company-customerscompany_customer_idreactivate) |
| 19 | `GET` | `/companies/{company_id}/company-suppliers` | Listar proveedores | `company_suppliers:read` | `READ` | [Ver](#19-get-companiescompany_idcompany-suppliers) |
| 20 | `POST` | `/companies/{company_id}/company-suppliers` | Seleccionar proveedor | `company_suppliers:create` | `WRITE` | [Ver](#20-post-companiescompany_idcompany-suppliers) |
| 21 | `GET` | `/company-suppliers/{company_supplier_id}` | Consultar proveedor | `company_suppliers:read` | `READ` | [Ver](#21-get-company-supplierscompany_supplier_id) |
| 22 | `PUT` | `/company-suppliers/{company_supplier_id}` | Modificar proveedor | `company_suppliers:update` | `WRITE` | [Ver](#22-put-company-supplierscompany_supplier_id) |
| 23 | `POST` | `/company-suppliers/{company_supplier_id}/deactivate` | Inactivar proveedor | `company_suppliers:delete` | `HIGH_RISK` | [Ver](#23-post-company-supplierscompany_supplier_iddeactivate) |
| 24 | `POST` | `/company-suppliers/{company_supplier_id}/reactivate` | Reactivar proveedor | `company_suppliers:update` | `WRITE` | [Ver](#24-post-company-supplierscompany_supplier_idreactivate) |
| 25 | `GET` | `/company-summaries` | Resumen de mis empresas | `company_products:read` | `READ` | [Ver](#25-get-company-summaries) |
| 26 | `GET` | `/companies/{company_id}/company-product-presentations` | Listar presentaciones empresariales | `company_product_presentations:read` | `READ` | [Ver](#26-get-companiescompany_idcompany-product-presentations) |
| 27 | `POST` | `/companies/{company_id}/company-product-presentations` | Adoptar presentación | `company_product_presentations:create` | `WRITE` | [Ver](#27-post-companiescompany_idcompany-product-presentations) |
| 28 | `POST` | `/companies/{company_id}/company-product-presentations/by-products` | Presentaciones de varios productos | `company_product_presentations:read` | `READ` | [Ver](#28-post-companiescompany_idcompany-product-presentationsby-products) |
| 29 | `POST` | `/company-product-presentations/batch-lookup` | Presentaciones por lotes | `company_product_presentations:read` | `READ` | [Ver](#29-post-company-product-presentationsbatch-lookup) |
| 30 | `GET` | `/company-product-presentations/{presentation_id}` | Consultar presentación | `company_product_presentations:read` | `READ` | [Ver](#30-get-company-product-presentationspresentation_id) |
| 31 | `PUT` | `/company-product-presentations/{presentation_id}` | Modificar presentación | `company_product_presentations:update` | `WRITE` | [Ver](#31-put-company-product-presentationspresentation_id) |
| 32 | `POST` | `/company-product-presentations/{presentation_id}/deactivate` | Inactivar presentación | `company_product_presentations:delete` | `HIGH_RISK` | [Ver](#32-post-company-product-presentationspresentation_iddeactivate) |
| 33 | `POST` | `/company-product-presentations/{presentation_id}/reactivate` | Reactivar presentación | `company_product_presentations:update` | `WRITE` | [Ver](#33-post-company-product-presentationspresentation_idreactivate) |
| 34 | `GET` | `/companies/{company_id}/supplier-products` | Listar productos de proveedor | `supplier_products:read` | `READ` | [Ver](#34-get-companiescompany_idsupplier-products) |
| 35 | `POST` | `/companies/{company_id}/supplier-products` | Registrar producto de proveedor | `supplier_products:create` | `WRITE` | [Ver](#35-post-companiescompany_idsupplier-products) |
| 36 | `GET` | `/supplier-products/{supplier_product_id}` | Consultar producto de proveedor | `supplier_products:read` | `READ` | [Ver](#36-get-supplier-productssupplier_product_id) |
| 37 | `PUT` | `/supplier-products/{supplier_product_id}` | Modificar producto de proveedor | `supplier_products:update` | `WRITE` | [Ver](#37-put-supplier-productssupplier_product_id) |
| 38 | `POST` | `/supplier-products/{supplier_product_id}/deactivate` | Inactivar | `supplier_products:delete` | `WRITE` | [Ver](#38-post-supplier-productssupplier_product_iddeactivate) |
| 39 | `POST` | `/supplier-products/{supplier_product_id}/reactivate` | Reactivar | `supplier_products:update` | `WRITE` | [Ver](#39-post-supplier-productssupplier_product_idreactivate) |
| 40 | `GET` | `/companies/{company_id}/supplier-payment-conditions` | Listar condiciones de pago | `supplier_payment_conditions:read` | `READ` | [Ver](#40-get-companiescompany_idsupplier-payment-conditions) |
| 41 | `POST` | `/companies/{company_id}/supplier-payment-conditions` | Registrar condición | `supplier_payment_conditions:create` | `WRITE` | [Ver](#41-post-companiescompany_idsupplier-payment-conditions) |
| 42 | `GET` | `/supplier-payment-conditions/{condition_id}` | Consultar condición | `supplier_payment_conditions:read` | `READ` | [Ver](#42-get-supplier-payment-conditionscondition_id) |
| 43 | `PUT` | `/supplier-payment-conditions/{condition_id}` | Modificar condición | `supplier_payment_conditions:update` | `WRITE` | [Ver](#43-put-supplier-payment-conditionscondition_id) |
| 44 | `POST` | `/supplier-payment-conditions/{condition_id}/deactivate` | Inactivar | `supplier_payment_conditions:delete` | `WRITE` | [Ver](#44-post-supplier-payment-conditionscondition_iddeactivate) |
| 45 | `POST` | `/supplier-payment-conditions/{condition_id}/reactivate` | Reactivar | `supplier_payment_conditions:update` | `WRITE` | [Ver](#45-post-supplier-payment-conditionscondition_idreactivate) |
| 46 | `GET` | `/companies/{company_id}/price-lists` | Listar listas de precios | `price_lists:read` | `READ` | [Ver](#46-get-companiescompany_idprice-lists) |
| 47 | `POST` | `/companies/{company_id}/price-lists` | Crear lista | `price_lists:create` | `WRITE` | [Ver](#47-post-companiescompany_idprice-lists) |
| 48 | `GET` | `/price-lists/{price_list_id}` | Consultar lista | `price_lists:read` | `READ` | [Ver](#48-get-price-listsprice_list_id) |
| 49 | `PUT` | `/price-lists/{price_list_id}` | Modificar lista | `price_lists:update` | `WRITE` | [Ver](#49-put-price-listsprice_list_id) |
| 50 | `POST` | `/price-lists/{price_list_id}/deactivate` | Inactivar lista | `price_lists:delete` | `HIGH_RISK` | [Ver](#50-post-price-listsprice_list_iddeactivate) |
| 51 | `POST` | `/price-lists/{price_list_id}/reactivate` | Reactivar lista | `price_lists:update` | `WRITE` | [Ver](#51-post-price-listsprice_list_idreactivate) |
| 52 | `GET` | `/companies/{company_id}/price-list-items` | Listar precios | `price_list_items:read` | `READ` | [Ver](#52-get-companiescompany_idprice-list-items) |
| 53 | `POST` | `/companies/{company_id}/price-list-items` | Registrar precio | `price_list_items:create` | `WRITE` | [Ver](#53-post-companiescompany_idprice-list-items) |
| 54 | `GET` | `/price-list-items/{price_list_item_id}` | Consultar precio | `price_list_items:read` | `READ` | [Ver](#54-get-price-list-itemsprice_list_item_id) |
| 55 | `PUT` | `/price-list-items/{price_list_item_id}` | Modificar precio | `price_list_items:update` | `WRITE` | [Ver](#55-put-price-list-itemsprice_list_item_id) |
| 56 | `POST` | `/price-list-items/{price_list_item_id}/change-price` | Cambiar precio (cierra y crea) | `price_list_items:update` | `HIGH_RISK` | [Ver](#56-post-price-list-itemsprice_list_item_idchange-price) |
| 57 | `POST` | `/price-list-items/{price_list_item_id}/deactivate` | Inactivar precio | `price_list_items:delete` | `HIGH_RISK` | [Ver](#57-post-price-list-itemsprice_list_item_iddeactivate) |
| 58 | `POST` | `/price-list-items/{price_list_item_id}/reactivate` | Reactivar precio | `price_list_items:update` | `WRITE` | [Ver](#58-post-price-list-itemsprice_list_item_idreactivate) |
| 59 | `POST` | `/companies/{company_id}/applicable-prices/resolve` | Resolver precio aplicable | `price_list_items:read` | `READ` | [Ver](#59-post-companiescompany_idapplicable-pricesresolve) |
| 60 | `POST` | `/companies/{company_id}/pricing-policies/coverage` | Cobertura de políticas de ganancia | `pricing_policy_coverage:read` | `READ` | [Ver](#60-post-companiescompany_idpricing-policiescoverage) |
| 61 | `GET` | `/companies/{company_id}/price-lists/{price_list_id}/pricing-policies` | Listar políticas de una lista | `pricing_policies:read` | `READ` | [Ver](#61-get-companiescompany_idprice-listsprice_list_idpricing-policies) |
| 62 | `POST` | `/companies/{company_id}/price-lists/{price_list_id}/pricing-policies` | Crear política | `pricing_policies:create` | `WRITE` | [Ver](#62-post-companiescompany_idprice-listsprice_list_idpricing-policies) |
| 63 | `GET` | `/pricing-policies/{policy_id}` | Consultar política | `pricing_policies:read` | `READ` | [Ver](#63-get-pricing-policiespolicy_id) |
| 64 | `PUT` | `/pricing-policies/{policy_id}` | Renombrar política | `pricing_policies:update` | `WRITE` | [Ver](#64-put-pricing-policiespolicy_id) |
| 65 | `GET` | `/pricing-policies/{policy_id}/terms` | Historial de porcentajes | `pricing_policies:read` | `READ` | [Ver](#65-get-pricing-policiespolicy_idterms) |
| 66 | `GET` | `/pricing-policies/{policy_id}/presentations` | Presentaciones de la política | `pricing_policies:read` | `READ` | [Ver](#66-get-pricing-policiespolicy_idpresentations) |
| 67 | `POST` | `/pricing-policies/{policy_id}/presentations` | Asignar presentaciones | `pricing_policies:update` | `WRITE` | [Ver](#67-post-pricing-policiespolicy_idpresentations) |
| 68 | `POST` | `/pricing-policies/{policy_id}/percentage` | Cambiar porcentaje | `pricing_policies:update` | `HIGH_RISK` | [Ver](#68-post-pricing-policiespolicy_idpercentage) |
| 69 | `POST` | `/pricing-policies/{policy_id}/presentations/remove` | Retirar presentaciones | `pricing_policies:update` | `WRITE` | [Ver](#69-post-pricing-policiespolicy_idpresentationsremove) |
| 70 | `POST` | `/pricing-policies/{policy_id}/deactivate` | Inactivar política (final) | `pricing_policies:delete` | `HIGH_RISK` | [Ver](#70-post-pricing-policiespolicy_iddeactivate) |
| 71 | `POST` | `/companies/{company_id}/automatic-price-update-requests` | Solicitud de actualización (Purchase) | `automatic_price_update_requests:submit` + identidad técnica | `WRITE` | [Ver](#71-post-companiescompany_idautomatic-price-update-requests) |
| 72 | `GET` | `/companies/{company_id}/automatic-price-applications` | Listar aplicaciones automáticas | `automatic_price_applications:read` | `READ` | [Ver](#72-get-companiescompany_idautomatic-price-applications) |
| 73 | `GET` | `/companies/{company_id}/automatic-price-applications/{application_id}` | Consultar aplicación | `automatic_price_applications:read` | `READ` | [Ver](#73-get-companiescompany_idautomatic-price-applicationsapplication_id) |
| 74 | `POST` | `/companies/{company_id}/automatic-price-applications/{application_id}/resolution` | Resolver administrativamente | `automatic_price_applications:resolve` | `WRITE` | [Ver](#74-post-companiescompany_idautomatic-price-applicationsapplication_idresolution) |
| 75 | `POST` | `/company-suppliers/{company_supplier_id}/block` | Bloquear proveedor | `company_suppliers:delete` | `HIGH_RISK` | [Ver](#75-post-company-supplierscompany_supplier_idblock) |
| 76 | `POST` | `/company-suppliers/{company_supplier_id}/unblock` | Desbloquear proveedor | `company_suppliers:update` | `WRITE` | [Ver](#76-post-company-supplierscompany_supplier_idunblock) |
| 77 | `GET` | `/companies/{company_id}/supplier-candidates` | Organizaciones que pueden ser proveedoras y si ya están asociadas | `company_suppliers:read` | `READ` | [Ver](#77-get-companiescompany_idsupplier-candidates) |
| 78 | `POST` | `/companies/{company_id}/company-suppliers/ensure` | Asegurar el proveedor de una compra (Purchase) | `company_suppliers:ensure` + identidad técnica | `WRITE` | [Ver](#78-post-companiescompany_idcompany-suppliersensure) |
| 79 | `GET` | `/companies/{company_id}/customer-candidates` | Personas u organizaciones que pueden ser clientes y si ya lo son | `company_customers:read` | `READ` | [Ver](#79-get-companiescompany_idcustomer-candidates) |
| 80 | `POST` | `/companies/{company_id}/company-customers/ensure` | Asegurar el cliente de una venta (Sales) | `company_customers:ensure` + identidad técnica | `WRITE` | [Ver](#80-post-companiescompany_idcompany-customersensure) |
| 81 | `POST` | `/companies/{company_id}/pricing-policies:ensure` | Crear o completar la lista y su política de ganancia | `price_lists:create`, `pricing_policies:create`, `pricing_policies:update` | `WRITE` | [Ver](#81-post-companiescompany_idpricing-policiesensure) |
| 82 | `PUT` | `/company-suppliers/{company_supplier_id}/with-organization` | Actualizar el proveedor y su organización | `company_suppliers:update`, `perm:party-identity:organization_identities:update` | `WRITE` | [Ver](#82-put-company-supplierscompany_supplier_idwith-organization) |
| 83 | `POST` | `/companies/{company_id}/company-suppliers/ensure:undo` | Deshacer el proveedor asegurado de una compra fallida (Purchase) | `company_suppliers:ensure` + identidad técnica | `WRITE` | [Ver](#83-post-companiescompany_idcompany-suppliersensureundo) |
| 84 | `POST` | `/companies/{company_id}/company-customers/ensure:undo` | Deshacer el cliente asegurado de una venta fallida (Sales) | `company_customers:ensure` + identidad técnica | `WRITE` | [Ver](#84-post-companiescompany_idcompany-customersensureundo) |
| 85 | `POST` | `/companies/{company_id}/pricing-policies:ensure-all` | Poner todas las presentaciones disponibles de la empresa en una política de ganancia | `price_lists:create`, `pricing_policies:create`, `pricing_policies:update` | `WRITE` | [Ver](#85-post-companiescompany_idpricing-policiesensure-all) |
| 86 | `POST` | `/companies/{company_id}/bulk-adoption-jobs` | Adoptar todo el catálogo global en la empresa | `company_products:create`, `company_product_presentations:create` | `WRITE` | [Ver](#86-post-companiescompany_idbulk-adoption-jobs) |
| 87 | `GET` | `/companies/{company_id}/bulk-adoption-jobs/{job_id}` | Ver el avance de la adopción de todo el catálogo | `company_products:read` | `READ` | [Ver](#87-get-companiescompany_idbulk-adoption-jobsjob_id) |
| 88 | `POST` | `/companies/{company_id}/company-product-presentations/ensure` | Adoptar las presentaciones de una compra (Purchase) | `company_product_presentations:ensure` + identidad técnica | `WRITE` | [Ver](#88-post-companiescompany_idcompany-product-presentationsensure) |
| 89 | `POST` | `/companies/{company_id}/company-product-presentations/ensure:undo` | Deshacer lo adoptado para una compra fallida (Purchase) | `company_product_presentations:ensure` + identidad técnica | `WRITE` | [Ver](#89-post-companiescompany_idcompany-product-presentationsensureundo) |
| 90 | `POST` | `/companies/{company_id}/company-product-presentations/default-pricing-policy:assign` | Meter lo que adoptó una compra en la política de la lista predeterminada (Purchase) | `company_product_presentations:ensure` + identidad técnica | `WRITE` | [Ver](#90-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyassign) |
| 91 | `POST` | `/companies/{company_id}/company-product-presentations/default-pricing-policy:unassign` | Deshacer la asignación a la política predeterminada de una confirmación fallida (Purchase) | `company_product_presentations:ensure` + identidad técnica | `WRITE` | [Ver](#91-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyunassign) |

Las operaciones 75 y 76 (bloqueo y desbloqueo del proveedor) se numeran al final para no alterar las referencias a las demás; con las dos de salud la tabla cubre las 76 operaciones del contrato. Las 77 y 78 (compra con cualquier proveedor) y las 79 y 80 (venta a cualquier cliente) están en el código y aún no en el contrato desplegado, igual que la 81 (crear o completar la lista y su política de ganancia) y la 82 (actualizar el proveedor y su organización). Las 83 y 84 (deshacer el proveedor o el cliente asegurado cuando la compra o la venta falla, regla D29) tampoco están aún en el contrato desplegado. La 85 (todas las presentaciones en una política, una sola solicitud) está solo en el entorno local. Las 88 a 91 (la compra adopta las presentaciones globales de sus líneas y las mete en la política predeterminada, también al confirmar, con su deshacer, 2026-12-06) llegan con el próximo despliegue.

## Operaciones

### 1. `GET /health/live`

`READ`, sin autenticación. `https://sio-commercial-relationship-dev.onrender.com/health/live` → `200` `{"status": "ok"}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/health/live'
```

### 2. `GET /health/ready`

`READ`, sin autenticación. `https://sio-commercial-relationship-dev.onrender.com/health/ready` → `200`; `503` si la base de datos no responde.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/health/ready'
```

Ejemplo de respuesta `200` (`None`; valores ilustrativos):

```json
"texto ilustrativo"
```

### 3. `GET /companies/{company_id}/company-products`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-products`; permiso `company_products:read`. Parámetros: `page`, `page_size`, `search` (≤ 100), `status` (`ACTIVE`, `INACTIVE`, `ALL`), `is_purchasable`, `is_sellable`, `inventory_control_enabled` (boolean), `global_product_id` (UUID).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-products?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[CompanyProductResponse]`. Ejemplo completo y campos en [company_product_id](../parametros/company-product-id.md).

Ejemplo de respuesta `200` (`PaginatedResponse_CompanyProductResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
      "internal_code": "PRD-0001",
      "reference_code": "REF-0001",
      "display_name": "Acetaminofén 500 mg tableta",
      "short_name": null,
      "currency_code": "COP",
      "inventory_control_enabled": true,
      "lot_tracking_enabled": false,
      "expiration_tracking_enabled": false,
      "is_purchasable": true,
      "is_sellable": true,
      "purchase_tax_percentage": "19"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

`CompanyProductResponse`: `id`, `company_id`, `status`, `version`, trazabilidad, `global_product_id`, `internal_code`, `reference_code`, `display_name`, `short_name`, `currency_code`, `inventory_control_enabled`, `lot_tracking_enabled`, `expiration_tracking_enabled`, `is_purchasable`, `is_sellable`, `purchase_tax_percentage` (string \| null; `null` = sin configurar).

### 4. `POST /companies/{company_id}/company-products`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-products`; permiso `company_products:create`. Cuerpo `CompanyProductCreate` y ejemplo en [company_product_id](../parametros/company-product-id.md) (`global_product_id`, `internal_code` 1–60 único por empresa, `display_name` 1–200, `currency_code` 1–10, banderas de inventario y comerciales). Reglas: el producto global debe existir, estar activo y ser elegible (`422 GLOBAL_PRODUCT_NOT_FOUND` / `_INACTIVE` / `_NOT_ELIGIBLE`); una adopción por producto global y empresa (`409 DUPLICATE_ADOPTION`); `409 DUPLICATE_INTERNAL_CODE`; moneda admitida (`422 CURRENCY_NOT_SUPPORTED`); banderas de inventario coherentes (`422 INVENTORY_FLAGS_INVALID`). Al adoptar, el servicio registra el «primer uso» del producto global en Product Catalog con su cuenta técnica.

**Todo o nada (D29).** La marca de primer uso es irreversible, así que se pone después de guardar la adopción. Si Product Catalog no responde, el servicio lo reintenta (tres intentos). Si la marca no se logra (`503` o un rechazo como `422 GLOBAL_PRODUCT_NOT_ELIGIBLE`), el servicio borra la adopción recién guardada. El error trae `rollback` (`complete`, `undone`, `kept`), y `detail` termina con «Se deshizo la adopción: no quedó ningún registro guardado.» Si no se pudo borrar, `rollback.kept` la nombra y `detail` lo dice.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-products' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
    "internal_code": "PRD-0001",
    "reference_code": "REF-0001",
    "display_name": "Acetaminofén 500 mg tableta",
    "currency_code": "COP",
    "inventory_control_enabled": true,
    "lot_tracking_enabled": false,
    "expiration_tracking_enabled": false,
    "is_purchasable": true,
    "is_sellable": true
  }'
```
Respuesta `201`.

Ejemplo de respuesta `201` (`CompanyProductResponse`; valores ilustrativos):

```json
{
  "id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
  "internal_code": "PRD-0001",
  "reference_code": "REF-0001",
  "display_name": "Acetaminofén 500 mg tableta",
  "short_name": null,
  "currency_code": "COP",
  "inventory_control_enabled": true,
  "lot_tracking_enabled": false,
  "expiration_tracking_enabled": false,
  "is_purchasable": true,
  "is_sellable": true,
  "purchase_tax_percentage": "19"
}
```

### 5. `POST /companies/{company_id}/company-products/search`

`READ` (consulta por `POST`, para paginar sin conteo; la usa Product Inventory Query). URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-products/search`; permiso `company_products:read`. Cuerpo (`CompanyProductSearchRequest`): `search` (≤ 200; también SKU de presentaciones), `internal_code` (exacto, ≤ 60), `sku` (exacto, ≤ 80), `status` (`ACTIVE` por defecto), `is_purchasable`, `is_sellable`, `inventory_control_enabled`, `company_product_ids` / `global_product_ids` (modo evaluador, hasta 100), `sort` (`{"key": "display_name"|"internal_code"|"created_at", "direction": "asc"|"desc"}`), `after` (posición `{"k": ["…"], "id": "…"}` devuelta en el elemento anterior), `limit` (1–100, obligatorio).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-products/search' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "search": "acetaminofén",
    "internal_code": "PRD-0001",
    "sku": "ACET-500-TAB",
    "status": "ACTIVE",
    "is_purchasable": true,
    "is_sellable": true,
    "inventory_control_enabled": true,
    "company_product_ids": [
      "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61"
    ],
    "sort": {
      "key": "display_name",
      "direction": "asc"
    },
    "after": {
      "k": [
        "display_name"
      ],
      "id": "30edd025-4af1-4849-8bce-cd240d55cdbb"
    },
    "limit": 20
  }'
```
Respuesta `200`: `items[]` (`CompanyProductSearchItem` = producto + `position`) y `has_more`.

Ejemplo de respuesta `200` (`CompanyProductSearchResponse`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
      "internal_code": "PRD-0001",
      "reference_code": "REF-0001",
      "display_name": "Acetaminofén 500 mg tableta",
      "short_name": null,
      "currency_code": "COP",
      "inventory_control_enabled": true,
      "lot_tracking_enabled": false,
      "expiration_tracking_enabled": false,
      "is_purchasable": true,
      "is_sellable": true,
      "purchase_tax_percentage": "19",
      "position": {
        "k": [
          "display_name"
        ],
        "id": "6bc29f47-1f6c-4e62-84b4-5f482cd9ba49"
      }
    }
  ],
  "has_more": false
}
```

### 6. `POST /company-products/batch-lookup`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/batch-lookup`; permiso `company_products:read`. Cuerpo `{"ids": [...]}` (≥ 1).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/batch-lookup' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "ids": [
      "ee206c92-4e16-41f4-8bc4-e37773a197f8"
    ]
  }'
```
Respuesta `200`: `items[]` con `id`, `found` y, si existe y está en el alcance, los datos principales del producto. Pensado para consumidores técnicos.

Ejemplo de respuesta `200` (`BatchLookupResponse`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "found": true,
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
      "internal_code": "PRD-0001",
      "display_name": "Acetaminofén 500 mg tableta",
      "currency_code": "COP",
      "inventory_control_enabled": true,
      "lot_tracking_enabled": false,
      "expiration_tracking_enabled": false,
      "is_purchasable": true,
      "is_sellable": true,
      "purchase_tax_percentage": "19",
      "status": "ACTIVE",
      "version": 1
    }
  ]
}
```

### 7. `GET /company-products/{company_product_id}`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/{company_product_id}`. `200`; `404` si no existe o no hay membresía en su empresa.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`CompanyProductResponse`; valores ilustrativos):

```json
{
  "id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
  "internal_code": "PRD-0001",
  "reference_code": "REF-0001",
  "display_name": "Acetaminofén 500 mg tableta",
  "short_name": null,
  "currency_code": "COP",
  "inventory_control_enabled": true,
  "lot_tracking_enabled": false,
  "expiration_tracking_enabled": false,
  "is_purchasable": true,
  "is_sellable": true,
  "purchase_tax_percentage": "19"
}
```

### 8. `PUT /company-products/{company_product_id}`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/{company_product_id}`; permiso `company_products:update`. Cuerpo (`CompanyProductUpdate`, parcial): `internal_code`, `display_name`, `currency_code` y las cinco banderas (todos opcionales; no admiten `null`); `reference_code`, `short_name` (`null` los borra); `version` opcional. `global_product_id` no se modifica. Cambiar la moneda afecta la resolución de precios (la lista predeterminada se busca por la moneda del producto).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "internal_code": "PRD-0001",
    "reference_code": "REF-0001",
    "display_name": "Acetaminofén 500 mg tableta",
    "currency_code": "COP",
    "inventory_control_enabled": true,
    "lot_tracking_enabled": false,
    "expiration_tracking_enabled": false,
    "is_purchasable": true,
    "is_sellable": true
  }'
```

Ejemplo de respuesta `200` (`CompanyProductResponse`; valores ilustrativos):

```json
{
  "id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
  "internal_code": "PRD-0001",
  "reference_code": "REF-0001",
  "display_name": "Acetaminofén 500 mg tableta",
  "short_name": null,
  "currency_code": "COP",
  "inventory_control_enabled": true,
  "lot_tracking_enabled": false,
  "expiration_tracking_enabled": false,
  "is_purchasable": true,
  "is_sellable": true,
  "purchase_tax_percentage": "19"
}
```

### 9. `POST /company-products/{company_product_id}/deactivate`

`HIGH_RISK`: el producto deja de ser elegible en ventas y compras (`409 REFERENCES_NOT_ELIGIBLE`) y desaparece de los listados `ACTIVE`; las existencias se conservan. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/{company_product_id}/deactivate`; permiso `company_products:delete`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanyProductResponse`; valores ilustrativos):

```json
{
  "id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
  "internal_code": "PRD-0001",
  "reference_code": "REF-0001",
  "display_name": "Acetaminofén 500 mg tableta",
  "short_name": null,
  "currency_code": "COP",
  "inventory_control_enabled": true,
  "lot_tracking_enabled": false,
  "expiration_tracking_enabled": false,
  "is_purchasable": true,
  "is_sellable": true,
  "purchase_tax_percentage": "19"
}
```

### 10. `POST /company-products/{company_product_id}/reactivate`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/{company_product_id}/reactivate`; permiso `company_products:update`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanyProductResponse`; valores ilustrativos):

```json
{
  "id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "global_product_id": "f4a5b6c7-d8e9-4f0a-9b1c-2d3e4f5a6b72",
  "internal_code": "PRD-0001",
  "reference_code": "REF-0001",
  "display_name": "Acetaminofén 500 mg tableta",
  "short_name": null,
  "currency_code": "COP",
  "inventory_control_enabled": true,
  "lot_tracking_enabled": false,
  "expiration_tracking_enabled": false,
  "is_purchasable": true,
  "is_sellable": true,
  "purchase_tax_percentage": "19"
}
```

### 11. `PUT /company-products/{company_product_id}/purchase-tax`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/{company_product_id}/purchase-tax`; permiso `company_product_purchase_taxes:update` (propio, distinto del `PUT` del producto). Cuerpo (`PurchaseTaxUpdate`): `version` (opcional) y `purchase_tax_percentage` (obligatorio; 0 a 100, hasta 4 decimales; `422 TAX_PERCENTAGE_OUT_OF_RANGE`; `null` no se admite una vez configurada: `422 PURCHASE_TAX_REQUIRED`). `0` es válido.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-products/e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61/purchase-tax' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "purchase_tax_percentage": "19"
  }'
```
Respuesta `200` con el producto. Efecto: la tasa queda como dato del producto; Purchase ya **no** la usa para calcular (cada línea de compra trae su propia `tax_percentage` obligatoria), pero puede servir al frontend para prellenar la tasa de la línea. Si la tasa de una línea difiere de esta, Purchase audita `OVERRIDE_PURCHASE_LINE_TAX`. Las compras ya confirmadas no cambian.

```json
{
  "version": 2,
  "purchase_tax_percentage": "19"
}
```

### 12. `POST /companies/{company_id}/company-products/purchase-taxes/batch`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-products/purchase-taxes/batch`; mismo permiso. Cuerpo (`PurchaseTaxBatch`): `items[]` (1 a 100) de `{"company_product_id", "version", "purchase_tax_percentage"}` (`version` opcional en cada elemento). **Todo o nada**: valida todo, bloquea en orden y confirma en una transacción.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-products/purchase-taxes/batch' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "items": [
      {
        "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
        "version": 1,
        "purchase_tax_percentage": "19"
      }
    ]
  }'
```
Respuesta `200`: `{"items": [CompanyProductResponse, …]}`.

### 13. `GET /companies/{company_id}/company-customers`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-customers`; permiso `company_customers:read`. Parámetros y ejemplo en [company_customer_id](../parametros/customer-id.md).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-customers?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PaginatedResponse_CompanyCustomerResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "customer_kind": "PERSON",
      "person_identity_id": "a0e1d2c3-b4a5-4968-8776-655443322110",
      "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
      "internal_code": "CLI-0001",
      "display_name": "Ana Pérez",
      "preferred_contact_person_id": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 14. `POST /companies/{company_id}/company-customers`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-customers`; permiso `company_customers:create`. Cuerpo `CompanyCustomerCreate` (ver [company_customer_id](../parametros/customer-id.md)). Reglas: `customer_kind` coherente con el identificador enviado (`422 CUSTOMER_IDENTITY_MISMATCH`); identidad existente y activa en Party Identity; `preferred_contact_person_id` solo para organizaciones y debe ser un contacto de esa organización (`422 CONTACT_PERSON_NOT_ALLOWED` / `CONTACT_PERSON_INVALID`); la empresa no puede ser cliente de sí misma (`422 SELF_RELATIONSHIP_NOT_ALLOWED`); `409 DUPLICATE_CUSTOMER` (misma identidad) y `409 DUPLICATE_INTERNAL_CODE`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-customers' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "customer_kind": "PERSON",
    "person_identity_id": "a0e1d2c3-b4a5-4968-8776-655443322110",
    "internal_code": "CLI-0001",
    "display_name": "Ana Pérez"
  }'
```
Respuesta `201`.

Ejemplo de respuesta `201` (`CompanyCustomerResponse`; valores ilustrativos):

```json
{
  "id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "customer_kind": "PERSON",
  "person_identity_id": "a0e1d2c3-b4a5-4968-8776-655443322110",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "CLI-0001",
  "display_name": "Ana Pérez",
  "preferred_contact_person_id": null
}
```

### 15. `GET /company-customers/{company_customer_id}`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/{company_customer_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`CompanyCustomerResponse`; valores ilustrativos):

```json
{
  "id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "customer_kind": "PERSON",
  "person_identity_id": "a0e1d2c3-b4a5-4968-8776-655443322110",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "CLI-0001",
  "display_name": "Ana Pérez",
  "preferred_contact_person_id": null
}
```

### 16. `PUT /company-customers/{company_customer_id}`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/{company_customer_id}`; permiso `company_customers:update`. Cuerpo (`CompanyCustomerUpdate`, parcial): `internal_code`, `display_name` (no admiten `null`), `preferred_contact_person_id` (`null` lo borra), todos opcionales; `version` opcional. La identidad y el tipo no cambian.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "internal_code": "CLI-0001",
    "display_name": "Ana Pérez"
  }'
```

Ejemplo de respuesta `200` (`CompanyCustomerResponse`; valores ilustrativos):

```json
{
  "id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "customer_kind": "PERSON",
  "person_identity_id": "a0e1d2c3-b4a5-4968-8776-655443322110",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "CLI-0001",
  "display_name": "Ana Pérez",
  "preferred_contact_person_id": null
}
```

### 17. `POST /company-customers/{company_customer_id}/deactivate`

`HIGH_RISK` (un borrador de venta con el cliente inactivo no se puede confirmar; una venta nueva o la edición del borrador lo reactiva por [80](#80-post-companiescompany_idcompany-customersensure)). URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/{company_customer_id}/deactivate`; permiso `company_customers:delete`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanyCustomerResponse`; valores ilustrativos):

```json
{
  "id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "customer_kind": "PERSON",
  "person_identity_id": "a0e1d2c3-b4a5-4968-8776-655443322110",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "CLI-0001",
  "display_name": "Ana Pérez",
  "preferred_contact_person_id": null
}
```

### 18. `POST /company-customers/{company_customer_id}/reactivate`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/{company_customer_id}/reactivate`; permiso `company_customers:update`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo). Revalida la identidad en Party Identity.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-customers/c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanyCustomerResponse`; valores ilustrativos):

```json
{
  "id": "c1d2e3f4-a5b6-4c7d-8e9f-0a1b2c3d4e5f",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "customer_kind": "PERSON",
  "person_identity_id": "a0e1d2c3-b4a5-4968-8776-655443322110",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "CLI-0001",
  "display_name": "Ana Pérez",
  "preferred_contact_person_id": null
}
```

### 19. `GET /companies/{company_id}/company-suppliers`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-suppliers`; permiso `company_suppliers:read`. Parámetros (`status` admite `BLOCKED`) y ejemplo en [company_supplier_id](../parametros/supplier-id.md).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-suppliers?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PaginatedResponse_CompanySupplierResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
      "internal_code": "PRV-0001",
      "display_name": "Distribuidora Farma S.A.S.",
      "preferred_contact_person_id": null,
      "block_reason": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 20. `POST /companies/{company_id}/company-suppliers`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-suppliers`; permiso `company_suppliers:create`. Cuerpo `CompanySupplierCreate` (ver [company_supplier_id](../parametros/supplier-id.md)). Reglas: organización activa en Party Identity; no la propia empresa (`422 SELF_RELATIONSHIP_NOT_ALLOWED`); `409 DUPLICATE_SUPPLIER`, `409 DUPLICATE_INTERNAL_CODE`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-suppliers' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
    "internal_code": "PRV-0001",
    "display_name": "Distribuidora Farma S.A.S."
  }'
```
Respuesta `201`.

Ejemplo de respuesta `201` (`CompanySupplierResponse`; valores ilustrativos):

```json
{
  "id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "PRV-0001",
  "display_name": "Distribuidora Farma S.A.S.",
  "preferred_contact_person_id": null,
  "block_reason": null
}
```

### 21. `GET /company-suppliers/{company_supplier_id}`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/{company_supplier_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`CompanySupplierResponse`; valores ilustrativos):

```json
{
  "id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "PRV-0001",
  "display_name": "Distribuidora Farma S.A.S.",
  "preferred_contact_person_id": null,
  "block_reason": null
}
```

### 22. `PUT /company-suppliers/{company_supplier_id}`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/{company_supplier_id}`; permiso `company_suppliers:update`. Cuerpo (`CompanySupplierUpdate`, parcial): `internal_code`, `display_name` (no admiten `null`), `preferred_contact_person_id` (`null` lo borra), todos opcionales; `version` opcional. Nunca cambia `status` ni `block_reason`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "internal_code": "PRV-0001",
    "display_name": "Distribuidora Farma S.A.S."
  }'
```

Ejemplo de respuesta `200` (`CompanySupplierResponse`; valores ilustrativos):

```json
{
  "id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "PRV-0001",
  "display_name": "Distribuidora Farma S.A.S.",
  "preferred_contact_person_id": null,
  "block_reason": null
}
```

### 23. `POST /company-suppliers/{company_supplier_id}/deactivate`

| | |
|---|---|
| Clasificación | `HIGH_RISK` · Inactivar proveedor |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/{company_supplier_id}/deactivate` |
| Permiso | `perm:commercial-relationship:company_suppliers:delete` |
| Alcance | Empresa (la del proveedor; membresía `ACTIVE` evaluada en Operational Context) |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_supplier_id` | ruta | UUID | Sí | [company_supplier_id](../parametros/supplier-id.md) |

Cuerpo (`VersionRequest`; rechaza campos adicionales): `version` (integer ≥ 1, opcional); se acepta `{}` o ningún cuerpo.

Efecto: `INACTIVE`: no elegible en compras nuevas. Transición no permitida desde el estado actual → `409 COMMERCIAL_RELATIONSHIP.INVALID_STATUS_TRANSITION`; `version` enviada y distinta → `409 COMMERCIAL_RELATIONSHIP.VERSION_CONFLICT`; proveedor inexistente o de una empresa sin membresía → `404`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanySupplierResponse`; valores ilustrativos):

```json
{
  "id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "PRV-0001",
  "display_name": "Distribuidora Farma S.A.S.",
  "preferred_contact_person_id": null,
  "block_reason": null
}
```

### 24. `POST /company-suppliers/{company_supplier_id}/reactivate`

| | |
|---|---|
| Clasificación | `WRITE` · Reactivar proveedor |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/{company_supplier_id}/reactivate` |
| Permiso | `perm:commercial-relationship:company_suppliers:update` |
| Alcance | Empresa (la del proveedor; membresía `ACTIVE` evaluada en Operational Context) |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_supplier_id` | ruta | UUID | Sí | [company_supplier_id](../parametros/supplier-id.md) |

Cuerpo (`VersionRequest`; rechaza campos adicionales): `version` (integer ≥ 1, opcional); se acepta `{}` o ningún cuerpo.

Efecto: Vuelve a `ACTIVE`; revalida la organización en Party Identity. Transición no permitida desde el estado actual → `409 COMMERCIAL_RELATIONSHIP.INVALID_STATUS_TRANSITION`; `version` enviada y distinta → `409 COMMERCIAL_RELATIONSHIP.VERSION_CONFLICT`; proveedor inexistente o de una empresa sin membresía → `404`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanySupplierResponse`; valores ilustrativos):

```json
{
  "id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "PRV-0001",
  "display_name": "Distribuidora Farma S.A.S.",
  "preferred_contact_person_id": null,
  "block_reason": null
}
```

Las operaciones de bloqueo y desbloqueo del proveedor son la [75](#75-post-company-supplierscompany_supplier_idblock) y la [76](#76-post-company-supplierscompany_supplier_idunblock).

### 25. `GET /company-summaries`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-summaries`; permiso `company_products:read`. Sin `company_id`: devuelve las **empresas con membresía del usuario**. Parámetros: `page`, `page_size` (1–100, por defecto **1**).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-summaries?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200` (`PaginatedResponse[CompanySummaryResponse]`; valores ilustrativos):

```json
{
  "items": [
    {
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "company_status": "ACTIVE",
      "legal_name": "Empresa Ejemplo S.A.S.",
      "company_products": {"total": 320, "ACTIVE": 300, "INACTIVE": 20},
      "company_customers": {"total": 1200, "ACTIVE": 1150, "INACTIVE": 50},
      "company_suppliers": {"total": 45, "ACTIVE": 40, "INACTIVE": 3, "BLOCKED": 2}
    }
  ],
  "page": 1,
  "page_size": 1,
  "total_records": 1,
  "total_pages": 1
}
```

`legal_name` proviene de Party Identity (puede ser `null` si no se resolvió); `company_customers` y `company_suppliers` son `null` si el usuario no tiene permiso de lectura sobre ellos. Útil para la pantalla de selección de empresa.

### 26. `GET /companies/{company_id}/company-product-presentations`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-product-presentations`; permiso `company_product_presentations:read`. Parámetros y ejemplo en [company_product_presentation_id](../parametros/company-product-presentation-id.md).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-product-presentations?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PaginatedResponse_CompanyProductPresentationResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
      "internal_code": "PRD-0001-CJ100",
      "sku": "ACET-500-CJ100",
      "reference_code": "REF-0001",
      "is_purchasable": true,
      "is_sellable": true,
      "is_default_purchase": true,
      "is_default_sale": true
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 27. `POST /companies/{company_id}/company-product-presentations`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-product-presentations`; permiso `company_product_presentations:create`. Cuerpo `CompanyProductPresentationCreate` (ver la guía del parámetro). **Basta la presentación global**: `company_product_id` es opcional; si no llega, el servicio consulta la presentación en Product Catalog y usa el producto con que la empresa adoptó su producto global. Si la empresa aún no lo ha adoptado responde `422 COMPANY_PRODUCT_NOT_FOUND` en el campo `global_product_presentation_id`, con el mensaje «adopte primero el producto» y la extensión `global_product_id` (el que hay que adoptar en la operación 4). Si llegan los dos, la presentación global debe ser del producto enviado (`422 GLOBAL_PRESENTATION_OF_OTHER_PRODUCT`). La respuesta siempre trae `company_product_id`. Reglas: producto empresarial de la empresa y activo (`422 COMPANY_PRODUCT_NOT_FOUND` / `_INACTIVE`); presentación global del mismo producto global, activa y elegible (`422 GLOBAL_PRESENTATION_NOT_FOUND` / `_INACTIVE` / `_NOT_ELIGIBLE` / `_OF_OTHER_PRODUCT`); una adopción por presentación global y empresa (`409 DUPLICATE_PRESENTATION_ADOPTION`); `sku` único por empresa (`409 DUPLICATE_SKU`); las banderas `is_default_purchase`/`is_default_sale` exigen que la presentación sea comprable/vendible y activa (`422 DEFAULT_FLAG_INVALID`, `DEFAULT_REQUIRES_ACTIVE`).

**Todo o nada (D29).** Funciona igual que en la operación 4: primero se guarda la presentación, después se marca su primer uso en Product Catalog (con reintentos) y, si la marca no se logra, se borra la presentación recién adoptada. Si la adopción le había quitado a otra presentación la marca de predeterminada de compra o de venta, esa marca vuelve a la presentación que la tenía, siempre que siga activa y ninguna otra la haya tomado entretanto. El error trae `rollback` con la pieza `company_product_presentation`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-product-presentations' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
    "internal_code": "PRD-0001-CJ100",
    "sku": "ACET-500-CJ100",
    "is_purchasable": true,
    "is_sellable": true,
    "is_default_purchase": true,
    "is_default_sale": true
  }'
```
Respuesta `201`.

Ejemplo de respuesta `201` (`CompanyProductPresentationResponse`; valores ilustrativos):

```json
{
  "id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
  "internal_code": "PRD-0001-CJ100",
  "sku": "ACET-500-CJ100",
  "reference_code": "REF-0001",
  "is_purchasable": true,
  "is_sellable": true,
  "is_default_purchase": true,
  "is_default_sale": true
}
```

### 28. `POST /companies/{company_id}/company-product-presentations/by-products`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-product-presentations/by-products`; permiso `company_product_presentations:read`. Cuerpo: `company_product_ids` (1–100) y `status` (`ALL` por defecto).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-product-presentations/by-products' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_ids": [
      "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61"
    ],
    "status": "ACTIVE"
  }'
```
Respuesta `200`: `items[]` (`PresentationByProductItem`) en orden `company_product_id, id`; los productos de otra empresa no aparecen. Útil para cargar de una vez las presentaciones de los productos de una venta.

Ejemplo de respuesta `200` (`PresentationsByProductsResponse`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
      "internal_code": "PRD-0001-CJ100",
      "sku": "ACET-500-TAB",
      "reference_code": "REF-0001",
      "is_purchasable": true,
      "is_sellable": true,
      "is_default_purchase": true,
      "is_default_sale": true,
      "status": "ACTIVE",
      "version": 1
    }
  ]
}
```

### 29. `POST /company-product-presentations/batch-lookup`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/batch-lookup`; cuerpo `{"ids": [...]}`; respuesta `items[]` con `found` y datos principales.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/batch-lookup' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "ids": [
      "ee206c92-4e16-41f4-8bc4-e37773a197f8"
    ]
  }'
```

Ejemplo de respuesta `200` (`PresentationBatchLookupResponse`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "found": true,
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
      "is_purchasable": true,
      "is_sellable": true,
      "is_default_purchase": true,
      "is_default_sale": true,
      "status": "ACTIVE",
      "version": 1,
      "internal_code": "PRD-0001-CJ100",
      "sku": "ACET-500-TAB",
      "reference_code": "REF-0001"
    }
  ]
}
```

### 30. `GET /company-product-presentations/{presentation_id}`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/{presentation_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/1b62e4f0-de38-42da-8531-ee9fe6cf0d07' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`CompanyProductPresentationResponse`; valores ilustrativos):

```json
{
  "id": "1b62e4f0-de38-42da-8531-ee9fe6cf0d07",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
  "internal_code": "PRD-0001-CJ100",
  "sku": "ACET-500-CJ100",
  "reference_code": "REF-0001",
  "is_purchasable": true,
  "is_sellable": true,
  "is_default_purchase": true,
  "is_default_sale": true
}
```

### 31. `PUT /company-product-presentations/{presentation_id}`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/{presentation_id}`; permiso `company_product_presentations:update`. Cuerpo (`CompanyProductPresentationUpdate`, parcial): `internal_code`, `sku`, `reference_code` (`null` los borra) y las cuatro banderas (no admiten `null`), todos opcionales; `version` opcional. Producto y presentación global no cambian.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/1b62e4f0-de38-42da-8531-ee9fe6cf0d07' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "internal_code": "PRD-0001-CJ100",
    "sku": "ACET-500-CJ100",
    "is_purchasable": true,
    "is_sellable": true,
    "is_default_purchase": true,
    "is_default_sale": true
  }'
```

Ejemplo de respuesta `200` (`CompanyProductPresentationResponse`; valores ilustrativos):

```json
{
  "id": "1b62e4f0-de38-42da-8531-ee9fe6cf0d07",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
  "internal_code": "PRD-0001-CJ100",
  "sku": "ACET-500-CJ100",
  "reference_code": "REF-0001",
  "is_purchasable": true,
  "is_sellable": true,
  "is_default_purchase": true,
  "is_default_sale": true
}
```

### 32. `POST /company-product-presentations/{presentation_id}/deactivate`

`HIGH_RISK` (las líneas nuevas de venta y compra con esa presentación fallan con `409 REFERENCES_NOT_ELIGIBLE`; las aplicaciones automáticas de precio la omiten). URL `…/company-product-presentations/{presentation_id}/deactivate`; permiso `company_product_presentations:delete`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/1b62e4f0-de38-42da-8531-ee9fe6cf0d07/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanyProductPresentationResponse`; valores ilustrativos):

```json
{
  "id": "1b62e4f0-de38-42da-8531-ee9fe6cf0d07",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
  "internal_code": "PRD-0001-CJ100",
  "sku": "ACET-500-CJ100",
  "reference_code": "REF-0001",
  "is_purchasable": true,
  "is_sellable": true,
  "is_default_purchase": true,
  "is_default_sale": true
}
```

### 33. `POST /company-product-presentations/{presentation_id}/reactivate`

`WRITE`. URL `…/company-product-presentations/{presentation_id}/reactivate`; permiso `company_product_presentations:update`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-product-presentations/1b62e4f0-de38-42da-8531-ee9fe6cf0d07/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanyProductPresentationResponse`; valores ilustrativos):

```json
{
  "id": "1b62e4f0-de38-42da-8531-ee9fe6cf0d07",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "global_product_presentation_id": "8a9b0c1d-2e3f-4a4b-9c5d-6e7f8a9b0c1d",
  "internal_code": "PRD-0001-CJ100",
  "sku": "ACET-500-CJ100",
  "reference_code": "REF-0001",
  "is_purchasable": true,
  "is_sellable": true,
  "is_default_purchase": true,
  "is_default_sale": true
}
```

### 34. `GET /companies/{company_id}/supplier-products`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/supplier-products`; permiso `supplier_products:read`. Parámetros: `page`, `page_size`, `search` (≤ 100), `status`, `company_supplier_id`, `company_product_id`, `company_product_presentation_id` (UUID), `is_preferred` (boolean).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/supplier-products?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[SupplierProductResponse]`.

Ejemplo de respuesta `200` (`PaginatedResponse_SupplierProductResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "supplier_product_code": "DF-ACET-500",
      "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
      "minimum_order_quantity": "1",
      "pack_quantity": "1",
      "negotiated_unit_cost": null,
      "currency_code": "COP",
      "expected_supplier_lead_time_hours": null,
      "priority": 1,
      "is_preferred": true
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

`SupplierProductResponse`: `id` (`supplier_product_id`, el que acepta `lines[].supplier_product_id` en Purchase), `company_id`, `status`, `version`, trazabilidad, `company_supplier_id`, `company_product_id`, `company_product_presentation_id`, `supplier_product_code`, `purchase_unit_id` (unidad de compra de Product Catalog), `minimum_order_quantity`, `pack_quantity`, `negotiated_unit_cost`, `currency_code`, `expected_supplier_lead_time_hours`, `priority`, `is_preferred`.

### 35. `POST /companies/{company_id}/supplier-products`

`WRITE`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/supplier-products`; permiso `supplier_products:create`. Cuerpo (`SupplierProductCreate`):

| Campo | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|
| `company_supplier_id` | UUID | Sí | Proveedor `ACTIVE` (no bloqueado) | [company_supplier_id](../parametros/supplier-id.md) |
| `company_product_presentation_id` | UUID \| null | Uno de los dos | Presentación comprable de la empresa (`422 PRESENTATION_NOT_FOUND` / `_INACTIVE` / `_NOT_PURCHASABLE`); de ella se deriva el producto | [company_product_presentation_id](../parametros/company-product-presentation-id.md) |
| `company_product_id` | UUID \| null | Uno de los dos | Producto activo; opcional si llega la presentación. Si llegan los dos, la presentación debe ser de este producto (`422 PRESENTATION_OF_OTHER_PRODUCT`) | [company_product_id](../parametros/company-product-id.md) |
| `supplier_product_code` | string \| null | No | ≤ 100 | — |
| `purchase_unit_id` | UUID | Sí | Unidad de medida de Product Catalog; debe ser la unidad base del producto (`422 PURCHASE_UNIT_NOT_BASE_UNIT`) | [Product Catalog](product-catalog.md), unidades de medida |
| `minimum_order_quantity` | number \| string | No (`0`) | ≥ 0 | — |
| `pack_quantity` | number \| string | No (`1`) | > 0 | — |
| `negotiated_unit_cost` | number \| string \| null | No | ≥ 0 | — |
| `currency_code` | string | Sí | 1–10 | — |
| `expected_supplier_lead_time_hours` | number \| string \| null | No | — | — |
| `priority` | integer \| null | No | 0–32767 | — |
| `is_preferred` | boolean | No (`false`) | — | — |

Reglas: basta la presentación (el producto se deriva de ella y la respuesta lo trae); sin presentación ni producto responde `422 VALIDATION_ERROR`; con solo el producto la relación queda sin presentación, como antes. Una relación por proveedor, producto y presentación (`409 DUPLICATE_SUPPLIER_PRODUCT`).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/supplier-products' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "supplier_product_code": "DF-ACET-500",
    "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
    "minimum_order_quantity": "1",
    "pack_quantity": "1",
    "currency_code": "COP",
    "priority": 1,
    "is_preferred": true,
    "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60"
  }'
```
Respuesta `201`.

Ejemplo de respuesta `201` (`SupplierProductResponse`; valores ilustrativos):

```json
{
  "id": "1d51dc80-b75a-4a4a-8a2d-a2dce0fe061e",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "supplier_product_code": "DF-ACET-500",
  "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
  "minimum_order_quantity": "1",
  "pack_quantity": "1",
  "negotiated_unit_cost": null,
  "currency_code": "COP",
  "expected_supplier_lead_time_hours": null,
  "priority": 1,
  "is_preferred": true
}
```

### 36. `GET /supplier-products/{supplier_product_id}`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-products/{supplier_product_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-products/c4a2e71f-eb2e-4fd8-84fc-8226032f8738' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`SupplierProductResponse`; valores ilustrativos):

```json
{
  "id": "c4a2e71f-eb2e-4fd8-84fc-8226032f8738",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "supplier_product_code": "DF-ACET-500",
  "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
  "minimum_order_quantity": "1",
  "pack_quantity": "1",
  "negotiated_unit_cost": null,
  "currency_code": "COP",
  "expected_supplier_lead_time_hours": null,
  "priority": 1,
  "is_preferred": true
}
```

### 37. `PUT /supplier-products/{supplier_product_id}`

`WRITE`. URL `…/supplier-products/{supplier_product_id}`; permiso `supplier_products:update`. Cuerpo (`SupplierProductUpdate`, parcial; todos opcionales): `purchase_unit_id`, `minimum_order_quantity`, `pack_quantity`, `currency_code`, `is_preferred` (no admiten `null`); `company_product_presentation_id`, `supplier_product_code`, `negotiated_unit_cost`, `expected_supplier_lead_time_hours`, `priority` (`null` los borra); `version` opcional. Proveedor y producto no cambian.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-products/c4a2e71f-eb2e-4fd8-84fc-8226032f8738' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "supplier_product_code": "DF-ACET-500",
    "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
    "minimum_order_quantity": "1",
    "pack_quantity": "1",
    "currency_code": "COP",
    "priority": 1,
    "is_preferred": true
  }'
```

Ejemplo de respuesta `200` (`SupplierProductResponse`; valores ilustrativos):

```json
{
  "id": "c4a2e71f-eb2e-4fd8-84fc-8226032f8738",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "supplier_product_code": "DF-ACET-500",
  "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
  "minimum_order_quantity": "1",
  "pack_quantity": "1",
  "negotiated_unit_cost": null,
  "currency_code": "COP",
  "expected_supplier_lead_time_hours": null,
  "priority": 1,
  "is_preferred": true
}
```

### 38. `POST /supplier-products/{supplier_product_id}/deactivate`

`WRITE`. URL `…/supplier-products/{supplier_product_id}/deactivate`; permiso `supplier_products:delete`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-products/c4a2e71f-eb2e-4fd8-84fc-8226032f8738/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`SupplierProductResponse`; valores ilustrativos):

```json
{
  "id": "c4a2e71f-eb2e-4fd8-84fc-8226032f8738",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "supplier_product_code": "DF-ACET-500",
  "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
  "minimum_order_quantity": "1",
  "pack_quantity": "1",
  "negotiated_unit_cost": null,
  "currency_code": "COP",
  "expected_supplier_lead_time_hours": null,
  "priority": 1,
  "is_preferred": true
}
```

### 39. `POST /supplier-products/{supplier_product_id}/reactivate`

`WRITE`. URL `…/supplier-products/{supplier_product_id}/reactivate`; permiso `supplier_products:update`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-products/c4a2e71f-eb2e-4fd8-84fc-8226032f8738/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`SupplierProductResponse`; valores ilustrativos):

```json
{
  "id": "c4a2e71f-eb2e-4fd8-84fc-8226032f8738",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "supplier_product_code": "DF-ACET-500",
  "purchase_unit_id": "0e747814-44f0-4d53-86bd-831b90fb587e",
  "minimum_order_quantity": "1",
  "pack_quantity": "1",
  "negotiated_unit_cost": null,
  "currency_code": "COP",
  "expected_supplier_lead_time_hours": null,
  "priority": 1,
  "is_preferred": true
}
```

### 40. `GET /companies/{company_id}/supplier-payment-conditions`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/supplier-payment-conditions`; permiso `supplier_payment_conditions:read`. Parámetros: `page`, `page_size`, `status`, `company_supplier_id`, `payment_condition_type_id` (UUID de Payment Reference), `currency_code` (3 letras), `is_default`, `applicable_at` (date-time; vigentes en ese instante).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/supplier-payment-conditions?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[SupplierPaymentConditionResponse]` (`id` = `supplier_payment_condition_id` que acepta Purchase; `company_supplier_id`, `payment_condition_type_id`, `currency_code`, `payment_terms_days`, `credit_limit`, `interest_rate_percentage`, `cash_discount_percentage`, `is_default`, `valid_from`, `valid_to`, `status`, `version`, trazabilidad). Ejemplo parcial en [company_supplier_id](../parametros/supplier-id.md).

Ejemplo de respuesta `200` (`PaginatedResponse_SupplierPaymentConditionResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
      "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
      "currency_code": "COP",
      "payment_terms_days": 30,
      "credit_limit": null,
      "interest_rate_percentage": null,
      "cash_discount_percentage": null,
      "is_default": true,
      "valid_from": "2026-10-01T00:00:00Z",
      "valid_to": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 41. `POST /companies/{company_id}/supplier-payment-conditions`

`WRITE`. URL `…/companies/{company_id}/supplier-payment-conditions`; permiso `supplier_payment_conditions:create`. Cuerpo (`SupplierPaymentConditionCreate`): `company_supplier_id` (proveedor `ACTIVE`), `payment_condition_type_id` (tipo activo en [Payment Reference](payment-reference.md); `422 PAYMENT_CONDITION_TYPE_NOT_FOUND` / `_INACTIVE`), `currency_code` (1–10), `payment_terms_days` (0–3650; coherente con el tipo: `422 PAYMENT_TERMS_INCONSISTENT`), `credit_limit`, `interest_rate_percentage`, `cash_discount_percentage` (opcionales), `is_default` (`false`), `valid_from`, `valid_to` (`422 VALIDITY_INVALID`). El `code` del tipo se lee de Payment Reference en cada validación.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/supplier-payment-conditions' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
    "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
    "currency_code": "COP",
    "payment_terms_days": 30,
    "is_default": true,
    "valid_from": "2026-10-01T00:00:00Z"
  }'
```
Respuesta `201`. Purchase solo acepta en el MVP condiciones cuyo tipo sea de contado.

Ejemplo de respuesta `201` (`SupplierPaymentConditionResponse`; valores ilustrativos):

```json
{
  "id": "6c87690b-4ca7-4c9d-8752-ca37a23afd94",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
  "currency_code": "COP",
  "payment_terms_days": 30,
  "credit_limit": null,
  "interest_rate_percentage": null,
  "cash_discount_percentage": null,
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 42. `GET /supplier-payment-conditions/{condition_id}`

`READ`. URL `…/supplier-payment-conditions/{condition_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-payment-conditions/bb531585-1d44-4e53-8a15-cec37597d4fb' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`SupplierPaymentConditionResponse`; valores ilustrativos):

```json
{
  "id": "bb531585-1d44-4e53-8a15-cec37597d4fb",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
  "currency_code": "COP",
  "payment_terms_days": 30,
  "credit_limit": null,
  "interest_rate_percentage": null,
  "cash_discount_percentage": null,
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 43. `PUT /supplier-payment-conditions/{condition_id}`

`WRITE`. URL `…/supplier-payment-conditions/{condition_id}`; permiso `supplier_payment_conditions:update`. Cuerpo (`SupplierPaymentConditionUpdate`, parcial; todos opcionales): `payment_condition_type_id`, `currency_code`, `payment_terms_days`, `is_default`, `valid_from` (no admiten `null`); `credit_limit`, `interest_rate_percentage`, `cash_discount_percentage`, `valid_to` (`null` los borra); `version` opcional. El proveedor no cambia.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-payment-conditions/bb531585-1d44-4e53-8a15-cec37597d4fb' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
    "currency_code": "COP",
    "payment_terms_days": 30,
    "is_default": true,
    "valid_from": "2026-10-01T00:00:00Z"
  }'
```

Ejemplo de respuesta `200` (`SupplierPaymentConditionResponse`; valores ilustrativos):

```json
{
  "id": "bb531585-1d44-4e53-8a15-cec37597d4fb",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
  "currency_code": "COP",
  "payment_terms_days": 30,
  "credit_limit": null,
  "interest_rate_percentage": null,
  "cash_discount_percentage": null,
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 44. `POST /supplier-payment-conditions/{condition_id}/deactivate`

`WRITE`. URL `…/supplier-payment-conditions/{condition_id}/deactivate`; permiso `supplier_payment_conditions:delete`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-payment-conditions/bb531585-1d44-4e53-8a15-cec37597d4fb/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`SupplierPaymentConditionResponse`; valores ilustrativos):

```json
{
  "id": "bb531585-1d44-4e53-8a15-cec37597d4fb",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
  "currency_code": "COP",
  "payment_terms_days": 30,
  "credit_limit": null,
  "interest_rate_percentage": null,
  "cash_discount_percentage": null,
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 45. `POST /supplier-payment-conditions/{condition_id}/reactivate`

`WRITE`. URL `…/supplier-payment-conditions/{condition_id}/reactivate`; permiso `supplier_payment_conditions:update`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo); exige proveedor `ACTIVE`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/supplier-payment-conditions/bb531585-1d44-4e53-8a15-cec37597d4fb/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`SupplierPaymentConditionResponse`; valores ilustrativos):

```json
{
  "id": "bb531585-1d44-4e53-8a15-cec37597d4fb",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "payment_condition_type_id": "83fa1b9b-46a4-4c7b-8ed0-5eebeb926cfd",
  "currency_code": "COP",
  "payment_terms_days": 30,
  "credit_limit": null,
  "interest_rate_percentage": null,
  "cash_discount_percentage": null,
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 46. `GET /companies/{company_id}/price-lists`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/price-lists`; permiso `price_lists:read`. Parámetros: `page`, `page_size`, `search` (≤ 100), `status`, `currency_code` (3 letras), `is_default` (boolean).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/price-lists?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[PriceListResponse]`.

`PriceListResponse`: `id` (`price_list_id`), `company_id`, `status`, `version`, trazabilidad, `code`, `name`, `description`, `currency_code`, `is_default`, `valid_from`, `valid_to`.

```json
{
  "items": [
    {
      "id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-02-10T10:00:00Z",
      "updated_at": "2026-02-10T10:00:00Z",
      "code": "GENERAL",
      "name": "Lista general",
      "description": null,
      "currency_code": "COP",
      "is_default": true,
      "valid_from": "2026-02-10T10:00:00Z",
      "valid_to": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 47. `POST /companies/{company_id}/price-lists`

`WRITE`. URL `…/companies/{company_id}/price-lists`; permiso `price_lists:create`. Cuerpo (`PriceListCreate`): `code` (1–50; único por empresa: `409 DUPLICATE_PRICE_LIST_CODE`), `name` (1–120), `currency_code` (1–10; **inmutable** después), `description`, `valid_from`, `valid_to`, `is_default` (`false`). Regla: la lista predeterminada es **única por empresa y moneda** entre las `ACTIVE`; crear otra predeterminada en la misma moneda **reemplaza** a la anterior (le retira `is_default`; verificado en el código), y desactivar la predeterminada le retira también esa marca.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/price-lists' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "code": "MOSTRADOR",
    "name": "Precio de mostrador",
    "currency_code": "COP",
    "description": "Descripción ilustrativa",
    "valid_from": "2026-10-01T00:00:00Z",
    "is_default": true
  }'
```
Respuesta `201`. Sin una lista predeterminada activa y vigente en la moneda del producto, las ventas sin `price_list_id` fallan (`NO_APPLICABLE_PRICE_LIST`).

Ejemplo de respuesta `201` (`PriceListResponse`; valores ilustrativos):

```json
{
  "id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "code": "MOSTRADOR",
  "name": "Precio de mostrador",
  "description": "Descripción ilustrativa",
  "currency_code": "COP",
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 48. `GET /price-lists/{price_list_id}`

`READ`. URL `…/price-lists/{price_list_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-lists/5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PriceListResponse`; valores ilustrativos):

```json
{
  "id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "code": "MOSTRADOR",
  "name": "Precio de mostrador",
  "description": "Descripción ilustrativa",
  "currency_code": "COP",
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 49. `PUT /price-lists/{price_list_id}`

`WRITE`. URL `…/price-lists/{price_list_id}`; permiso `price_lists:update`. Cuerpo (`PriceListUpdate`, parcial; todos opcionales): `code`, `name`, `is_default` (no admiten `null`); `description`, `valid_from`, `valid_to` (`null` los borra); `version` opcional. La moneda no se envía (inmutable).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-lists/5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "code": "MOSTRADOR",
    "name": "Precio de mostrador",
    "description": "Descripción ilustrativa",
    "valid_from": "2026-10-01T00:00:00Z",
    "is_default": true
  }'
```

Ejemplo de respuesta `200` (`PriceListResponse`; valores ilustrativos):

```json
{
  "id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "code": "MOSTRADOR",
  "name": "Precio de mostrador",
  "description": "Descripción ilustrativa",
  "currency_code": "COP",
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 50. `POST /price-lists/{price_list_id}/deactivate`

`HIGH_RISK`: una lista inactiva deja de resolver precios (las ventas que la pidan fallan con `PRICE_LIST_NOT_APPLICABLE`; si era la predeterminada, con `NO_APPLICABLE_PRICE_LIST`). URL `…/price-lists/{price_list_id}/deactivate`; permiso `price_lists:delete`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-lists/5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`PriceListResponse`; valores ilustrativos):

```json
{
  "id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "code": "MOSTRADOR",
  "name": "Precio de mostrador",
  "description": "Descripción ilustrativa",
  "currency_code": "COP",
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 51. `POST /price-lists/{price_list_id}/reactivate`

`WRITE`. URL `…/price-lists/{price_list_id}/reactivate`; permiso `price_lists:update`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-lists/5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`PriceListResponse`; valores ilustrativos):

```json
{
  "id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "code": "MOSTRADOR",
  "name": "Precio de mostrador",
  "description": "Descripción ilustrativa",
  "currency_code": "COP",
  "is_default": true,
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null
}
```

### 52. `GET /companies/{company_id}/price-list-items`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/price-list-items`; permiso `price_list_items:read`. Parámetros: `page`, `page_size`, `status`, `price_list_id`, `company_product_id`, `company_product_presentation_id` (UUID), `applicable_at` (date-time; vigentes en ese instante).

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/price-list-items?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[PriceListItemResponse]`.

Ejemplo de respuesta `200` (`PaginatedResponse_PriceListItemResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "unit_price": "800.00",
      "currency_code": "COP",
      "valid_from": "2026-10-01T00:00:00Z",
      "valid_to": null,
      "origin": "MANUAL",
      "closure_reason": null,
      "automatic_application_id": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

`PriceListItemResponse`: `id` (`price_list_item_id`), `company_id`, `status`, `version`, trazabilidad, `price_list_id`, `company_product_id`, `company_product_presentation_id`, `unit_price` (precio **por presentación**), `currency_code` (de la lista), `valid_from`, `valid_to`, `origin` (`MANUAL` para los creados por esta operación, `AUTOMATIC` cuando lo creó una aplicación automática; verificado en el código), `closure_reason` (p. ej. `AUTOMATIC_SUPERSEDED`), `automatic_application_id`.

### 53. `POST /companies/{company_id}/price-list-items`

`WRITE`. URL `…/companies/{company_id}/price-list-items`; permiso `price_list_items:create`. Cuerpo (`PriceListItemCreate`):

| Campo | Tipo | Obligatorio | Validación | Cómo obtenerlo |
|---|---|---|---|---|
| `price_list_id` | UUID | Sí | Lista de la empresa, activa (`422 PRICE_LIST_NOT_FOUND` / `_INACTIVE`) | Operación 46 |
| `company_product_presentation_id` | UUID | Sí | Presentación vendible y activa de la empresa (`422 PRESENTATION_NOT_FOUND` / `_INACTIVE` / `_NOT_SELLABLE`); de ella se deriva el producto | [company_product_presentation_id](../parametros/company-product-presentation-id.md) |
| `company_product_id` | UUID \| null | No | Se deriva de la presentación. Si se envía, la presentación debe ser de este producto (`422 PRESENTATION_OF_OTHER_PRODUCT`) | [company_product_id](../parametros/company-product-id.md) |
| `unit_price` | number \| string | Sí | ≥ 0; escala admitida (`422 PRICE_SCALE_NOT_ALLOWED`) | — |
| `valid_from`, `valid_to` | date-time \| null | No | Sin solapar otro precio de la misma lista y presentación (`409 PRICE_PERIOD_OVERLAP`) | — |

```json
{
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "unit_price": "800.00",
  "valid_from": "2026-10-20T00:00:00Z"
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/price-list-items' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "unit_price": "800.00",
    "valid_from": "2026-10-20T00:00:00Z"
  }'
```

Respuesta `201`. La moneda del precio es la de la lista y `company_product_id` es el de la presentación.

Ejemplo de respuesta `201` (`PriceListItemResponse`; valores ilustrativos):

```json
{
  "id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "unit_price": "800.00",
  "currency_code": "COP",
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null,
  "origin": "MANUAL",
  "closure_reason": null,
  "automatic_application_id": null
}
```

### 54. `GET /price-list-items/{price_list_item_id}`

`READ`. URL `…/price-list-items/{price_list_item_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-list-items/6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PriceListItemResponse`; valores ilustrativos):

```json
{
  "id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "unit_price": "800.00",
  "currency_code": "COP",
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null,
  "origin": "MANUAL",
  "closure_reason": null,
  "automatic_application_id": null
}
```

### 55. `PUT /price-list-items/{price_list_item_id}`

`WRITE`. URL `…/price-list-items/{price_list_item_id}`; permiso `price_list_items:update`. Cuerpo (`PriceListItemUpdate`, parcial; todos opcionales): `unit_price`, `valid_from` (no admiten `null`); `valid_to` (`null` lo borra); `version` opcional. Regla: un precio **futuro** se puede cambiar en valor y vigencia; un precio **en vigencia** solo admite posponer o fijar su fin (`422 PRICE_IN_EFFECT_NOT_MODIFIABLE`, `422 PRICE_CHANGE_OUT_OF_PERIOD`). Para cambiar el valor vigente use la operación 56.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-list-items/6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "unit_price": "800.00",
    "valid_from": "2026-10-01T00:00:00Z"
  }'
```

Ejemplo de respuesta `200` (`PriceListItemResponse`; valores ilustrativos):

```json
{
  "id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "unit_price": "800.00",
  "currency_code": "COP",
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null,
  "origin": "MANUAL",
  "closure_reason": null,
  "automatic_application_id": null
}
```

### 56. `POST /price-list-items/{price_list_item_id}/change-price`

`HIGH_RISK` (cambia el precio de venta vigente). URL `…/price-list-items/{price_list_item_id}/change-price`; permiso `price_list_items:update`. Cuerpo (`PriceChangeRequest`): `unit_price` (obligatorio), `effective_from` (date-time; por defecto ahora), `version` (opcional). Cierra el precio vigente en `effective_from` y crea el nuevo en una sola transacción.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-list-items/6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c/change-price' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "unit_price": "800.00",
    "version": 1
  }'
```
Respuesta `201` (`PriceChangeResponse`): `{"item": <nuevo PriceListItemResponse>, "previous": <anterior cerrado>}`. `409 PRICE_CLOSED_BY_AUTOMATIC_UPDATE` si una aplicación automática lo cerró entre tanto.

### 57. `POST /price-list-items/{price_list_item_id}/deactivate`

`HIGH_RISK` (la presentación queda sin precio en esa lista: `NO_PRICE_IN_LIST`). URL `…/price-list-items/{price_list_item_id}/deactivate`; permiso `price_list_items:delete`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-list-items/6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`PriceListItemResponse`; valores ilustrativos):

```json
{
  "id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "unit_price": "800.00",
  "currency_code": "COP",
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null,
  "origin": "MANUAL",
  "closure_reason": null,
  "automatic_application_id": null
}
```

### 58. `POST /price-list-items/{price_list_item_id}/reactivate`

`WRITE`. URL `…/price-list-items/{price_list_item_id}/reactivate`; permiso `price_list_items:update`; cuerpo `{"version": n}` (`version` opcional; se acepta `{}` o ningún cuerpo); `409 PRICE_PERIOD_OVERLAP` si otro precio ocupa la vigencia.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/price-list-items/6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c/reactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`PriceListItemResponse`; valores ilustrativos):

```json
{
  "id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "unit_price": "800.00",
  "currency_code": "COP",
  "valid_from": "2026-10-01T00:00:00Z",
  "valid_to": null,
  "origin": "MANUAL",
  "closure_reason": null,
  "automatic_application_id": null
}
```

### 59. `POST /companies/{company_id}/applicable-prices/resolve`

| | |
|---|---|
| Clasificación | `READ` (consulta por `POST`; la usa Sales al crear y confirmar ventas) |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/applicable-prices/resolve` |
| Permiso | `price_list_items:read` |

Cuerpo (`ApplicablePriceRequest`): `at` (date-time; por defecto ahora) y `lines[]` (1–100) con `line_id` (≤ 64, eco opcional), `company_product_id`, `company_product_presentation_id` (obligatorios) y `price_list_id` (opcional). Dos opciones que usa Product Inventory Query (Sales no las envía): `fallback_to_highest_price` (boolean, `false` por defecto) y `include_all_prices` (boolean, `false` por defecto; enmienda 2026-12-05).

```json
{
  "lines": [
    {
      "line_id": "1",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83"
    }
  ]
}
```

Ejemplo de solicitud con el cuerpo anterior:

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/applicable-prices/resolve' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "lines": [
      {
        "line_id": "1",
        "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
        "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83"
      }
    ]
  }'
```

Respuesta `200` (`ApplicablePriceResponse`):

```json
{
  "at": "2026-10-19T18:00:00Z",
  "items": [
    {
      "line_id": "1",
      "found": true,
      "resolution": "PRICE_LIST_ITEM",
      "basis": "PRESENTATION",
      "unit_price": "800.00",
      "currency_code": "COP",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "company_product_status": "ACTIVE",
      "presentation_status": "ACTIVE"
    }
  ]
}
```

Orden de resolución (verificado): (1) lista: la indicada si es de la empresa, `ACTIVE` y vigente en `at` (si no, `resolution: PRICE_LIST_NOT_APPLICABLE`), o la **predeterminada** activa y vigente en la moneda del producto (si no la hay, `NO_APPLICABLE_PRICE_LIST`); (2) en la lista, **solo** el precio explícito de la presentación (`basis: PRESENTATION`); sin él, `NO_PRICE_IN_LIST`. No hay precios por producto ni conversiones. No juzga la aptitud: informa `company_product_status` y `presentation_status` para que el consumidor decida.

Con `fallback_to_highest_price` y sin lista indicada: si la predeterminada no tiene precio para la presentación, o la empresa **no tiene lista predeterminada** (desde el 2026-12-05), se usa el precio más alto de las demás listas activas y vigentes en la moneda del producto (empate: código de la lista y luego su UUID). Con `include_all_prices`, cada línea encontrada trae además `prices`: el precio de la presentación en **todas** las listas activas y vigentes de la moneda del producto, **de mayor a menor** (mismo desempate), cada uno con `price_list_id`, `price_list_code`, `price_list_name`, `is_default`, `price_list_item_id`, `unit_price` y `currency_code`; `[]` si ninguna tiene precio y `null` si no se pidió.

```json
"prices": [
  {
    "price_list_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
    "price_list_code": "MAYORISTA",
    "price_list_name": "Precios mayoristas",
    "is_default": false,
    "price_list_item_id": "8b9c0d1e-2f3a-4b4c-9d5e-6f7a8b9c0d1e",
    "unit_price": "950.00",
    "currency_code": "COP"
  },
  {
    "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
    "price_list_code": "PUBLICO",
    "price_list_name": "Precios al público",
    "is_default": true,
    "price_list_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
    "unit_price": "800.00",
    "currency_code": "COP"
  }
]
```

### 60. `POST /companies/{company_id}/pricing-policies/coverage`

`READ`. URL `…/companies/{company_id}/pricing-policies/coverage`; permiso `pricing_policy_coverage:read`. Cuerpo (`CoverageRequest`): `currency_code` (1–10) y `company_product_presentation_ids` (≥ 1).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/pricing-policies/coverage' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "currency_code": "COP",
    "company_product_presentation_ids": [
      "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83"
    ]
  }'
```
Respuesta `200`: `items[]` con `company_product_presentation_id`, `found`, `covered` (tiene política de ganancia aplicable en alguna lista activa y vigente de esa moneda) y `price_list_ids`. Sin porcentajes. Lo usa Purchase antes de confirmar (`PRICING_POLICY_NOT_CONFIGURED`).

Ejemplo de respuesta `200` (`CoverageResponse`; valores ilustrativos):

```json
{
  "items": [
    {
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "found": true,
      "covered": true,
      "price_list_ids": [
        "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b"
      ]
    }
  ]
}
```

### 61. `GET /companies/{company_id}/price-lists/{price_list_id}/pricing-policies`

`READ`. URL `…/companies/{company_id}/price-lists/{price_list_id}/pricing-policies`; permiso `pricing_policies:read`. Parámetros: `status` (`ACTIVE`, `INACTIVE`, `ALL`), `search` (≤ 100), `page`, `page_size`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/price-lists/5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b/pricing-policies?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[PricingPolicyResponse]` (`id` = `policy_id`, `company_id`, `price_list_id`, `name`, `markup_percentage` (vigente), `presentation_count`, `status`, `deactivated_at`, `deactivation_reason`, `version`, trazabilidad).

Ejemplo de respuesta `200` (`PaginatedResponse_PricingPolicyResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "status": "ACTIVE",
      "version": 1,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "name": "Margen general 30 %",
      "markup_percentage": "30",
      "presentation_count": 1,
      "deactivated_at": null,
      "deactivation_reason": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 62. `POST /companies/{company_id}/price-lists/{price_list_id}/pricing-policies`

`WRITE` (no modifica precios). URL `…/companies/{company_id}/price-lists/{price_list_id}/pricing-policies`; permiso `pricing_policies:create`. Cuerpo (`PricingPolicyCreate`): `name` (1–120; único en la lista: `409 POLICY_NAME_DUPLICATE`), `markup_percentage` (0 a 1000; `422 MARKUP_PERCENTAGE_OUT_OF_RANGE`), `company_product_presentation_ids` (hasta 1000; cada presentación pertenece a lo sumo a una política de la misma lista: `409 PRESENTATION_ALREADY_IN_POLICY`).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/price-lists/5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b/pricing-policies' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Margen general 30 %",
    "markup_percentage": "30",
    "company_product_presentation_ids": [
      "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83"
    ]
  }'
```
Respuesta `201`.

```json
{
  "name": "Margen estándar",
  "markup_percentage": "35",
  "company_product_presentation_ids": ["a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83"]
}
```

### 63. `GET /pricing-policies/{policy_id}`

`READ`. URL `…/pricing-policies/{policy_id}`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PricingPolicyResponse`; valores ilustrativos):

```json
{
  "id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "name": "Margen general 30 %",
  "markup_percentage": "30",
  "presentation_count": 1,
  "deactivated_at": null,
  "deactivation_reason": null
}
```

### 64. `PUT /pricing-policies/{policy_id}`

`WRITE`. URL `…/pricing-policies/{policy_id}`; permiso `pricing_policies:update`. Cuerpo (`PricingPolicyRename`): `name` (obligatorio), `version` (opcional). Solo renombra.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "name": "Margen general 30 %"
  }'
```

Ejemplo de respuesta `200` (`PricingPolicyResponse`; valores ilustrativos):

```json
{
  "id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "name": "Margen general 30 %",
  "markup_percentage": "30",
  "presentation_count": 1,
  "deactivated_at": null,
  "deactivation_reason": null
}
```

### 65. `GET /pricing-policies/{policy_id}/terms`

`READ`. URL `…/pricing-policies/{policy_id}/terms`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d/terms' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: **array** de `PolicyTermResponse` (`id`, `markup_percentage`, `valid_from`, `valid_to`, `created_by`, `closed_by`): historial inmutable de porcentajes.

Ejemplo de respuesta `200` (`None`; valores ilustrativos):

```json
[
  {
    "id": "cb3f20d2-d67f-4944-8a4d-97bc9aa54f94",
    "markup_percentage": "30",
    "valid_from": "2026-10-01T00:00:00Z",
    "valid_to": null,
    "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
    "closed_by": null
  }
]
```

### 66. `GET /pricing-policies/{policy_id}/presentations`

`READ`. URL `…/pricing-policies/{policy_id}/presentations`; `include_closed` (boolean), `page`, `page_size`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d/presentations?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[PolicyPresentationResponse]` (`id`, `company_product_presentation_id`, `valid_from`, `valid_to`, `created_by`, `closed_by`).

Ejemplo de respuesta `200` (`PaginatedResponse_PolicyPresentationResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "valid_from": "2026-10-01T00:00:00Z",
      "valid_to": null,
      "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
      "closed_by": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 67. `POST /pricing-policies/{policy_id}/presentations`

`WRITE`. URL `…/pricing-policies/{policy_id}/presentations`; permiso `pricing_policies:update`. Cuerpo (`PresentationsChange`): `version` (opcional), `company_product_presentation_ids` (límite efectivo **1000** por solicitud, `max_length=1000` en el modelo, verificado en el código; el resumen del contrato de creación dice «hasta 100», que es el límite al crear la política). Abre una vigencia por presentación; `409 PRESENTATION_ALREADY_IN_POLICY`, `409 POLICY_INACTIVE`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d/presentations' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "company_product_presentation_ids": [
      "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83"
    ]
  }'
```
Respuesta `200` con la política.

Ejemplo de respuesta `200` (`PricingPolicyResponse`; valores ilustrativos):

```json
{
  "id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "name": "Margen general 30 %",
  "markup_percentage": "30",
  "presentation_count": 1,
  "deactivated_at": null,
  "deactivation_reason": null
}
```

### 68. `POST /pricing-policies/{policy_id}/percentage`

`HIGH_RISK` (desde la siguiente recepción cambian los precios de venta calculados). URL `…/pricing-policies/{policy_id}/percentage`; permiso `pricing_policies:update`. Cuerpo (`PercentageChange`): `version` (opcional), `markup_percentage` (obligatorio, 0–1000). Cierra el término vigente y abre otro; no modifica precios existentes.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d/percentage' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "markup_percentage": "30"
  }'
```

Ejemplo de respuesta `200` (`PricingPolicyResponse`; valores ilustrativos):

```json
{
  "id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "name": "Margen general 30 %",
  "markup_percentage": "30",
  "presentation_count": 1,
  "deactivated_at": null,
  "deactivation_reason": null
}
```

### 69. `POST /pricing-policies/{policy_id}/presentations/remove`

`WRITE`. URL `…/pricing-policies/{policy_id}/presentations/remove`; permiso `pricing_policies:update`. Cuerpo `PresentationsChange`. Cierra la vigencia de las presentaciones (`409 PRESENTATION_NOT_IN_POLICY`).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d/presentations/remove' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "company_product_presentation_ids": [
      "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83"
    ]
  }'
```

Ejemplo de respuesta `200` (`PricingPolicyResponse`; valores ilustrativos):

```json
{
  "id": "812fee6b-c24f-4c11-8c03-87e9fe93c0ae",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "name": "Margen general 30 %",
  "markup_percentage": "30",
  "presentation_count": 1,
  "deactivated_at": null,
  "deactivation_reason": null
}
```

### 70. `POST /pricing-policies/{policy_id}/deactivate`

`HIGH_RISK` · estado final (no se reactiva); las presentaciones quedan sin política y las recepciones posteriores se omiten (`SKIPPED_NO_POLICY`). URL `…/pricing-policies/{policy_id}/deactivate`; permiso `pricing_policies:delete`. Cuerpo (`PolicyDeactivation`): `version` (opcional), `reason` (obligatorio, 1–500). Cierra el término y las asignaciones.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/pricing-policies/7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d/deactivate' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "reason": "Solicitud del cliente"
  }'
```

Ejemplo de respuesta `200` (`PricingPolicyResponse`; valores ilustrativos):

```json
{
  "id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "name": "Margen general 30 %",
  "markup_percentage": "30",
  "presentation_count": 1,
  "deactivated_at": null,
  "deactivation_reason": null
}
```

### 71. `POST /companies/{company_id}/automatic-price-update-requests`

`WRITE`. URL `…/companies/{company_id}/automatic-price-update-requests`; permiso `automatic_price_update_requests:submit` **y** identidad técnica (cuenta de servicio de Purchase). **No usar desde el frontend.** Cuerpo (`PriceUpdateRequestIn`): `contract_version` (1), `purchase_detail_id`, `purchase_id`, `branch_id`, `company_product_id`, `company_product_presentation_id`, `sequence` (> 0), `previous_sequence`, `currency_code`, `line_total` (≥ 0), `quantity` (> 0), `previous_purchase_detail_id`, `previous_line_total`, `previous_quantity`, `received_at`, `received_by_user_id`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/automatic-price-update-requests' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "contract_version": 1,
    "purchase_detail_id": "77cd1afa-2a02-454d-8b23-7a29331aab97",
    "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
    "branch_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
    "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
    "sequence": 1,
    "currency_code": "COP",
    "line_total": "1600.00",
    "quantity": "2",
    "received_at": "2026-10-19T15:04:05Z",
    "received_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d"
  }'
```
Respuesta `202` (`PriceUpdateRequestAccepted`): `request_id` y `applications[]` (`id`, `price_list_id`, `status`), una por lista con política aplicable. `409 REQUEST_CONFLICT` / `SEQUENCE_CONFLICT` si la solicitud es incoherente con la serie.

Ejemplo de respuesta `202` (`PriceUpdateRequestAccepted`; valores ilustrativos):

```json
{
  "request_id": "f68d2c36-58a2-4018-8437-29b214bc84c9",
  "applications": [
    {
      "id": "07d5d6fb-52f6-4f2b-8370-1318d5d4a00f",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "status": "APPLIED"
    }
  ]
}
```

### 72. `GET /companies/{company_id}/automatic-price-applications`

`READ`. URL `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/automatic-price-applications`; permiso `automatic_price_applications:read` (grupos `superadmin` y `admin`). Parámetros: `status` (`PENDING`, `FAILED`, `APPLIED`, `UNCHANGED`, `SKIPPED_NO_POLICY`, `SKIPPED_LIST_NOT_EFFECTIVE`, `SKIPPED_CURRENCY_MISMATCH`, `SKIPPED_PRESENTATION_INACTIVE`, `SKIPPED_ZERO_COST`, `RESOLVED`), `price_list_id`, `company_product_presentation_id`, `purchase_id`, `page`, `page_size`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/automatic-price-applications?page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```
Respuesta `200`: `PaginatedResponse[AutomaticPriceApplicationResponse]`.

Ejemplo de respuesta `200` (`PaginatedResponse_AutomaticPriceApplicationResponse_`; valores ilustrativos):

```json
{
  "items": [
    {
      "id": "e6d7d0c7-a0be-4f4b-8bca-631867ff85c8",
      "company_id": "550e8400-e29b-41d4-a716-446655440000",
      "request_id": "f68d2c36-58a2-4018-8437-29b214bc84c9",
      "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
      "purchase_detail_id": "77cd1afa-2a02-454d-8b23-7a29331aab97",
      "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
      "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
      "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
      "sequence": 1,
      "received_at": "2026-10-19T15:04:05Z",
      "received_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "policy_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
      "markup_percentage": "30",
      "current_unit_cost": "500.00",
      "previous_unit_cost": null,
      "reference_cost": "500.00",
      "previous_price": "800.00",
      "new_price": "650.00",
      "previous_price_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
      "new_price_item_id": "8b9c0d1e-2f3a-4b4c-9d5e-6f7a8b9c0d1e",
      "cancelled_future_item_ids": [
        "6c3a0e48-e654-4fd0-8983-0ba7e6d39921"
      ],
      "status": "APPLIED",
      "attempts": 1,
      "next_attempt_at": null,
      "last_error_code": null,
      "first_attempt_at": null,
      "completed_at": null,
      "resolved_by": null,
      "resolution_reason": null,
      "version": 1,
      "created_at": "2026-10-19T15:04:05Z",
      "updated_at": "2026-10-19T15:04:05Z"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

`AutomaticPriceApplicationResponse`: `id`, `company_id`, `request_id`, `purchase_id`, `purchase_detail_id`, `price_list_id`, `company_product_id`, `company_product_presentation_id`, `sequence`, `received_at`, `received_by_user_id`, `policy_id`, `markup_percentage`, `current_unit_cost`, `previous_unit_cost`, `reference_cost`, `previous_price`, `new_price`, `previous_price_item_id`, `new_price_item_id`, `cancelled_future_item_ids[]`, `status`, `attempts`, `next_attempt_at`, `last_error_code`, `first_attempt_at`, `completed_at`, `resolved_by`, `resolution_reason`, `version`, `created_at`, `updated_at`.

Reglas (verificadas): cada aplicación se procesa por un *worker* en su propia transacción, en orden de `sequence`. Orden de decisión: lista no vigente → moneda distinta → presentación inactiva → costo ≤ 0 → sin política (`SKIPPED_NO_POLICY`) → precio igual (`UNCHANGED`) → `APPLIED`. Con política se cancelan **siempre** los precios futuros de esa lista y presentación (`closure_reason: AUTOMATIC_SUPERSEDED`); `APPLIED` cierra el precio vigente y crea el nuevo con `origin: AUTOMATIC` a partir del costo de referencia × (1 + `markup_percentage`/100). Un fallo deja `FAILED` con reintentos (`attempts`, `next_attempt_at`).

### 73. `GET /companies/{company_id}/automatic-price-applications/{application_id}`

`READ`. URL `…/companies/{company_id}/automatic-price-applications/{application_id}`; permiso `automatic_price_applications:read`. `200`; `404`.

Ejemplo de solicitud (sin cuerpo):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/automatic-price-applications/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`AutomaticPriceApplicationResponse`; valores ilustrativos):

```json
{
  "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "request_id": "f68d2c36-58a2-4018-8437-29b214bc84c9",
  "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "purchase_detail_id": "77cd1afa-2a02-454d-8b23-7a29331aab97",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "sequence": 1,
  "received_at": "2026-10-19T15:04:05Z",
  "received_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "policy_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "markup_percentage": "30",
  "current_unit_cost": "500.00",
  "previous_unit_cost": null,
  "reference_cost": "500.00",
  "previous_price": "800.00",
  "new_price": "650.00",
  "previous_price_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
  "new_price_item_id": "8b9c0d1e-2f3a-4b4c-9d5e-6f7a8b9c0d1e",
  "cancelled_future_item_ids": [
    "6c3a0e48-e654-4fd0-8983-0ba7e6d39921"
  ],
  "status": "APPLIED",
  "attempts": 1,
  "next_attempt_at": null,
  "last_error_code": null,
  "first_attempt_at": null,
  "completed_at": null,
  "resolved_by": null,
  "resolution_reason": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z"
}
```

### 74. `POST /companies/{company_id}/automatic-price-applications/{application_id}/resolution`

`WRITE` (no modifica precios). URL `…/companies/{company_id}/automatic-price-applications/{application_id}/resolution`; permiso `automatic_price_applications:resolve` (grupos `superadmin` y `admin`). Cuerpo (`ApplicationResolution`): `version` (opcional), `reason` (obligatorio, 10–500). Marca como `RESOLVED` una aplicación `PENDING` o `FAILED` para que deje de reintentarse; `409 APPLICATION_ALREADY_FINAL` si ya terminó.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/automatic-price-applications/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d/resolution' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1,
    "reason": "Solicitud del cliente"
  }'
```
Respuesta `200`.

Ejemplo de respuesta `200` (`AutomaticPriceApplicationResponse`; valores ilustrativos):

```json
{
  "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "request_id": "f68d2c36-58a2-4018-8437-29b214bc84c9",
  "purchase_id": "4b5c6d7e-8f9a-4b0c-8d1e-2f3a4b5c6d7e",
  "purchase_detail_id": "77cd1afa-2a02-454d-8b23-7a29331aab97",
  "price_list_id": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b",
  "company_product_id": "e3f4a5b6-c7d8-4e9f-8a0b-1c2d3e4f5a61",
  "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83",
  "sequence": 1,
  "received_at": "2026-10-19T15:04:05Z",
  "received_by_user_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "policy_id": "7a8b9c0d-1e2f-4a3b-8c4d-5e6f7a8b9c0d",
  "markup_percentage": "30",
  "current_unit_cost": "500.00",
  "previous_unit_cost": null,
  "reference_cost": "500.00",
  "previous_price": "800.00",
  "new_price": "650.00",
  "previous_price_item_id": "6f7a8b9c-0d1e-4f2a-9b3c-4d5e6f7a8b9c",
  "new_price_item_id": "8b9c0d1e-2f3a-4b4c-9d5e-6f7a8b9c0d1e",
  "cancelled_future_item_ids": [
    "6c3a0e48-e654-4fd0-8983-0ba7e6d39921"
  ],
  "status": "APPLIED",
  "attempts": 1,
  "next_attempt_at": null,
  "last_error_code": null,
  "first_attempt_at": null,
  "completed_at": null,
  "resolved_by": null,
  "resolution_reason": null,
  "version": 1,
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z"
}
```

### 75. `POST /company-suppliers/{company_supplier_id}/block`

| | |
|---|---|
| Clasificación | `HIGH_RISK` · Bloquear proveedor |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/{company_supplier_id}/block` |
| Permiso | `perm:commercial-relationship:company_suppliers:delete` |
| Alcance | Empresa (la del proveedor; membresía `ACTIVE` evaluada en Operational Context) |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_supplier_id` | ruta | UUID | Sí | [company_supplier_id](../parametros/supplier-id.md) |

Cuerpo (`SupplierBlockRequest`; rechaza campos adicionales): `block_reason` (string 1–500, obligatorio) y `version` (integer ≥ 1, opcional).

Efecto: `BLOCKED` con motivo; no elegible en compras (`422 COMPANY_SUPPLIER_BLOCKED` al registrar condiciones o productos del proveedor). Transición no permitida desde el estado actual → `409 COMMERCIAL_RELATIONSHIP.INVALID_STATUS_TRANSITION`; `version` enviada y distinta → `409 COMMERCIAL_RELATIONSHIP.VERSION_CONFLICT`; proveedor inexistente o de una empresa sin membresía → `404`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60/block' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "block_reason": "Incumplimiento de pago",
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanySupplierResponse`; valores ilustrativos):

```json
{
  "id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "BLOCKED",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "PRV-0001",
  "display_name": "Distribuidora Farma S.A.S.",
  "preferred_contact_person_id": null,
  "block_reason": "Incumplimiento de pago"
}
```

### 76. `POST /company-suppliers/{company_supplier_id}/unblock`

| | |
|---|---|
| Clasificación | `WRITE` · Desbloquear proveedor |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/{company_supplier_id}/unblock` |
| Permiso | `perm:commercial-relationship:company_suppliers:update` |
| Alcance | Empresa (la del proveedor; membresía `ACTIVE` evaluada en Operational Context) |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_supplier_id` | ruta | UUID | Sí | [company_supplier_id](../parametros/supplier-id.md) |

Cuerpo (`VersionRequest`; rechaza campos adicionales): `version` (integer ≥ 1, opcional); se acepta `{}` o ningún cuerpo.

Efecto: Vuelve a `ACTIVE`; revalida la organización en Party Identity. Transición no permitida desde el estado actual → `409 COMMERCIAL_RELATIONSHIP.INVALID_STATUS_TRANSITION`; `version` enviada y distinta → `409 COMMERCIAL_RELATIONSHIP.VERSION_CONFLICT`; proveedor inexistente o de una empresa sin membresía → `404`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60/unblock' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "version": 1
  }'
```

Ejemplo de respuesta `200` (`CompanySupplierResponse`; valores ilustrativos):

```json
{
  "id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-10-19T15:04:05Z",
  "updated_at": "2026-10-19T15:04:05Z",
  "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
  "internal_code": "PRV-0001",
  "display_name": "Distribuidora Farma S.A.S.",
  "preferred_contact_person_id": null,
  "block_reason": null
}
```

### 77. `GET /companies/{company_id}/supplier-candidates`

| | |
|---|---|
| Clasificación | `READ` · Organizaciones que pueden ser proveedoras y si ya están asociadas |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/supplier-candidates` |
| Permiso | `perm:commercial-relationship:company_suppliers:read` |
| Alcance | Empresa (membresía `ACTIVE` evaluada en Operational Context) |
| Cabeceras | `Authorization` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | [company_id](../parametros/company-id.md) |
| `search` | query | string 1–100 | No | Texto del usuario; busca en razón social, nombre comercial y número de identificación |
| `page`, `page_size` | query | integer (`page` ≥ 1; `page_size` 1–100, por defecto 20) | No | Interfaz |

Efecto: ninguno (lectura). Lista las organizaciones `ACTIVE` de Party Identity ordenadas por razón social, sin la de la propia empresa, con `association`: `NOT_ASSOCIATED` o el estado del proveedor (`ACTIVE`, `INACTIVE`, `BLOCKED`), y su `company_supplier_id`, `internal_code` y `display_name` si ya está asociada. Cualquiera sirve para una compra ([Purchase 3](purchase.md#3-post-companiescompany_idpurchases)). Sin membresía → `404`; sin permiso de lectura de organizaciones en Party Identity → `403 PARTY_IDENTITY_ACCESS_DENIED`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X GET 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/supplier-candidates?search=farma&page=1&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PaginatedResponse[SupplierCandidateResponse]`; valores ilustrativos):

```json
{
  "items": [
    {
      "organization_identity_id": "0f1e2d3c-4b5a-4968-8776-655443322111",
      "identification_type": "NIT",
      "identification_number": "890300546-6",
      "legal_name": "Distribuidora Farma S.A.S.",
      "trade_name": "Farma",
      "association": "ACTIVE",
      "company_supplier_id": "d2e3f4a5-b6c7-4d8e-9f0a-1b2c3d4e5f60",
      "internal_code": "PRV-0001",
      "display_name": "Distribuidora Farma S.A.S."
    },
    {
      "organization_identity_id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
      "identification_type": "NIT",
      "identification_number": "900111111-1",
      "legal_name": "Farmacéutica del Valle S.A.",
      "trade_name": null,
      "association": "NOT_ASSOCIATED",
      "company_supplier_id": null,
      "internal_code": null,
      "display_name": null
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 2,
  "total_pages": 1
}
```

### 78. `POST /companies/{company_id}/company-suppliers/ensure`

| | |
|---|---|
| Clasificación | `WRITE` · Asegurar el proveedor de una compra |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-suppliers/ensure` |
| Permiso | `perm:commercial-relationship:company_suppliers:ensure` y **identidad técnica**: solo la cuenta de servicio `purchase-service`; un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía: la llama Purchase después de validar el acceso del usuario a la empresa y la sucursal) |
| Cabeceras | `Authorization` (token `client_credentials` de Purchase), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la compra |

Cuerpo (`SupplierEnsureRequest`; rechaza campos adicionales): `organization_identity_id` (UUID, obligatorio) y `on_behalf_of` (string 1–255, opcional: el `sub` del usuario que compra, que queda como autor; sin él, la cuenta técnica).

Efecto: deja la organización como proveedor `ACTIVE` de la empresa y responde cómo lo logró en `outcome`:

- `CREATED` (`201` con `Location`): no estaba asociada; se asocia con `internal_code` `PRV-<número sin dígito de verificación>` (o `-2`…`-9` si ese código ya está en uso) y `display_name` la razón social;
- `REACTIVATED` (`200`): estaba `INACTIVE`;
- `UNBLOCKED` (`200`): estaba `BLOCKED`;
- `EXISTING` (`200`): ya estaba `ACTIVE`; no cambia nada.

Con `UNBLOCKED`, `previous_block_reason` trae el motivo del bloqueo que tenía; en los demás casos es `null`. Junto con `version`, Purchase lo usa para deshacer el cambio si la compra no se guarda ([83](#83-post-companiescompany_idcompany-suppliersensureundo)).

Es idempotente y no crea copias. Cada cambio se audita como el alta, la reactivación o el desbloqueo manual. Errores: organización inexistente → `422 ORGANIZATION_IDENTITY_NOT_FOUND`; no activa → `422 ORGANIZATION_IDENTITY_INACTIVE`; la de la propia empresa → `422 SELF_RELATIONSHIP_NOT_ALLOWED`; sin el permiso o sin identidad técnica → `403 FORBIDDEN`. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Purchase):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-suppliers/ensure' \
  -H "Authorization: Bearer $PURCHASE_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "organization_identity_id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
    "on_behalf_of": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
  }'
```

Ejemplo de respuesta `201` (`SupplierEnsureResponse`; valores ilustrativos):

```json
{
  "id": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-11-22T15:04:05Z",
  "updated_at": "2026-11-22T15:04:05Z",
  "organization_identity_id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
  "internal_code": "PRV-900111111",
  "display_name": "Farmacéutica del Valle S.A.",
  "preferred_contact_person_id": null,
  "block_reason": null,
  "outcome": "CREATED",
  "previous_block_reason": null
}
```

### 79. `GET /companies/{company_id}/customer-candidates`

| | |
|---|---|
| Clasificación | `READ` · Personas u organizaciones que pueden ser clientes y si ya lo son |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/customer-candidates` |
| Permiso | `perm:commercial-relationship:company_customers:read` |
| Alcance | Empresa (membresía `ACTIVE` evaluada en Operational Context) |
| Cabeceras | `Authorization` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | [company_id](../parametros/company-id.md) |
| `customer_kind` | query | `PERSON` (por defecto) u `ORGANIZATION` | No | Interfaz |
| `search` | query | string 1–100 | No | Texto del usuario; en personas busca en número de identificación, nombres y apellidos; en organizaciones, en razón social, nombre comercial y número |
| `page`, `page_size` | query | integer (`page` ≥ 1; `page_size` 1–100, por defecto 20) | No | Interfaz |

Efecto: ninguno (lectura). Lista las personas (o, con `customer_kind=ORGANIZATION`, las organizaciones, sin la de la propia empresa) `ACTIVE` de Party Identity, de todo SIO, con `association`: `NOT_ASSOCIATED` (aún no es cliente de la empresa) o el estado del cliente (`ACTIVE`, `INACTIVE`), y su `company_customer_id`, `internal_code` y `display_name` si ya lo es. `name` es el nombre completo de la persona o la razón social; `trade_name` solo aplica a organizaciones. Cada candidato trae además todos sus datos de Party Identity: en personas, `first_name`, `middle_name`, `last_name`, `second_last_name`, `birth_date`, `verification_status` y `country_id` (país del documento); en organizaciones, `country_id`, `organization_type`, `registration_status` y `website` (los de la otra clase van en `null`). `contact` es el perfil de contacto vigente (`email`, `phone`, `address_line`, `country_id`, `administrative_division_id`, `city_id`, `postal_code` y `valid_from`) o `null` si no tiene; se lee para toda la página en una sola consulta a Party Identity ([Party Identity 58 y 59](party-identity.md#58-get-person-contact-profiles)). Los lugares van como ids de Geography. Cualquiera sirve para una venta ([Sales 2](sales.md#2-post-companiescompany_idsales)): se registra o se reactiva al crear el borrador. Sin membresía → `404`; sin permiso de lectura de personas u organizaciones, o de sus perfiles de contacto, en Party Identity → `403 PARTY_IDENTITY_ACCESS_DENIED`.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X GET 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/customer-candidates?customer_kind=PERSON&search=1099000048&page=1&page_size=20' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `200` (`PaginatedResponse[CustomerCandidateResponse]`; valores ilustrativos):

```json
{
  "items": [
    {
      "customer_kind": "PERSON",
      "person_identity_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "organization_identity_id": null,
      "identification_type": "CC",
      "identification_number": "1099000048",
      "name": "Carlos Alberto Mendoza Ramírez",
      "trade_name": null,
      "association": "NOT_ASSOCIATED",
      "company_customer_id": null,
      "internal_code": null,
      "display_name": null,
      "first_name": "Carlos",
      "middle_name": "Alberto",
      "last_name": "Mendoza",
      "second_last_name": "Ramírez",
      "birth_date": "1988-03-14",
      "verification_status": "UNVERIFIED",
      "country_id": "c0a80101-0000-4000-8000-000000000001",
      "organization_type": null,
      "registration_status": null,
      "website": null,
      "contact": {
        "email": "carlos.mendoza@example.com",
        "phone": "+57 300 555 0148",
        "address_line": "Calle 10 # 5-20",
        "country_id": "c0a80101-0000-4000-8000-000000000001",
        "administrative_division_id": "c0a80101-0000-4000-8000-000000000002",
        "city_id": "c0a80101-0000-4000-8000-000000000003",
        "postal_code": null,
        "valid_from": "2026-11-20T15:04:05Z"
      }
    }
  ],
  "page": 1,
  "page_size": 20,
  "total_records": 1,
  "total_pages": 1
}
```

### 80. `POST /companies/{company_id}/company-customers/ensure`

| | |
|---|---|
| Clasificación | `WRITE` · Asegurar el cliente de una venta |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-customers/ensure` |
| Permiso | `perm:commercial-relationship:company_customers:ensure` y **identidad técnica**: solo la cuenta de servicio `sales-service`; un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía: la llama Sales después de validar el acceso del usuario a la empresa y la sucursal) |
| Cabeceras | `Authorization` (token `client_credentials` de Sales), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la venta |

Cuerpo (`CustomerEnsureRequest`; rechaza campos adicionales): `person_identity_id` u `organization_identity_id` (UUID; exactamente uno, si no `422`) y `on_behalf_of` (string 1–255, opcional: el `sub` del usuario que vende, que queda como autor; sin él, la cuenta técnica).

Efecto: deja la persona u organización como cliente `ACTIVE` de la empresa y responde cómo lo logró en `outcome`:

- `CREATED` (`201` con `Location`): no era cliente; se registra con `internal_code` `CLI-<número de documento>` (en un NIT, sin dígito de verificación; `-2`…`-9` si ese código ya está en uso) y `display_name` el nombre completo de la persona o la razón social;
- `REACTIVATED` (`200`): estaba `INACTIVE`;
- `EXISTING` (`200`): ya estaba `ACTIVE`; no cambia nada.

Es idempotente y no crea copias. Cada cambio se audita como el alta o la reactivación manual. Si la venta no se guarda, Sales lo deshace con `id`, `outcome` y `version` ([84](#84-post-companiescompany_idcompany-customersensureundo)). Confirmar una venta no la llama. Errores: identidad inexistente → `422 PERSON_IDENTITY_NOT_FOUND` / `ORGANIZATION_IDENTITY_NOT_FOUND`; no activa → `422 PERSON_IDENTITY_INACTIVE` / `ORGANIZATION_IDENTITY_INACTIVE`; la organización de la propia empresa → `422 SELF_RELATIONSHIP_NOT_ALLOWED`; sin el permiso o sin identidad técnica → `403 FORBIDDEN`. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Sales):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-customers/ensure' \
  -H "Authorization: Bearer $SALES_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "person_identity_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "on_behalf_of": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
  }'
```

Ejemplo de respuesta `201` (`CustomerEnsureResponse`; valores ilustrativos):

```json
{
  "id": "a4b5c6d7-e8f9-4a0b-9c1d-2e3f4a5b6c7d",
  "company_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "ACTIVE",
  "version": 1,
  "created_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "updated_by": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c",
  "created_at": "2026-11-22T15:04:05Z",
  "updated_at": "2026-11-22T15:04:05Z",
  "customer_kind": "PERSON",
  "person_identity_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "organization_identity_id": null,
  "internal_code": "CLI-1099000048",
  "display_name": "Carlos Alberto Mendoza Ramírez",
  "preferred_contact_person_id": null,
  "outcome": "CREATED"
}
```

### 81. `POST /companies/{company_id}/pricing-policies:ensure`

| | |
|---|---|
| Clasificación | `WRITE` · Crear o completar la lista de precios y su política de ganancia |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/pricing-policies:ensure` |
| Permiso | `perm:commercial-relationship:price_lists:create`, `perm:commercial-relationship:pricing_policies:create` y `perm:commercial-relationship:pricing_policies:update` (los tres) |
| Alcance | Empresa (membresía de escritura y empresa `ACTIVE`) |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | `GET /me/operational-context` de Operational Context |

Cuerpo (`PricingEnsureRequest`; rechaza campos adicionales):

- `price_list`: los mismos campos que crear una lista (47): `code`, `name`, `currency_code`, `description`, `valid_from`, `valid_to`, `is_default`.
- `policy`: `name` (1–120), `markup_percentage` (0–1000) y `company_product_presentation_ids` (1 a 100 presentaciones de la empresa, activas y vendibles).

Efecto, todo o nada en una sola transacción (une las operaciones 47, 62 y 67):

1. **Lista**: se busca por `code` en la empresa, sin distinguir mayúsculas. Si no existe se crea como en la 47. Si existe no se modifica; si los datos enviados son otros, se avisa con `PRICE_LIST_FIELDS_IGNORED` y los campos en `fields`. Si existe pero está `INACTIVE` → `422 PRICE_LIST_INACTIVE`.
2. **Política**: se busca por `name` entre las activas de la lista, sin distinguir mayúsculas. Si no existe se crea con el porcentaje. Si existe no se cambia su porcentaje; si es otro, se avisa con `MARKUP_PERCENTAGE_IGNORED` (`current` y `requested`). El porcentaje se cambia con la 68.
3. **Presentaciones**: se asignan las que falten (`ASSIGNED`); las que ya estaban salen `ALREADY_ASSIGNED`. Si alguna está en **otra** política activa de la misma lista → `409 PRESENTATION_ALREADY_IN_POLICY` con `conflict` (`pricing_policy_id` y `name` de esa política) y no se guarda nada.

`201` con `Location` de la política si se creó o asignó algo; `200` si todo ya existía. Un error trae `failed_part` con la parte que falló: `price_list`, `policy` o `presentations[i]` (posición en la lista enviada, sin repetidos). Cada parte deja el mismo evento de auditoría que si se hiciera por separado (`CREATE_PRICE_LIST`, `CREATE_PRICING_POLICY`, `ASSIGN_PRICING_POLICY_PRESENTATION`). Ninguna parte modifica precios: rigen desde la siguiente recepción.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/pricing-policies:ensure' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "price_list": {
      "code": "PUBLICO",
      "name": "Precios al público",
      "description": "Lista de precios de venta al público",
      "currency_code": "COP",
      "valid_from": null,
      "valid_to": null,
      "is_default": true
    },
    "policy": {
      "name": "Medicamentos 50%",
      "markup_percentage": "50",
      "company_product_presentation_ids": ["b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e"]
    }
  }'
```

Ejemplo de respuesta `201` (`PricingEnsureResponse`; valores ilustrativos, campos de auditoría abreviados):

```json
{
  "price_list": {
    "result": "CREATED",
    "id": "c2d3e4f5-a6b7-4c8d-9e0f-1a2b3c4d5e6f",
    "company_id": "550e8400-e29b-41d4-a716-446655440000",
    "code": "PUBLICO",
    "name": "Precios al público",
    "description": "Lista de precios de venta al público",
    "currency_code": "COP",
    "is_default": true,
    "valid_from": null,
    "valid_to": null,
    "status": "ACTIVE",
    "version": 1
  },
  "policy": {
    "result": "CREATED",
    "id": "d3e4f5a6-b7c8-4d9e-8f1a-2b3c4d5e6f7a",
    "price_list_id": "c2d3e4f5-a6b7-4c8d-9e0f-1a2b3c4d5e6f",
    "name": "Medicamentos 50%",
    "markup_percentage": "50.0000",
    "presentation_count": 1,
    "deactivated_at": null,
    "deactivation_reason": null,
    "status": "ACTIVE",
    "version": 1
  },
  "presentations": [
    { "company_product_presentation_id": "b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e", "result": "ASSIGNED" }
  ],
  "warnings": []
}
```

### 82. `PUT /company-suppliers/{company_supplier_id}/with-organization`

| | |
|---|---|
| Clasificación | `WRITE` · Actualizar el proveedor y su organización de Party Identity en una sola solicitud |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/{company_supplier_id}/with-organization` |
| Permiso | `perm:commercial-relationship:company_suppliers:update` y `perm:party-identity:organization_identities:update` (los dos) |
| Alcance | Empresa del proveedor (membresía de escritura y empresa `ACTIVE`) |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_supplier_id` | ruta | UUID | Sí | `GET /companies/{company_id}/company-suppliers` (19) |

Cuerpo (`SupplierWithOrganizationUpdate`; rechaza campos adicionales; al menos una de las dos partes, cada una parcial):

- `organization`: `legal_name`, `trade_name`, `organization_type`, `registration_status`, `website` y `version` opcional. Solo lo que cambia; `null` borra un campo opcional (`legal_name` no admite `null`). El NIT (`identification_type`, `identification_number`) y el país **no** se cambian aquí: si llegan → `422`. Límites y reglas, los mismos de Party Identity: `legal_name` y `trade_name` ≤ 200 (nombre con al menos una letra), `organization_type` ≤ 40, `registration_status` ≤ 30 y `website` ≤ 300 (sitio web, p. ej. `https://empresa.com.co`); un texto en blanco en un campo opcional equivale a `null`. Si no cumplen → `422 VALIDATION_ERROR`, sin llamar a Party Identity.
- `supplier`: los mismos campos que la 22 (`internal_code`, `display_name`, `preferred_contact_person_id`) y `version` opcional.

Efecto, en orden (une la actualización de la organización en Party Identity con la 22):

1. **Revisiones del proveedor**, sin escribir: código interno no repetido y contacto preferido válido. Si fallan, no se toca nada.
2. **Organización**: se envía a Party Identity, con el token de quien llama, solo lo que cambia (`UNCHANGED` sin llamar si nada cambia). La organización la comparten **todas las empresas**: el cambio aplica para todas. Party Identity deja su propia auditoría.
3. **Proveedor**: si su `display_name` era igual a la razón social anterior y la razón social cambia, sigue a la nueva (aviso `DISPLAY_NAME_FOLLOWS_LEGAL_NAME`), salvo que la solicitud traiga su propio `display_name`. Deja `UPDATE_COMPANY_SUPPLIER` solo si algo cambia.

`200` con `result` (`UPDATED` o `UNCHANGED`) y `changed_fields` por parte; una parte que no se envió ni se tocó sale `null`. **Es todo o nada** (Constitución D29): si Party Identity no responde, la parte se reintenta hasta tres veces; si falla el proveedor después de cambiar la organización, la organización vuelve a sus valores anteriores y el error trae `failed_part: "supplier"`, `supplier_update` con la organización `ROLLED_BACK` y `rollback` (`complete`, `undone`, `kept`). Si no se pudo deshacer, la organización sale `UPDATED`, `rollback.complete` es `false` y el mensaje dice que quedó guardada. Todos estos errores traen `rollback`. Errores con `failed_part: "organization"`: `422 ORGANIZATION_UPDATE_REJECTED` (Party Identity rechazó los datos; trae `provider_code` y `provider_errors`), `422` si la organización no existe, `403 PARTY_IDENTITY_ACCESS_DENIED`. Con `failed_part: "supplier"`: `409 DUPLICATE_INTERNAL_CODE`, `409 VERSION_CONFLICT` o el error del contacto preferido.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X PUT 'https://sio-commercial-relationship-dev.onrender.com/api/v1/company-suppliers/a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d/with-organization' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "organization": {
      "legal_name": "EUROFARMA COLOMBIA S.A.S.",
      "trade_name": "Eurofarma",
      "website": "https://www.eurofarma.com.co"
    },
    "supplier": {
      "internal_code": "PRV-EUROFARMA"
    }
  }'
```

Ejemplo de respuesta `200` (`SupplierWithOrganizationResponse`; valores ilustrativos):

```json
{
  "organization": {
    "result": "UPDATED",
    "id": "f1e2d3c4-b5a6-4978-8a9b-0c1d2e3f4a5b",
    "changed_fields": ["legal_name", "website"]
  },
  "supplier": {
    "result": "UPDATED",
    "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
    "changed_fields": ["internal_code", "display_name"],
    "version": 3,
    "display_name": "EUROFARMA COLOMBIA S.A.S."
  },
  "warnings": [
    {
      "code": "DISPLAY_NAME_FOLLOWS_LEGAL_NAME",
      "message": "El nombre del proveedor era igual a la razón social anterior y se actualizó con la nueva."
    }
  ]
}
```

### 83. `POST /companies/{company_id}/company-suppliers/ensure:undo`

| | |
|---|---|
| Clasificación | `WRITE` · Deshacer el proveedor asegurado de una compra fallida |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-suppliers/ensure:undo` |
| Permiso | `perm:commercial-relationship:company_suppliers:ensure` y **identidad técnica**: solo la identidad técnica de Purchase (`purchase-service`); un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía, como la 78) |
| Cabeceras | `Authorization` (token `client_credentials` de Purchase), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la compra |

Cuerpo (`SupplierEnsureUndoRequest`; rechaza campos adicionales), con lo que devolvió la [78](#78-post-companiescompany_idcompany-suppliersensure):

- `company_supplier_id` (UUID, obligatorio): el `id` del proveedor;
- `outcome` (obligatorio): `CREATED`, `REACTIVATED` o `UNBLOCKED` (un `EXISTING` no cambió nada y no se deshace);
- `version` (entero ≥ 1, obligatorio): la `version` con la que lo dejó la 78;
- `previous_block_reason` (string, obligatorio con `UNBLOCKED`): el `previous_block_reason` de la 78;
- `on_behalf_of` (string 1–255, opcional): el `sub` del usuario que compraba; queda como autor.

Efecto (regla D29, todo o nada): Purchase la llama cuando la compra que pidió la 78 no se pudo guardar, para no dejar el proveedor a medias:

- `CREATED`: borra el proveedor recién asociado y audita `DELETE_COMPANY_SUPPLIER` con los valores borrados. Si ya no existe responde igual `204`: no queda nada que deshacer;
- `REACTIVATED`: lo vuelve a dejar `INACTIVE` (auditado como `DEACTIVATE_COMPANY_SUPPLIER`);
- `UNBLOCKED`: lo vuelve a dejar `BLOCKED` con `previous_block_reason` (auditado como `BLOCK_COMPANY_SUPPLIER`).

Responde `204` sin cuerpo. Errores: el proveedor cambió después de la 78 (otra `version`) → `409 VERSION_CONFLICT` y no se toca; el recién asociado ya tiene productos o condiciones de pago → `409 ENSURE_UNDO_NOT_ALLOWED` y no se borra; `REACTIVATED` o `UNBLOCKED` de un proveedor que no existe en la empresa → `404 NOT_FOUND`; `UNBLOCKED` sin `previous_block_reason` → `422`; sin el permiso o sin identidad técnica → `403 FORBIDDEN`. En esos casos Purchase informa en su error que el proveedor quedó guardado. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Purchase):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-suppliers/ensure:undo' \
  -H "Authorization: Bearer $PURCHASE_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_supplier_id": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
    "outcome": "CREATED",
    "version": 1,
    "on_behalf_of": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
  }'
```

Respuesta `204` sin cuerpo.

### 84. `POST /companies/{company_id}/company-customers/ensure:undo`

| | |
|---|---|
| Clasificación | `WRITE` · Deshacer el cliente asegurado de una venta fallida |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-customers/ensure:undo` |
| Permiso | `perm:commercial-relationship:company_customers:ensure` y **identidad técnica**: solo la identidad técnica de Sales (`sales-service`); un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía, como la 80) |
| Cabeceras | `Authorization` (token `client_credentials` de Sales), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la venta |

Cuerpo (`CustomerEnsureUndoRequest`; rechaza campos adicionales), con lo que devolvió la [80](#80-post-companiescompany_idcompany-customersensure): `company_customer_id` (UUID, obligatorio: el `id` del cliente), `outcome` (`CREATED` o `REACTIVATED`, obligatorio), `version` (entero ≥ 1, obligatorio) y `on_behalf_of` (string 1–255, opcional: el `sub` del usuario que vendía).

Efecto (regla D29, todo o nada): Sales la llama cuando la venta que pidió la 80 no se pudo guardar. `CREATED` borra el cliente recién registrado y audita `DELETE_COMPANY_CUSTOMER` (si ya no existe, `204` igual); `REACTIVATED` lo vuelve a dejar `INACTIVE` (`DEACTIVATE_COMPANY_CUSTOMER`).

Responde `204` sin cuerpo. Errores: el cliente cambió después de la 80 (otra `version`) → `409 VERSION_CONFLICT` y no se toca; `REACTIVATED` de un cliente que no existe en la empresa → `404 NOT_FOUND`; sin el permiso o sin identidad técnica → `403 FORBIDDEN`. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Sales):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-customers/ensure:undo' \
  -H "Authorization: Bearer $SALES_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_customer_id": "a4b5c6d7-e8f9-4a0b-9c1d-2e3f4a5b6c7d",
    "outcome": "CREATED",
    "version": 1,
    "on_behalf_of": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
  }'
```

Respuesta `204` sin cuerpo.

### 85. `POST /companies/{company_id}/pricing-policies:ensure-all`

| | |
|---|---|
| Clasificación | `WRITE` · Poner todas las presentaciones disponibles de la empresa en una política de ganancia |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/pricing-policies:ensure-all` |
| Permiso | `perm:commercial-relationship:price_lists:create`, `perm:commercial-relationship:pricing_policies:create` y `perm:commercial-relationship:pricing_policies:update` (los mismos de la [81](#81-post-companiescompany_idpricing-policiesensure)) |
| Alcance | Empresa, con membresía y la empresa `ACTIVE` |
| Cabeceras | `Authorization`, `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la sesión (`/me/operational-context`) |

Cuerpo (`PricingEnsureAllRequest`; rechaza campos adicionales): `price_list`, igual que en la 81 (`code`, `name`, `description`, `currency_code`, `valid_from`, `valid_to`, `is_default`), y `policy` con solo `name` y `markup_percentage` (de 0 a 1000, con hasta 4 decimales). **No lleva presentaciones**: enviar `company_product_presentation_ids` responde `422`. Opcional: `apply_last_purchase_cost` (boolean, `false` por defecto; enmienda 2026-12-05).

Efecto, en una sola solicitud y una sola transacción (todo o nada):

- Busca la lista por `code` y la política por `name` como la 81: si no existen las crea; si existen no las cambia y lo avisa en `warnings` (`PRICE_LIST_FIELDS_IGNORED`, `MARKUP_PERCENTAGE_IGNORED`). Una lista inactiva responde `422 PRICE_LIST_INACTIVE`.
- Toma **todas** las presentaciones `ACTIVE` y vendibles (`is_sellable = true`) de la empresa y asigna a la política las que le falten.
- Las que ya están en **otra** política activa de la misma lista no se tocan ni hacen fallar la solicitud: se dejan fuera y salen en `in_other_policy`. Así se puede crear primero una política especial y después esta, que cubre el resto.
- Sin `apply_last_purchase_cost` no cambia precios: el precio de cada presentación se calcula al recibir su siguiente compra (costo × (1 + porcentaje / 100)).
- Con `apply_last_purchase_cost: true`, cada presentación de la política que ya tuvo una compra recibida en SIO recibe su precio en la lista con **su propia** última compra recibida (la de mayor secuencia de esa presentación, no la última compra de la empresa). El cálculo es el de una recepción que llegara hoy: costo real = total de la línea ÷ cantidad; si bajó frente a la compra anterior de la misma presentación, se usa el promedio de los dos; precio = costo × (1 + porcentaje / 100), y **reemplaza** el precio vigente de la lista (también uno manual) y cancela los futuros. Lo hace el worker de precios automáticos en segundos, con una aplicación de origen `POLICY_ASSIGNMENT` por presentación. Las presentaciones sin compra recibida (por ejemplo, cargadas con la foto inicial) no reciben precio. Si ya hay una aplicación de este origen pendiente para la lista y la presentación, no se programa otra.

Responde `201` si creó, asignó o programó algo y `200` si todo ya estaba, con `Location` de la política. La respuesta es corta: no lista las presentaciones asignadas, solo los totales. `last_purchase_cost` es `null` sin la bandera; con ella trae `scheduled` (precios programados ahora), `already_scheduled` (ya tenían uno pendiente) y `without_purchase` (sin compra recibida).

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/pricing-policies:ensure-all' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "price_list": {
      "code": "PUBLICO",
      "name": "Precios al público",
      "description": "Lista de precios de venta al público",
      "currency_code": "COP",
      "valid_from": null,
      "valid_to": null,
      "is_default": true
    },
    "policy": {
      "name": "Margen general 30%",
      "markup_percentage": "30"
    }
  }'
```

Ejemplo de respuesta `201` (`PricingEnsureAllResponse`; valores ilustrativos y recortados en `price_list` y `policy`, que son los mismos objetos de la 81):

```json
{
  "price_list": { "id": "b1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e", "code": "PUBLICO", "result": "CREATED" },
  "policy": { "id": "c2d3e4f5-a6b7-4c8d-9e0f-1a2b3c4d5e6f", "name": "Margen general 30%", "markup_percentage": "30.0000", "presentation_count": 4141, "result": "CREATED" },
  "totals": { "available": 4142, "assigned": 4141, "already_assigned": 0, "in_other_policy": 1 },
  "in_other_policy": [
    { "company_product_presentation_id": "a5b6c7d8-e9f0-4a1b-8c2d-3e4f5a6b7c83", "pricing_policy_id": "d3e4f5a6-b7c8-4d9e-8f0a-1b2c3d4e5f60", "name": "Especial 50%" }
  ],
  "warnings": [],
  "last_purchase_cost": null
}
```

Auditoría: la de la 81 (`CREATE_PRICE_LIST`, `CREATE_PRICING_POLICY`, `ASSIGN_PRICING_POLICY_PRESENTATION`), con las asignaciones partidas en eventos de hasta 100 presentaciones para que ninguno pase el tamaño máximo de un evento. Con `apply_last_purchase_cost`, en la misma transacción queda `SCHEDULE_AUTOMATIC_PRICE` sobre la política, en eventos de hasta 100 aplicaciones, con `scheduled_application_ids`, `origin: POLICY_ASSIGNMENT` y `requested_by`; así queda registrado aunque el worker aún no las procese. Después, cada precio deja el evento del worker (`APPLY_AUTOMATIC_PRICE` o `SKIP_AUTOMATIC_PRICE`) con la compra y la línea de donde salió el costo, los costos, el precio anterior y el nuevo, `origin: POLICY_ASSIGNMENT` y `requested_by` (el usuario que activó la bandera).

### 86. `POST /companies/{company_id}/bulk-adoption-jobs`

| | |
|---|---|
| Clasificación | `WRITE` · Adoptar todo el catálogo global en la empresa, en segundo plano |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/bulk-adoption-jobs` |
| Permiso | `perm:commercial-relationship:company_products:create` **y** `perm:commercial-relationship:company_product_presentations:create` |
| Alcance | Empresa, con membresía y la empresa `ACTIVE` |
| Cabeceras | `Authorization` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la sesión (`/me/operational-context`) |

**Sin cuerpo ni parámetros de consulta**: solo el token.

Efecto:

- Registra un proceso `PENDING` y responde enseguida `202` con el proceso y `Location: /api/v1/companies/{company_id}/bulk-adoption-jobs/{job_id}`.
- El servicio lo avanza por su cuenta: lee del catálogo global los productos `ACTIVE`, de a 100, con sus presentaciones `ACTIVE`, y los adopta en la empresa. Cada adopción es la misma de la adopción por presentaciones: código interno automático (código de barras principal de la presentación base o el consecutivo `P-000001`), nombre canónico, moneda `COP`, banderas por defecto, primer uso en Product Catalog y auditoría con el usuario que pidió el proceso.
- Lo que la empresa ya tenía sale como `already_adopted`: repetirlo no duplica nada.
- Si Product Catalog no responde, la página se reintenta; tras 5 fallos seguidos el proceso queda `FAILED`. Se puede pedir otro y sigue donde quedó.
- Si el servicio se reinicia a mitad del proceso, lo retoma desde la última página guardada.
- Solo puede haber un proceso `PENDING` o `RUNNING` por empresa.

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/bulk-adoption-jobs' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Ejemplo de respuesta `202` (`BulkAdoptionJobResponse`, el mismo resumen de la [87](#87-get-companiescompany_idbulk-adoption-jobsjob_id); valores ilustrativos):

```json
{
  "id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
  "status": "PENDING",
  "progress": "0 productos leídos",
  "products_read": 0,
  "totals": {
    "products": { "adopted": 0, "already_adopted": 0, "rejected": 0 },
    "presentations": { "adopted": 0, "already_adopted": 0, "rejected": 0 }
  }
}
```

Errores propios: `409 COMMERCIAL_RELATIONSHIP.BULK_ADOPTION_JOB_ACTIVE` si la empresa ya tiene un proceso en espera o en curso; el error trae `active_job_id` para consultarlo en la [87](#87-get-companiescompany_idbulk-adoption-jobsjob_id).

Auditoría: la de cada adopción individual (`ADOPT_COMPANY_PRODUCT` y `CREATE_COMPANY_PRODUCT_PRESENTATION`), con el usuario que pidió el proceso como autor.

### 87. `GET /companies/{company_id}/bulk-adoption-jobs/{job_id}`

| | |
|---|---|
| Clasificación | `READ` · Ver el avance de la adopción de todo el catálogo |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/bulk-adoption-jobs/{job_id}` |
| Permiso | `perm:commercial-relationship:company_products:read` |
| Alcance | Empresa, con membresía |
| Cabeceras | `Authorization` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la sesión (`/me/operational-context`) |
| `job_id` | ruta | UUID | Sí | `id` de la respuesta de la [86](#86-post-companiescompany_idbulk-adoption-jobs) (o `active_job_id` de su `409`) |

Ejemplo de solicitud (valores ilustrativos):

```bash
curl -sS 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/bulk-adoption-jobs/7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

La respuesta es un resumen: cuántos productos van de cuántos, los totales y, **solo si algo falló**, cuántos fallaron por motivo y los primeros 100 con su nombre y su motivo. Los campos vacíos no se envían.

Ejemplo de respuesta `200` en curso, con fallos (valores ilustrativos):

```json
{
  "id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
  "status": "RUNNING",
  "progress": "2700 de 15868 productos (17 %)",
  "products_read": 2700,
  "products_total": 15868,
  "totals": {
    "products": { "adopted": 343, "already_adopted": 0, "rejected": 2357 },
    "presentations": { "adopted": 621, "already_adopted": 0, "rejected": 3306 }
  },
  "rejected_by_reason": { "NOT_ELIGIBLE": 2357 },
  "rejected": [
    { "product": "ACETAMINOFEN 500 MG TABLETA", "global_product_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d", "reason": "NOT_ELIGIBLE" }
  ],
  "rejected_not_shown": 2356
}
```

| Campo | Significado |
|---|---|
| `status` | `PENDING` en espera (o esperando un reintento), `RUNNING` adoptando, `COMPLETED` terminó, `FAILED` se detuvo tras varios fallos seguidos |
| `progress` | Avance legible: productos leídos de los productos `ACTIVE` del catálogo |
| `products_read`, `products_total` | Los mismos números del avance (`products_total` sale desde la primera página) |
| `totals` | Productos y presentaciones `adopted`, `already_adopted` y `rejected` (las presentaciones de un producto rechazado cuentan como rechazadas) |
| `rejected_by_reason` | Solo si algo falló: cuántos por motivo, sin las presentaciones que fallaron solo porque su producto falló. `NOT_ELIGIBLE` = el producto global está incompleto (por ejemplo, sin categoría) |
| `rejected` | Solo si algo falló: los primeros 100, con `product` (nombre), `global_product_id`, `global_product_presentation_id` si falló una presentación y no su producto, y `reason` |
| `rejected_not_shown` | Cuántos fallos más hay fuera de `rejected` |
| `error` | Solo si hay un problema: por qué quedó `FAILED`, o el último fallo de Product Catalog mientras reintenta |

Errores propios: `404 COMMERCIAL_RELATIONSHIP.NOT_FOUND` si el proceso no existe o es de otra empresa.

### 88. `POST /companies/{company_id}/company-product-presentations/ensure`

| | |
|---|---|
| Clasificación | `WRITE` · Adoptar las presentaciones de una compra |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-product-presentations/ensure` |
| Permiso | `perm:commercial-relationship:company_product_presentations:ensure` y **identidad técnica**: solo la cuenta de servicio `purchase-service`; un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía: la llama Purchase después de validar el acceso del usuario a la empresa y la sucursal) |
| Cabeceras | `Authorization` (token `client_credentials` de Purchase), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la compra |

Cuerpo (`PresentationEnsureRequest`; rechaza campos adicionales): `global_product_presentation_ids` (de 1 a 100 UUID distintos, obligatorio: las presentaciones globales de las líneas de la compra) y `on_behalf_of` (string 1–255, opcional: el `sub` del usuario que compra, que queda como autor; sin él, la cuenta técnica). Un id repetido → `422`.

Efecto: Purchase la llama al crear un borrador o agregar una línea con `global_product_presentation_id`. Es la misma adopción de `bulk-adoptions` con valores automáticos (nombre = nombre canónico, moneda `COP`, banderas por defecto y código interno = código de barras principal de la presentación base o el consecutivo `P-000001`), con el primer uso en Product Catalog y la misma auditoría. Si la empresa aún no tiene el producto, lo adopta primero. Responde siempre `200` con un resultado por presentación, en el orden recibido:

- `EXISTING`: la empresa ya la tenía; no cambia nada (aunque esté inactiva: la compra la rechaza después);
- `ADOPTED`: se adoptó ahora; `product_adopted` dice si también se adoptó su producto;
- `REJECTED`: no se pudo adoptar; `reason` trae el motivo de la adopción masiva (`GLOBAL_NOT_FOUND`, `GLOBAL_INACTIVE`, `NOT_ELIGIBLE`, `PRODUCT_MISMATCH`, `COMPANY_PRODUCT_INACTIVE`, `DUPLICATE_INTERNAL_CODE`, `DUPLICATE_SKU`, `PRODUCT_REJECTED` o `DEPENDENCY_UNAVAILABLE`).

Es idempotente: repetirla no crea copias. Purchase usa lo adoptado ahora para deshacerlo si la compra no se guarda ([89](#89-post-companiescompany_idcompany-product-presentationsensureundo)). Errores: sin el permiso o sin identidad técnica → `403 FORBIDDEN`; Product Catalog sin responder a las lecturas iniciales → `503` sin adoptar nada. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Purchase):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-product-presentations/ensure' \
  -H "Authorization: Bearer $PURCHASE_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "global_product_presentation_ids": ["9b8a7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d"],
    "on_behalf_of": "3f2a9c1e-7b4d-4e8a-9c6f-1d2e3f4a5b6c"
  }'
```

Ejemplo de respuesta `200` (`PresentationEnsureResponse`; valores ilustrativos):

```json
{
  "items": [
    {
      "global_product_presentation_id": "9b8a7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
      "global_product_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
      "company_product_id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f",
      "company_product_presentation_id": "d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f7a",
      "outcome": "ADOPTED",
      "product_adopted": true,
      "reason": null
    }
  ]
}
```

### 89. `POST /companies/{company_id}/company-product-presentations/ensure:undo`

| | |
|---|---|
| Clasificación | `WRITE` · Deshacer lo adoptado para una compra fallida |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-product-presentations/ensure:undo` |
| Permiso | `perm:commercial-relationship:company_product_presentations:ensure` y **identidad técnica** (solo `purchase-service`); un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía, como la 88) |
| Cabeceras | `Authorization` (token `client_credentials` de Purchase), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la compra |

Cuerpo (`PresentationEnsureUndoRequest`; rechaza campos adicionales), con lo que devolvió la [88](#88-post-companiescompany_idcompany-product-presentationsensure): `company_product_presentation_ids` (hasta 100, las de `outcome` `ADOPTED`) y `company_product_ids` (hasta 100, los de `product_adopted` `true`).

Efecto (regla D29, todo o nada): Purchase la llama cuando la compra que pidió la 88 no se pudo guardar. Borra esas presentaciones y productos de la empresa y audita `DELETE_COMPANY_PRODUCT_PRESENTATION` y `DELETE_COMPANY_PRODUCT`. Lo que ya no existe no cuenta. El primer uso en Product Catalog no se revierte.

Responde `204` sin cuerpo. Errores: algo de lo adoptado ya tiene datos que dependen de él (un precio, un producto de proveedor, otra presentación del producto…) → `409 ENSURE_UNDO_NOT_ALLOWED` y no se borra nada; sin el permiso o sin identidad técnica → `403 FORBIDDEN`. En esos casos Purchase informa en su error que lo adoptado quedó guardado. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Purchase):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-product-presentations/ensure:undo' \
  -H "Authorization: Bearer $PURCHASE_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_presentation_ids": ["d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f7a"],
    "company_product_ids": ["c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f"]
  }'
```

Respuesta `204` sin cuerpo.

### 90. `POST /companies/{company_id}/company-product-presentations/default-pricing-policy:assign`

| | |
|---|---|
| Clasificación | `WRITE` · Meter lo que adoptó una compra en la política de la lista predeterminada |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-product-presentations/default-pricing-policy:assign` |
| Permiso | `perm:commercial-relationship:company_product_presentations:ensure` y **identidad técnica** (solo `purchase-service`); un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía, como la 88) |
| Cabeceras | `Authorization` (token `client_credentials` de Purchase), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la compra |

Cuerpo (`DefaultPolicyAssignRequest`; rechaza campos adicionales): `company_product_presentation_ids` (de 1 a 100, las de `outcome` `ADOPTED` de la [88](#88-post-companiescompany_idcompany-product-presentationsensure)) y `on_behalf_of` (opcional, el `sub` del usuario que compra; queda como autor).

Efecto: Purchase la llama **después de guardar** el borrador o la línea que adoptó presentaciones, y al confirmar con las presentaciones que no tienen política (si la confirmación falla después, lo deshace con la [91](#91-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyunassign)), para que la compra se pueda confirmar sin asignarlas a mano. Va después de guardar porque el historial de asignaciones a políticas no se borra (spec 021): si fuera antes, una compra fallida ya no podría deshacer lo adoptado con la [89](#89-post-companiescompany_idcompany-product-presentationsensureundo). Busca cada lista de la empresa `ACTIVE`, predeterminada (`is_default`) y vigente con **una sola** política `ACTIVE` y término vigente, y le asigna las presentaciones `ACTIVE` y vendibles que aún no están en una política de esa lista, con `ASSIGN_PRICING_POLICY_PRESENTATION` en Audit. Si la lista no tiene política o tiene varias, no elige ninguna. No cambia precios: el precio se calcula al recibir.

Responde siempre `200` con `items`: por cada presentación, en el orden recibido y sin repetidos, `company_product_presentation_id` y `pricing_policy_ids` (las políticas asignadas ahora; vacío si ya estaba, si no es vendible o si no hay política única). Si una asignación falla, se descarta y queda en el registro. Errores: sin el permiso o sin identidad técnica → `403 FORBIDDEN`; cuerpo inválido → `422`. Para Purchase es un complemento: si esta ruta no responde, la compra queda guardada igual con el aviso `PRICING_POLICY_NOT_CONFIGURED` en esas líneas. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Purchase):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-product-presentations/default-pricing-policy:assign' \
  -H "Authorization: Bearer $PURCHASE_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "company_product_presentation_ids": ["d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f7a"],
    "on_behalf_of": "6f1c2d3e-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
  }'
```

Respuesta `200`:

```json
{
  "items": [
    {
      "company_product_presentation_id": "d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f7a",
      "pricing_policy_ids": ["e5f6a7b8-c9d0-4e1f-8a2b-3c4d5e6f7a8b"]
    }
  ]
}
```

### 91. `POST /companies/{company_id}/company-product-presentations/default-pricing-policy:unassign`

| | |
|---|---|
| Clasificación | `WRITE` · Deshacer la asignación a la política predeterminada de una confirmación fallida |
| URL | `https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/{company_id}/company-product-presentations/default-pricing-policy:unassign` |
| Permiso | `perm:commercial-relationship:company_product_presentations:ensure` y **identidad técnica** (solo `purchase-service`); un usuario humano recibe `403` aunque tenga el rol |
| Alcance | Empresa (sin membresía, como la 88) |
| Cabeceras | `Authorization` (token `client_credentials` de Purchase), `Content-Type: application/json` |

| Nombre | Dónde | Tipo | Obligatorio | Cómo obtenerlo |
|---|---|---|---|---|
| `company_id` | ruta | UUID | Sí | La empresa de la compra |

Cuerpo (`DefaultPolicyUnassignRequest`; rechaza campos adicionales): `items` (de 1 a 100), cada uno con `company_product_presentation_id` y `pricing_policy_id`, los pares que devolvió la [90](#90-post-companiescompany_idcompany-product-presentationsdefault-pricing-policyassign).

Efecto (regla D29, todo o nada): Purchase la llama cuando la confirmación que asignó con la 90 falla después. Cierra la vigencia de cada asignación (el historial de la spec 021 no se borra) con `UNASSIGN_PRICING_POLICY_PRESENTATION` en Audit; la presentación vuelve a quedar sin política. Lo que ya no está asignado, una política inactiva o de otra empresa no cuentan. No cambia precios.

Responde `204` sin cuerpo. Errores: sin el permiso o sin identidad técnica → `403 FORBIDDEN`; cuerpo inválido → `422`. El frontend no la llama.

Ejemplo de solicitud (valores ilustrativos; la envía Purchase):

```bash
curl -sS -X POST 'https://sio-commercial-relationship-dev.onrender.com/api/v1/companies/550e8400-e29b-41d4-a716-446655440000/company-product-presentations/default-pricing-policy:unassign' \
  -H "Authorization: Bearer $PURCHASE_SERVICE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "items": [
      {
        "company_product_presentation_id": "d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f7a",
        "pricing_policy_id": "e5f6a7b8-c9d0-4e1f-8a2b-3c4d5e6f7a8b"
      }
    ]
  }'
```

Respuesta `204` sin cuerpo.

## Errores frecuentes

| Respuesta | Causa | Qué hacer |
|---|---|---|
| `404 COMMERCIAL_RELATIONSHIP.NOT_FOUND` | Sin membresía, recurso de otra empresa o inexistente | Revisar `company_id` en `/me/operational-context` |
| `403 …OPERATIONAL_ACCESS_DENIED` / `PARTY_IDENTITY_ACCESS_DENIED` | Un proveedor respondió `403` | Revisar permisos de lectura de Operational Context y Party Identity |
| `409 …DUPLICATE_INTERNAL_CODE` / `DUPLICATE_SKU` / `DUPLICATE_ADOPTION` / `DUPLICATE_CUSTOMER` / `DUPLICATE_SUPPLIER` | Unicidad | Buscar el registro existente |
| `422 …GLOBAL_PRODUCT_NOT_ELIGIBLE` | El producto global no está completo para adoptarse | Revisar `completeness` en Product Catalog |
| `422 …PRESENTATION_OF_OTHER_PRODUCT` | Presentación que no pertenece al producto indicado | Listar presentaciones con `company_product_id` |
| `409 …PRICE_PERIOD_OVERLAP` | Dos precios vigentes a la vez en la misma lista y presentación | Usar `change-price` o ajustar vigencias |
| `422 …PRICE_IN_EFFECT_NOT_MODIFIABLE` | Intento de editar el valor de un precio vigente | Usar `change-price` |
| `409 …PRESENTATION_ALREADY_IN_POLICY` | La presentación ya está en otra política de la lista | Retirarla primero |
| `422 …MARKUP_PERCENTAGE_OUT_OF_RANGE` / `TAX_PERCENTAGE_OUT_OF_RANGE` | Porcentaje fuera de 0–1000 / 0–100 | Corregir |
| `409 …VERSION_CONFLICT` / `INVALID_STATUS_TRANSITION` | Concurrencia o estado | Recargar |
| `409 …ENSURE_UNDO_NOT_ALLOWED` | Al deshacer una compra fallida, el proveedor recién asociado ya tiene productos o condiciones de pago, o lo adoptado para la compra ya tiene datos | Revisarlo a mano; no se borró |
| `409 …BULK_ADOPTION_JOB_ACTIVE` | La empresa ya tiene una adopción de todo el catálogo en espera o en curso | Consultar `active_job_id` en la 87 |
| `503` con `dependency` | Operational Context, Product Catalog, Party Identity o Payment Reference caídos | Reintentar |

## Dependencias

| Servicio | Uso |
|---|---|
| Operational Context | Membresía (`operational-access`, token del usuario); datos de empresa para el resumen |
| Product Catalog | Productos y presentaciones globales (existencia, elegibilidad, unidad base); registro del primer uso (cuenta técnica) |
| Party Identity | Identidades de clientes, proveedores y contactos (token del usuario); razón social en el resumen |
| Payment Reference | Tipos de condición de pago (cuenta técnica) |
| Purchase | Envía las solicitudes de actualización automática de precio tras cada recepción |
| Sales, Product Inventory Query, Inventory, Purchase, Business Reporting | Consumidores de productos, presentaciones, clientes, proveedores y precios |
| Audit | Eventos de auditoría |

## Cobertura

| Verificación | Resultado |
|---|---|
| Operaciones en el OpenAPI desplegado | 76 (las fichas 77–91 se agregaron después; de la 88 a la 91 llegan con el próximo despliegue) |
| Operaciones documentadas | 91 (las 76 anteriores más las fichas 77–91: candidatos, `ensure` de proveedor, cliente y política, proveedor con su organización, los dos `ensure:undo`, la política para todas las presentaciones, la adopción de todo el catálogo con su avance y la adopción desde la compra con su deshacer y su política predeterminada) |
| Permisos contrastados con el código | Sí (`api/company_products.py`, `company_product_taxes.py`, `company_customers.py`, `company_suppliers.py`, `company_summaries.py`, `company_product_presentations.py`, `supplier_products.py`, `supplier_payment_conditions.py`, `price_lists.py`, `price_list_items.py`, `applicable_prices.py`, `pricing_policies.py`, `automatic_prices.py`, `company_scope.py`) |
| Esquemas contrastados | Sí (OpenAPI desplegado; `api/errors.py`; docstrings de `application/*_service.py`; `domain/pricing_policy.py`, `domain/purchase_tax.py`) |
| Verificado | Las listas aplican `status=ACTIVE` por defecto; una segunda lista predeterminada en la misma moneda reemplaza a la anterior; `origin: MANUAL` en precios manuales; hasta 1000 presentaciones por cambio de política (100 al crearla) |
