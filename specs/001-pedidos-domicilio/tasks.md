---
description: "Task list for Pedidos a domicilio DroPharma"
---

# Tasks: Pedidos a domicilio DroPharma

**Input**: Design documents from `/specs/001-pedidos-domicilio/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md),
[data-model.md](./data-model.md), [contracts/interface-contracts.md](./contracts/interface-contracts.md),
[quickstart.md](./quickstart.md)

**Tests**: Incluidas porque la especificación y la constitución exigen pruebas por funcionalidad. Las
pruebas de cada historia se escriben antes de su implementación y deben fallar primero.

**Organización**: fases por historia de usuario para permitir implementación y prueba
independientes. Cada tarea de implementación se ejecuta solo después de resolver las decisiones que
la bloquean.

> **Nota de rutas**: el repositorio no tiene stack de aplicación (TDR-01). Las rutas indican la
> ubicación lógica definida en [plan.md](./plan.md); la extensión y el archivo concreto (`<ext>`) se
> fijan en T015/T020 con el stack aprobado. No se debe iniciar ninguna tarea de implementación
> (T015 en adelante) hasta que T001-T014 estén aprobadas y registradas.
>
> **Regla de decisiones**: si una decisión pendiente no se aprueba, se conserva el comportamiento
> vigente documentado en [spec.md](./spec.md) y [research.md](./research.md). No se implementan
> reglas supuestas.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: historia de usuario a la que pertenece (US1, US2, US3, US4)
- Cada tarea incluye la ruta o el artefacto exacto que modifica

## Path Conventions

- Aplicación: `src/`, pruebas: `tests/` en la raíz del repositorio
- Estructura por funcionalidad: `src/features/{catalogo,carrito,pedidos,administracion}`
- Superficies: `src/app/cliente/` y `src/app/admin/`
- Compartido: `src/shared/`, infraestructura: `src/infrastructure/`

## Phase 1: Setup (Decision Gates & Project Initialization)

**Purpose**: Resolver las decisiones bloqueantes y preparar el proyecto con el stack aprobado.

**⚠️ CRITICAL**: T001-T014 son compuertas de decisión. Ninguna tarea de código (T015 en adelante)
puede iniciar hasta que estén aprobadas y registradas.

- [ ] T001 Resolver TDR-01: evaluar los candidatos de [research.md](./research.md) contra los criterios del equipo y registrar lenguaje, framework, dependencias y herramientas de prueba aprobadas en `research.md` y `plan.md`.
- [ ] T002 Resolver TDR-02: seleccionar motor de base de datos y estrategia de migraciones; actualizar `data-model.md` y `plan.md` con la decisión aprobada.
- [ ] T003 Resolver TDR-03: definir si el despliegue es full-stack o frontend/backend separado y el transporte; registrar el binding en `contracts/interface-contracts.md`.
- [ ] T004 Resolver TDR-04: definir el mecanismo de autenticación y sesión del administrador, incluido el hash de contraseña y la expiración; registrar en `plan.md`.
- [ ] T005 Resolver TDR-05: confirmar volumen esperado de usuarios, pedidos y catálogo; actualizar los objetivos de rendimiento y carga en `plan.md`.
- [ ] T006 Resolver TDR-06: definir almacenamiento y entrega de imágenes de producto; actualizar `contracts/interface-contracts.md` y `plan.md`.
- [ ] T007 Resolver TDR-07: definir búsqueda sin tildes e índices para el motor elegido; actualizar `research.md` y `plan.md`.
- [ ] T008 Resolver TDR-08: obtener los mockups finales y guardarlos como referencia visual en `docs/mockups/`; registrar su ubicación en `plan.md`.
- [ ] T009 Resolver TDR-09: definir hosting, HTTPS y estrategia de despliegue; registrar en `plan.md`.
- [ ] T010 Aprobar D-02/PF-02 (costo de envío y total) o confirmar que permanecen pendientes; actualizar `spec.md`, `data-model.md` y `contracts/interface-contracts.md`.
- [ ] T011 Aprobar D-07/PF-03 (catálogo de estados y transiciones) o confirmar que la actualización permanece deshabilitada; actualizar `spec.md` y `data-model.md`.
- [ ] T012 Aprobar D-16/PF-01 (aplicación del descuento al precio) o confirmar que el descuento solo filtra; actualizar `spec.md` y `research.md`.
- [ ] T013 Aprobar D-17/PF-05 (requisitos fiscales de la factura) o confirmar que se imprime un resumen; actualizar `spec.md` y `contracts/interface-contracts.md`.
- [ ] T014 Confirmar D-04, D-12, D-14, D-15, PF-07 y PF-08 y registrar cualquier cambio en `spec.md` y `plan.md`; si no se confirman, mantener el comportamiento vigente.
- [ ] T015 Inicializar el proyecto con el stack aprobado: crear el manifiesto de dependencias y scripts base en `./` (archivo concreto según TDR-01).
- [ ] T016 [P] Crear la estructura de carpetas de `plan.md` en `src/app/`, `src/features/`, `src/shared/`, `src/infrastructure/` y `tests/`.
- [ ] T017 [P] Configurar linting, formateo y configuración de editor en `./` (archivos de configuración raíz).
- [ ] T018 [P] Configurar los ejecutores de pruebas unitarias, de integración, de contrato y E2E en `./` (configuración de pruebas y scripts del manifiesto).
- [ ] T019 [P] Configurar variables de entorno, secretos de desarrollo y línea base de HTTPS en `./` (configuración raíz y de entorno).
- [ ] T020 Documentar en `README.md` y `docs/decisions.md` el stack aprobado, comandos de instalación/ejecución/pruebas y las decisiones TDR/PF/D aprobadas.

**Checkpoint**: decisiones registradas y proyecto inicializado. Las historias pueden comenzar tras la fase fundacional.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Infraestructura compartida que MUST existir antes de implementar cualquier historia.

**⚠️ CRITICAL**: Ninguna historia puede iniciar hasta completar esta fase.

- [ ] T021 [P] Escribir pruebas unitarias de dinero en `tests/unit/shared/money.<ext>` para aritmética entera, subtotal, valor de productos y total con/sin costo de envío.
- [ ] T022 [P] Escribir pruebas unitarias de validación compartida en `tests/unit/shared/validation.<ext>` para `Cliente.telefono`, `Pedido.observaciones`, `PedidoItem.cantidad` y `Producto.precio` según `data-model.md`.
- [ ] T023 [P] Implementar el módulo único de dinero en `src/shared/dinero/index.<ext>` con `calcularSubtotal`, `calcularValorProductos` y `calcularTotal`; no usar punto flotante.
- [ ] T024 [P] Implementar el módulo de validación compartida en `src/shared/validacion/index.<ext>` para texto obligatorio, `Cliente.telefono`, `Pedido.observaciones` y `PedidoItem.cantidad`, citando `data-model.md`.
- [ ] T025 [P] Implementar el sobre de errores, códigos y mensajes en español en `src/shared/errores/index.<ext>`.
- [ ] T026 [P] Implementar componentes base de formulario en `src/shared/ui/forms/` (`Button`, `Input`, `FieldError`).
- [ ] T027 [P] Implementar componentes de estado en `src/shared/ui/states/` (`EmptyState`, `LoadingState`, `ErrorState`, `ConfirmDialog`).
- [ ] T028 Implementar el layout y shell responsivo con textos en español en `src/app/layout.<ext>`, usando T026 y T027.
- [ ] T029 [P] Configurar conexión de persistencia y ejecutor de migraciones en `src/infrastructure/persistencia/` según TDR-02.
- [ ] T030 [P] Implementar logger con redacción de datos personales en `src/infrastructure/observabilidad/logger.<ext>`.
- [ ] T031 Implementar el guard de rol administrador en `src/shared/acceso/require-admin.<ext>`, verificando el rol en el servidor (TDR-04).
- [ ] T032 [P] Escribir la prueba de integración del guard administrativo en `tests/integration/access/admin-guard.<ext>`.
- [ ] T033 [P] Implementar el esqueleto de routing/transporte y el mapeo de errores en `src/infrastructure/transporte/router.<ext>` según TDR-03.
- [ ] T034 [P] Crear el fixture determinista del catálogo en `tests/fixtures/catalog-seed.<ext>` con categorías, marcas, formas, descuentos y productos disponibles/no disponibles.
- [ ] T035 [P] Configurar reinicio de base de datos y carga de fixtures en `tests/fixtures/setup.<ext>`.
- [ ] T036 Implementar el manejo global de errores y estados de carga en `src/shared/errores/error-boundary.<ext>`, integrado con el layout.

**Checkpoint**: fundación lista. US1 puede comenzar.

---

## Phase 3: User Story 1 - Catálogo y búsqueda (Priority: P1) 🎯 MVP

**Goal**: El cliente consulta productos disponibles en tarjetas, busca por nombre/marca, navega por
categorías y combina filtros.

**Independent Test**: Con el catálogo de prueba cargado, abrir el catálogo, buscar por nombre y
marca, filtrar por categoría, precio, descuento, marca y forma farmacéutica, y verificar tarjetas y
resultados. [VS-01 a VS-04](./quickstart.md)

### Tests for User Story 1

- [ ] T037 [P] [US1] Escribir pruebas de contrato para listar productos y opciones de filtro en `tests/contract/catalog.<ext>` según [interface-contracts.md](./contracts/interface-contracts.md).
- [ ] T038 [P] [US1] Escribir pruebas de integración de filtros combinados, rango inválido y sin resultados en `tests/integration/catalog-filters.<ext>`.
- [ ] T039 [P] [US1] Escribir pruebas unitarias de normalización de búsqueda sin tildes/mayúsculas en `tests/unit/catalog/search.<ext>`.

### Implementation for User Story 1

- [ ] T040 [US1] Crear los modelos, esquema y migraciones de `Categoria` y `Producto` en `src/features/catalogo/domain/{categoria,producto}.<ext>` y `src/features/catalogo/infrastructure/schema.<ext>`, aplicando las restricciones de `data-model.md` para `Categoria.id`, `Categoria.nombre`, `Categoria.creado_en`, `Categoria.actualizado_en`, `Producto.id`, `Producto.nombre`, `Producto.marca`, `Producto.categoria_id`, `Producto.forma_farmaceutica`, `Producto.precio`, `Producto.descuento_porcentaje`, `Producto.imagen_ref`, `Producto.disponible`, `Producto.creado_en` y `Producto.actualizado_en`.
- [ ] T041 [P] [US1] Implementar el repositorio de consulta del catálogo en `src/features/catalogo/infrastructure/product-repository.<ext>` con filtros combinables y solo productos disponibles.
- [ ] T042 [P] [US1] Implementar los casos de uso de búsqueda y filtros en `src/features/catalogo/application/search-products.<ext>`, validando `Producto.precio` y `Producto.descuento_porcentaje` según `data-model.md`.
- [ ] T043 [P] [US1] Implementar el puerto de disponibilidad y su adaptador actual en `src/features/catalogo/application/disponibilidad-port.<ext>` y `src/features/catalogo/infrastructure/product-availability.<ext>`, sin inventar reglas de sede ni inventario (TDR/extensión futura).
- [ ] T044 [P] [US1] Implementar `ProductCard` con imagen, nombre, precio y marcador de posición en `src/features/catalogo/ui/product-card.<ext>`.
- [ ] T045 [P] [US1] Implementar `SearchBar`, `CategoryNav` y `FilterPanel` en `src/features/catalogo/ui/` con etiquetas y mensajes en español.
- [ ] T046 [US1] Implementar el caso de uso de opciones de filtro en `src/features/catalogo/application/filter-options.<ext>` a partir de productos disponibles.
- [ ] T047 [US1] Componer la página del catálogo en `src/app/cliente/catalogo/page.<ext>` integrando T041-T046.
- [ ] T048 [US1] Agregar estados de carga, sin resultados, error con reintento y limpiar criterios en `src/app/cliente/catalogo/page.<ext>`.
- [ ] T049 [US1] Verificar el diseño responsivo del catálogo en los tamaños aprobados (TDR-08) y corregir desbordes o textos truncados en `src/features/catalogo/ui/` y `src/app/cliente/catalogo/page.<ext>`.
- [ ] T050 [US1] Ejecutar las pruebas de US1 en `tests/unit/catalog/`, `tests/integration/catalog-filters.<ext>` y `tests/contract/catalog.<ext>`, registrar resultados y confirmar que el catálogo funciona de forma independiente.

**Checkpoint**: US1 completamente funcional y verificable. Es el MVP.

---

## Phase 4: User Story 2 - Carrito y envío de pedido (Priority: P2)

**Goal**: El cliente agrega productos, revisa cantidades y precios, registra datos de entrega y envía
un pedido válido y sin duplicados.

**Independent Test**: Agregar, modificar y eliminar productos; completar datos de entrega; enviar;
verificar confirmación, cálculos, bloqueo de datos inválidos e idempotencia. [VS-05 a VS-09](./quickstart.md)

**Dependencia**: requiere US1 (modelo y datos de `Producto`).

### Tests for User Story 2

- [ ] T051 [P] [US2] Escribir pruebas de contrato de creación de pedido, idempotencia y conflictos en `tests/contract/orders-create.<ext>`.
- [ ] T052 [P] [US2] Escribir pruebas unitarias de carrito, cantidades y cálculo de pedido en `tests/unit/orders/cart.<ext>`.
- [ ] T053 [P] [US2] Escribir pruebas de integración de creación transaccional, idempotencia y revalidación de precio/disponibilidad en `tests/integration/orders-create.<ext>`.

### Implementation for User Story 2

- [ ] T054 [US2] Crear el modelo, esquema y migración de `Cliente` en `src/features/pedidos/domain/cliente.<ext>` y `src/features/pedidos/infrastructure/schema.<ext>`, aplicando `data-model.md` para `Cliente.id`, `Cliente.nombre`, `Cliente.telefono` y `Cliente.creado_en`.
- [ ] T055 [US2] Crear el modelo, esquema y migración de `Pedido` en `src/features/pedidos/domain/pedido.<ext>` y `src/features/pedidos/infrastructure/schema.<ext>`, aplicando `data-model.md` para `Pedido.id`, `Pedido.numero`, `Pedido.cliente_id`, `Pedido.nombre_contacto`, `Pedido.telefono_contacto`, `Pedido.direccion_entrega`, `Pedido.ciudad`, `Pedido.barrio`, `Pedido.observaciones`, `Pedido.fecha_hora`, `Pedido.estado_codigo`, `Pedido.valor_productos`, `Pedido.costo_envio`, `Pedido.total`, `Pedido.moneda`, `Pedido.idempotency_key` y `Pedido.version`.
- [ ] T056 [US2] Crear el modelo, esquema y migración de `PedidoItem` en `src/features/pedidos/domain/pedido-item.<ext>` y `src/features/pedidos/infrastructure/schema.<ext>`, aplicando `data-model.md` para `PedidoItem.id`, `PedidoItem.pedido_id`, `PedidoItem.producto_id`, `PedidoItem.nombre_producto`, `PedidoItem.precio_unitario`, `PedidoItem.cantidad`, `PedidoItem.subtotal` y `PedidoItem.descuento_porcentaje`, incluida la unicidad `(pedido_id, producto_id)`.
- [ ] T057 [P] [US2] Implementar el estado y casos de uso del carrito en `src/features/carrito/application/cart.<ext>` (agregar, incrementar, cambiar cantidad, eliminar y vaciar).
- [ ] T058 [P] [US2] Implementar los componentes del carrito en `src/features/carrito/ui/` (`CartLine`, `CartSummary`) con textos en español.
- [ ] T059 [US2] Implementar el cálculo autoritativo del pedido en `src/features/pedidos/domain/pricing.<ext>` usando `src/shared/dinero/`, con costo de envío y total nulos mientras D-02/PF-02 no estén aprobados.
- [ ] T060 [P] [US2] Implementar la validación de datos de entrega en `src/features/pedidos/application/validate-delivery.<ext>` para `Pedido.nombre_contacto`, `Pedido.telefono_contacto`, `Pedido.direccion_entrega`, `Pedido.ciudad`, `Pedido.barrio` y `Pedido.observaciones` según `data-model.md`.
- [ ] T061 [P] [US2] Implementar el repositorio de pedidos en `src/features/pedidos/infrastructure/order-repository.<ext>` con creación transaccional y consulta por número/id.
- [ ] T062 [US2] Implementar el caso de uso idempotente de creación de pedido en `src/features/pedidos/application/create-order.<ext>`: revalidar disponibilidad, recargar precios, calcular, persistir y devolver el pedido existente ante reintento.
- [ ] T063 [P] [US2] Implementar el formulario de entrega en `src/features/pedidos/ui/delivery-form.<ext>` con campos obligatorios, errores por campo y textos en español.
- [ ] T064 [P] [US2] Implementar el resumen del pedido y la confirmación en `src/features/pedidos/ui/order-summary.<ext>` con subtotales, valor de productos y valores pendientes visibles.
- [ ] T065 [US2] Componer las páginas de carrito, checkout y confirmación en `src/app/cliente/{carrito,checkout,confirmacion}/page.<ext>`.
- [ ] T066 [US2] Implementar el flujo de conflicto por precio cambiado o producto no disponible en `src/features/pedidos/application/order-conflicts.<ext>` y su presentación en checkout.
- [ ] T067 [US2] Agregar estados de carrito vacío, envío en curso, botón deshabilitado, error de red y errores de validación en `src/app/cliente/carrito/page.<ext>` y `src/app/cliente/checkout/page.<ext>`.
- [ ] T068 [US2] Auditar que el checkout no solicite pago, registro obligatorio, cobertura ni datos personales innecesarios; corregir cualquier desviación en `src/features/pedidos/ui/`.
- [ ] T069 [US2] Ejecutar las pruebas de US2 en `tests/unit/orders/cart.<ext>`, `tests/integration/orders-create.<ext>` y `tests/contract/orders-create.<ext>`, verificar SC-005/SC-006 y registrar resultados.

**Checkpoint**: US1 y US2 funcionan de forma independiente y el pedido se crea de forma autoritativa.

---

## Phase 5: User Story 3 - Recepción y detalle administrativo (Priority: P3)

**Goal**: El administrador recibe pedidos, los lista y consulta el detalle completo con valores,
observaciones y estado pendiente de definición.

**Independent Test**: Enviar un pedido como cliente y, como administrador, localizarlo, abrir el
detalle y verificar todos los datos y el control de acceso. [VS-10, VS-11](./quickstart.md)

**Dependencia**: requiere US2 (pedidos existentes).

### Tests for User Story 3

- [ ] T070 [P] [US3] Escribir pruebas de contrato de lista y detalle administrativo en `tests/contract/admin-orders.<ext>`.
- [ ] T071 [P] [US3] Escribir pruebas de integración de lista, detalle, pedido inexistente y rol denegado en `tests/integration/admin-orders.<ext>`.

### Implementation for User Story 3

- [ ] T072 [US3] Implementar las consultas administrativas en `src/features/administracion/infrastructure/order-queries.<ext>` con orden por fecha descendente y paginación.
- [ ] T073 [P] [US3] Implementar el caso de uso de lista de pedidos en `src/features/administracion/application/list-orders.<ext>` con guard de rol.
- [ ] T074 [P] [US3] Implementar el caso de uso de detalle de pedido en `src/features/administracion/application/get-order.<ext>`, incluyendo datos del cliente, líneas y valores nulos pendientes.
- [ ] T075 [P] [US3] Implementar `OrderList` en `src/features/administracion/ui/order-list.<ext>` con número, fecha, cliente, estado y valor de productos.
- [ ] T076 [P] [US3] Implementar `OrderDetail` en `src/features/administracion/ui/order-detail.<ext>` con datos de cliente, entrega, artículos, subtotales, observaciones y estado.
- [ ] T077 [US3] Componer las páginas de lista y detalle en `src/app/admin/pedidos/` y conectar T072-T076.
- [ ] T078 [US3] Implementar estados de carga, lista vacía, pedido no encontrado, acceso denegado y error con reintento en `src/app/admin/pedidos/`.
- [ ] T079 [US3] Verificar que solo el administrador recibe datos personales y que logs/errores no exponen PII; corregir en `src/features/administracion/` y `src/infrastructure/observabilidad/`.
- [ ] T080 [US3] Ejecutar las pruebas de US3 en `tests/integration/admin-orders.<ext>` y `tests/contract/admin-orders.<ext>`, y registrar resultados de lista, detalle y control de acceso.

**Checkpoint**: US3 completa; el administrador puede recibir y consultar pedidos.

---

## Phase 6: User Story 4 - Estado, contacto e impresión (Priority: P4)

**Goal**: El administrador consulta y actualiza el estado solo con reglas aprobadas, contacta al
cliente e imprime el resumen del pedido.

**Independent Test**: Con un pedido recibido, verificar la actualización deshabilitada sin D-07, el
contacto con el teléfono registrado y la impresión con valores disponibles/pendientes. [VS-12, VS-13](./quickstart.md)

**Dependencia**: requiere US3; la actualización de estado requiere D-07/PF-03 aprobada. Contacto e
impresión no dependen de D-07.

### Tests for User Story 4

- [ ] T081 [P] [US4] Escribir pruebas de contrato de estado deshabilitado y factura imprimible en `tests/contract/admin-actions.<ext>`.
- [ ] T082 [P] [US4] Escribir pruebas de integración de contacto, impresión y rechazo de estado sin reglas en `tests/integration/admin-actions.<ext>`.
- [ ] T083 [P] [US4] Escribir pruebas unitarias de la política de estados deshabilitada y de las transiciones futuras en `tests/unit/orders/status-policy.<ext>`.

### Implementation for User Story 4

- [ ] T084 [US4] Implementar el puerto de política de estados y el adaptador deshabilitado en `src/features/administracion/application/status-policy.<ext>`, sin definir estados ni transiciones.
- [ ] T085 [US4] Implementar el caso de uso de actualización de estado en `src/features/administracion/application/update-status.<ext>`, que responde "no configurado" hasta aprobar D-07 y, si se aprueba, valida transición, actualiza `Pedido.estado_codigo` e incrementa `Pedido.version`.
- [ ] T086 [US4] Implementar el caso de uso de factura imprimible en `src/features/administracion/application/get-invoice.<ext>` con los datos de pedido, cliente, artículos y resumen, incluyendo valores pendientes.
- [ ] T087 [P] [US4] Implementar `StatusBadge` y la explicación de estado pendiente/deshabilitado en `src/features/administracion/ui/status-badge.<ext>`.
- [ ] T088 [P] [US4] Implementar la acción de contacto en `src/features/administracion/ui/contact-action.<ext>` usando `Pedido.telefono_contacto` sin integraciones externas.
- [ ] T089 [US4] Implementar la vista imprimible en `src/features/administracion/ui/printable-invoice.<ext>` con etiqueta "Resumen de pedido" mientras D-17/PF-05 no esté aprobado.
- [ ] T090 [US4] Componer las acciones administrativas y la ruta de impresión en `src/app/admin/pedidos/` integrando T084-T089.
- [ ] T091 [US4] Implementar la activación condicional de la actualización de estado en `src/features/administracion/application/status-config.<ext>`: solo con D-07 aprobado; en caso contrario, mantener la acción deshabilitada y explicada.
- [ ] T092 [US4] Ejecutar las pruebas de US4 en `tests/integration/admin-actions.<ext>`, `tests/contract/admin-actions.<ext>` y `tests/unit/orders/status-policy.<ext>`, y registrar resultados de estado, contacto e impresión.

**Checkpoint**: las cuatro historias están completas y probadas individualmente.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Verificación transversal de privacidad, accesibilidad, rendimiento, documentación y
cumplimiento de la constitución.

- [ ] T093 [P] Escribir y ejecutar la prueba de privacidad de logs/errores sin PII en `tests/integration/privacy/no-pii.<ext>`.
- [ ] T094 [P] Escribir el E2E del flujo cliente completo (catálogo, carrito, checkout, confirmación) en `tests/e2e/customer-order.<ext>`.
- [ ] T095 [P] Escribir el E2E del flujo administrador (lista, detalle, contacto, impresión, estado deshabilitado) en `tests/e2e/admin-orders.<ext>`.
- [ ] T096 [P] Escribir la prueba de responsividad y accesibilidad en `tests/e2e/responsive-accessibility.<ext>` para los tamaños aprobados.
- [ ] T097 [P] Auditar textos visibles en español y ausencia de jerga en `tests/e2e/spanish-ui.<ext>`.
- [ ] T098 Ejecutar los escenarios VS-01 a VS-14 de [quickstart.md](./quickstart.md) y registrar los resultados en `specs/001-pedidos-domicilio/quickstart.md`.
- [ ] T099 [P] Validar rendimiento de catálogo, creación de pedido y lista administrativa contra SC-003 y los objetivos de `plan.md`; documentar en `docs/performance.md`.
- [ ] T100 [P] Actualizar `README.md` y `docs/architecture.md` con arquitectura, módulos, contratos, decisiones y comandos.
- [ ] T101 Revisar cumplimiento de la constitución: alcance, roles, validaciones, cálculos, privacidad, español, pruebas y límites; corregir desviaciones en `src/` y `tests/`.
- [ ] T102 Limpiar duplicación, código muerto y advertencias; ejecutar la suite completa y registrar el resultado final en `README.md`.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup / decisiones)**: T001-T014 son compuertas; T015-T020 dependen de las decisiones técnicas y de producto.
- **Phase 2 (Foundational)**: depende de T015-T020 y bloquea todas las historias.
- **Phase 3 (US1)**: depende de Phase 2; es el MVP.
- **Phase 4 (US2)**: depende de Phase 2 y de US1 (modelo/datos de producto).
- **Phase 5 (US3)**: depende de Phase 2 y de US2 (pedidos existentes).
- **Phase 6 (US4)**: depende de US3; la actualización de estado depende de T011 (D-07).
- **Phase 7 (Polish)**: depende de todas las historias.

### Critical Decision Gates

- T001 (stack) bloquea T015-T020 y toda implementación.
- T002 (base de datos) bloquea T029 y T040-T056.
- T003 (topología/transporte) bloquea T033 y los contratos ejecutables.
- T004 (autenticación) bloquea T031 y todas las tareas administrativas.
- T008 (mockups) bloquea la validación visual de T049, T075, T076 y T089.
- T010 (domicilio/total) bloquea T059 y la visualización de totales.
- T011 (estados) bloquea T084-T085 y T091; sin aprobación, la acción permanece deshabilitada.
- T012 (descuento) bloquea cualquier cálculo de descuento en T040/T042/T059.
- T013 (factura fiscal) bloquea la etiqueta y alcance de T089.

### User Story Dependencies

- **US1 (P1)**: sin dependencia de otras historias; requiere Phase 2.
- **US2 (P2)**: requiere US1 para productos; no requiere US3.
- **US3 (P3)**: requiere US2 para pedidos; no requiere US4.
- **US4 (P4)**: requiere US3; contacto e impresión pueden probarse con estado deshabilitado.

### Within Each User Story

- Las pruebas se escriben antes y deben fallar antes de implementar.
- Modelos/esquema antes de repositorios.
- Repositorios antes de casos de uso.
- Casos de uso antes de componer páginas.
- Componentes de UI antes de la página que los integra.
- La historia termina con su suite de pruebas y un checkpoint verificable.

### Parallel Opportunities

- T016-T019 pueden ejecutarse en paralelo después de T015.
- T021-T022, T023-T024, T025-T027, T029-T030, T032-T035 pueden ejecutarse en paralelo dentro de Phase 2.
- T037-T039 pueden ejecutarse en paralelo (pruebas de US1).
- T041-T045 pueden ejecutarse en paralelo después de T040.
- T051-T053 pueden ejecutarse en paralelo (pruebas de US2).
- T057-T058, T060-T061, T063-T064 pueden ejecutarse en paralelo según sus dependencias.
- T070-T071 pueden ejecutarse en paralelo (pruebas de US3).
- T073-T076 pueden ejecutarse en paralelo después de T072.
- T081-T083 pueden ejecutarse en paralelo (pruebas de US4).
- T087-T088 pueden ejecutarse en paralelo.
- T093-T097 y T099-T100 pueden ejecutarse en paralelo al finalizar las historias.

---

## Parallel Example: User Story 1

```text
# Pruebas en paralelo:
Task: "Escribir pruebas de contrato del catálogo en tests/contract/catalog.<ext>"
Task: "Escribir pruebas de integración de filtros en tests/integration/catalog-filters.<ext>"
Task: "Escribir pruebas unitarias de búsqueda en tests/unit/catalog/search.<ext>"

# Implementación en paralelo después de T040:
Task: "Implementar repositorio del catálogo en src/features/catalogo/infrastructure/product-repository.<ext>"
Task: "Implementar casos de uso de búsqueda en src/features/catalogo/application/search-products.<ext>"
Task: "Implementar ProductCard en src/features/catalogo/ui/product-card.<ext>"
Task: "Implementar SearchBar, CategoryNav y FilterPanel en src/features/catalogo/ui/"
```

## Parallel Example: User Story 2

```text
Task: "Implementar carrito en src/features/carrito/application/cart.<ext>"
Task: "Implementar componentes del carrito en src/features/carrito/ui/"
Task: "Implementar validación de entrega en src/features/pedidos/application/validate-delivery.<ext>"
Task: "Implementar repositorio de pedidos en src/features/pedidos/infrastructure/order-repository.<ext>"
```

## Parallel Example: User Story 3

```text
Task: "Implementar lista de pedidos en src/features/administracion/application/list-orders.<ext>"
Task: "Implementar detalle de pedido en src/features/administracion/application/get-order.<ext>"
Task: "Implementar OrderList en src/features/administracion/ui/order-list.<ext>"
Task: "Implementar OrderDetail en src/features/administracion/ui/order-detail.<ext>"
```

## Parallel Example: User Story 4

```text
Task: "Implementar StatusBadge en src/features/administracion/ui/status-badge.<ext>"
Task: "Implementar ContactAction en src/features/administracion/ui/contact-action.<ext>"
Task: "Implementar factura imprimible en src/features/administracion/ui/printable-invoice.<ext>"
```

---

## Data Model Constraint Traceability

Cada campo restringido de [data-model.md](./data-model.md) tiene una tarea de implementación que lo
cita explícitamente. Las tareas de validación complementan, pero no sustituyen, estas citas.

| Entidad | Campos restringidos | Tarea(s) de implementación |
|---------|---------------------|----------------------------|
| `Categoria` | `id`, `nombre`, `creado_en`, `actualizado_en` | T040 |
| `Producto` | `id`, `nombre`, `marca`, `categoria_id`, `forma_farmaceutica`, `precio`, `descuento_porcentaje`, `imagen_ref`, `disponible`, `creado_en`, `actualizado_en` | T040, T042 |
| `Cliente` | `id`, `nombre`, `telefono`, `creado_en` | T054, T024, T060 |
| `Pedido` | `id`, `numero`, `cliente_id`, `nombre_contacto`, `telefono_contacto`, `direccion_entrega`, `ciudad`, `barrio`, `observaciones`, `fecha_hora`, `estado_codigo`, `valor_productos`, `costo_envio`, `total`, `moneda`, `idempotency_key`, `version` | T055, T060, T085 |
| `PedidoItem` | `id`, `pedido_id`, `producto_id`, `nombre_producto`, `precio_unitario`, `cantidad`, `subtotal`, `descuento_porcentaje` | T056, T024, T059 |

---

## Implementation Strategy

### MVP First (User Story 1)

1. Completar T001-T014 (decisiones y mockups).
2. Completar T015-T036 (proyecto y fundación).
3. Completar T037-T050 (catálogo P1).
4. **STOP y VALIDAR**: ejecutar VS-01 a VS-04 y las pruebas de US1.
5. Demostrar el catálogo como MVP, sin pedidos todavía.

### Incremental Delivery

1. Decisiones + fundación → base lista.
2. US1 → catálogo demostrable.
3. US2 → pedido completo demostrable.
4. US3 → recepción administrativa demostrable.
5. US4 → gestión administrativa y factura imprimible.
6. Polish → privacidad, accesibilidad, rendimiento y documentación.

### Parallel Team Strategy

1. El equipo completa las decisiones y la fundación.
2. US1 se implementa primero por ser dependencia de US2.
3. US2 y US3 pueden solaparse solo después de estabilizar los contratos de pedido; US3 necesita
   pedidos reales o fixtures.
4. US4 puede iniciar contacto e impresión antes de D-07; la actualización de estado espera T011.
5. Las pruebas E2E y las auditorías transversales se ejecutan al final.

---

## Notes

- `[P]` indica archivos distintos y sin dependencia de una tarea incompleta.
- Toda tarea de implementación cita su ruta y, cuando aplica, el campo canónico de `data-model.md`.
- No se implementan pagos, inventario externo, gestión de domiciliarios, reportes, historial,
  promociones ni registro obligatorio de clientes.
- Si una decisión pendiente no se aprueba, se mantiene el comportamiento vigente y se actualiza el
  documento correspondiente; no se inventan reglas.
- Cada historia termina con pruebas y un checkpoint verificable.
