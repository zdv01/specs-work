# Implementation Plan: Pedidos a domicilio DroPharma

**Branch**: `001-pedidos-domicilio` | **Date**: 2026-12-04 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-pedidos-domicilio/spec.md`

## Summary

Digitalizar la consulta de productos, la creación de pedidos por parte del cliente y la recepción
y gestión de pedidos por parte del administrador en una aplicación web responsiva con dos
superficies separadas por rol. La arquitectura propuesta es un **monolito modular organizado por
funcionalidades**, con separación estricta entre interfaz, aplicación, dominio e infraestructura,
validación y cálculo de precios autoritativos en el servidor, modelo relacional lógico y contratos
lógicos entre frontend y backend.

El repositorio no contiene código de aplicación ni un stack configurado: solo el andamiaje de Spec
Kit (`.specify/` y `.opencode/`). Por ello **no se adopta ninguna tecnología de ejecución**; la
selección de stack, motor de datos, topología y herramientas de prueba queda registrada como
decisión pendiente bloqueante (TDR-01 a TDR-09). El diseño puede revisarse ahora, pero la
implementación no debe iniciar hasta resolver esas decisiones y las reglas funcionales abiertas.

## Technical Context

**Language/Version**: NEEDS CLARIFICATION (TDR-01). No existe código, manifiesto ni configuración
de runtime en el repositorio.

**Primary Dependencies**: NEEDS CLARIFICATION (TDR-01).

**Storage**: Modelo relacional lógico definido en [data-model.md](./data-model.md). Motor de base de
datos NEEDS CLARIFICATION (TDR-02).

**Testing**: Estrategia de pruebas definida (unidad, integración, contrato y extremo a extremo).
Herramientas NEEDS CLARIFICATION (TDR-01).

**Target Platform**: Aplicación web responsiva para navegadores actuales. Runtime de servidor,
hosting y HTTPS NEEDS CLARIFICATION (TDR-03, TDR-09).

**Project Type**: Aplicación web con superficies de cliente y administrador. Si será un despliegue
full-stack único o frontend y backend separados NEEDS CLARIFICATION (TDR-03).

**Performance Goals**: Interacciones de catálogo percibidas en menos de 1 s; confirmación de pedido
en menos de 2 s; pedidos nuevos visibles para el administrador en máximo 5 s (SC-003). Los
objetivos de carga NEEDS CLARIFICATION (TDR-05).

**Constraints**: Interfaz en español; HTTPS; minimización de datos; validación y precios
autoritativos en el servidor; dinero en enteros de unidad mínima; sin pasarelas de pago, sin
integración de inventario externo, sin gestión de domiciliarios y sin asumir reglas pendientes.

**Scale/Scope**: Tres sedes, dos roles, cuatro historias de usuario y aproximadamente ocho
pantallas. Volumen esperado de pedidos NEEDS CLARIFICATION (TDR-05).

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principio / restricción | Verificación del plan | Resultado |
|-------------------------|-----------------------|-----------|
| I. Alcance y Roles Definidos | Solo catálogo, carrito, pedidos y administración; superficies cliente/administrador separadas; sin domiciliarios ni rutas. | PASS |
| II. Requisitos Aprobados y Decisiones Documentadas | D-01 a D-17 y nuevas decisiones PF/TDR quedan documentadas; ninguna regla abierta se asume; implementación bloqueada hasta aprobarlas. | PASS condicionado |
| III. Validación de Datos y Cálculos Consistentes | Validación autoritativa en servidor; módulo único de dinero/precios; subtotales y totales recalculados; enteros de unidad mínima. | PASS |
| IV. Protección de Datos Personales | Solo nombre, teléfono y datos de entrega; acceso por rol; sin PII en logs; HTTPS; sin cuenta de cliente mientras D-04 no se apruebe. | PASS |
| V. Interfaz Clara en Español | Textos en español, componentes reutilizables, estados de carga/error y diseño responsivo; los mockups finales no están en el repositorio. | PASS condicionado (TDR-08) |
| VI. Calidad de Código y Pruebas por Funcionalidad | Módulos por funcionalidad, capas separadas, lógica compartida y pirámide de pruebas por historia. | PASS |
| Restricción de Tecnología | El stack debe definirse en el plan aprobado; el repositorio no tiene stack y no se introduce uno sin justificación. | CONDICIONAL (TDR-01) |

**Resultado del gate**: no hay violaciones de diseño ni excepciones de complejidad. La aprobación
para implementación queda **bloqueada** hasta resolver TDR-01 (stack), TDR-02 (almacenamiento) y
las decisiones funcionales que afectan cálculos, estados y facturación. El plan es apto para revisión
arquitectónica, no para codificación.

**Re-check posterior al diseño**: se mantienen las mismas condiciones; no aparecieron violaciones
nuevas.

## Repository & Technology Analysis

| Área revisada | Hallazgo |
|---------------|----------|
| Código de aplicación | No existe (`src/`, `app/`, `backend/`, `frontend/` ausentes). |
| Manifiestos y dependencias | No existen `package.json`, `pyproject.toml`, `pom.xml`, `composer.json` ni equivalentes. |
| Framework de interfaz | No configurado. |
| Backend / API | No configurado. |
| Base de datos y migraciones | No configuradas. |
| Pruebas | No configuradas. |
| CI/CD y despliegue | No configurados. |
| Mockups y recursos visuales | No están en el repositorio (TDR-08). |
| Herramientas existentes | `.specify/` (Spec Kit) y `.opencode/` (comandos del agente); son herramientas de proceso, no stack de la aplicación. |

**Conclusión**: no hay tecnologías de aplicación que preservar y no existe información suficiente
(equipo, hosting, presupuesto, base instalada) para justificar una elección de stack. Se prohíbe
introducir una tecnología de ejecución en este plan; la decisión se documenta como pendiente y se
resuelve antes de implementar.

## Architecture Proposal

### Estilo arquitectónico

- **Monolito modular por funcionalidades**: un solo despliegue lógico, con módulos `catalogo`,
  `carrito`, `pedidos` y `administracion`. Es la opción más simple para el alcance, permite
  transacciones consistentes al crear pedidos y evita la complejidad operativa de microservicios.
- **Separación de capas dentro de cada módulo**:
  - `domain`: entidades, reglas de validación y cálculos puros.
  - `application`: casos de uso, puertos y orquestación.
  - `infrastructure`: repositorios, adaptadores de persistencia y transporte.
  - `ui`: pantallas y componentes de la funcionalidad.
- **Dos superficies**: cliente y administrador comparten dominio y casos de uso, pero tienen
  navegación, composición de pantallas y controles de acceso distintos. No se duplica lógica de
  pedidos ni de precios.
- **Servidor como autoridad**: la interfaz valida para dar retroalimentación inmediata; la
  aplicación y el dominio revalidan y recalculan todo antes de persistir.
- **Modelo relacional lógico**: clientes, productos, pedidos y artículos mantienen integridad
  referencial y permiten calcular subtotales y totales de forma consistente.
- **Sin integraciones externas**: no se implementan pagos, inventario, domiciliarios ni reportes.

### Punto de extensión para inventario por sede

La disponibilidad actual es un atributo del producto. Para no cerrar la puerta a una futura
integración de inventario por sede, el acceso a la disponibilidad se aislará detrás de un puerto de
aplicación del catálogo (por ejemplo, `DisponibilidadPort`). En esta entrega el adaptador consulta
el atributo del producto; no se implementan reglas de sede, reservas ni actualización en tiempo
real. Cualquier integración futura sustituirá el adaptador sin cambiar la interfaz ni el dominio de
pedidos.

### Topología y contratos

- Si el stack elegido es full-stack, las superficies invocan casos de uso del servidor y los
  contratos lógicos se mantienen como esquemas de entrada/salida.
- Si el stack separa frontend y backend, esos mismos contratos se exponen por el transporte que se
  apruebe (HTTP/JSON u otro). El diseño de operaciones, errores, validaciones e idempotencia no
  cambia.
- Los contratos detallados están en [contracts/interface-contracts.md](./contracts/interface-contracts.md).

## Project Structure

### Documentation (this feature)

```text
specs/001-pedidos-domicilio/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── interface-contracts.md
├── checklists/
│   └── requirements.md
└── spec.md
```

### Source Code (repository root)

Estructura objetivo independiente del framework. Los nombres físicos de archivos y el enrutamiento
se ajustarán al stack aprobado (TDR-01), conservando estos límites.

```text
src/
├── app/
│   ├── cliente/
│   │   ├── catalogo/
│   │   ├── carrito/
│   │   └── checkout/
│   └── admin/
│       └── pedidos/
├── features/
│   ├── catalogo/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   └── ui/
│   ├── carrito/
│   │   ├── domain/
│   │   ├── application/
│   │   └── ui/
│   ├── pedidos/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   └── ui/
│   └── administracion/
│       ├── application/
│       └── ui/
├── shared/
│   ├── dinero/
│   ├── validacion/
│   ├── errores/
│   ├── acceso/
│   └── ui/
├── infrastructure/
│   ├── persistencia/
│   ├── transporte/
│   └── imagenes/
└── tests/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── e2e/
    └── fixtures/
```

**Structure Decision**: organización por funcionalidad con capas internas y un módulo compartido
para dinero, validación, errores, acceso y componentes de interfaz. `app/` compone pantallas y
navegación; no contiene reglas de negocio. Los repositorios y adaptadores viven en
`infrastructure/` para que el dominio no dependa de la base de datos ni del framework.

## Modules & Components

| Módulo | Responsabilidad | Componentes principales | Requisitos |
|--------|-----------------|-------------------------|------------|
| `catalogo` | Consulta, búsqueda, categorías y filtros de productos. | `Producto`, `Categoria`, `BuscarProductos`, `FiltrarProductos`, `ProductCard`, `SearchBar`, `CategoryNav`, `FilterPanel`. | FR-001 a FR-008 |
| `carrito` | Selección temporal de productos y cantidades del cliente. | `Carrito`, `LineaCarrito`, `AgregarProducto`, `CambiarCantidad`, `EliminarProducto`, `CartLine`, `CartSummary`. | FR-009 a FR-015 |
| `pedidos` | Datos de entrega, creación del pedido, cálculo autoritativo y confirmación. | `Pedido`, `LineaPedido`, `Cliente`, `CrearPedido`, `ValidarEntrega`, `CalcularPedido`, `DeliveryForm`, `OrderSummary`, `Confirmation`. | FR-016 a FR-024, FR-038 a FR-040 |
| `administracion` | Recepción, consulta, estado, contacto e impresión. | `ListarPedidos`, `ObtenerPedido`, `ActualizarEstado`, `OrderList`, `OrderDetail`, `StatusBadge`, `ContactAction`, `PrintableInvoice`. | FR-025 a FR-037 |
| `shared/dinero` | Cálculos únicos de subtotal, valor de productos y total. | `calcularSubtotal`, `calcularValorProductos`, `calcularTotal`. | FR-014, FR-029, SC-006 |
| `shared/validacion` | Reglas reutilizables de campos y cantidades. | Validadores de texto, teléfono, observaciones, rango de precio y cantidad. | FR-006, FR-013, FR-017, FR-040 |
| `shared/acceso` | Control de acceso por rol y protección de rutas administrativas. | `RequireAdmin`, `SessionContext`. | FR-025, FR-039 |
| `shared/ui` | Componentes reutilizables y estados comunes. | `Button`, `Input`, `FieldError`, `EmptyState`, `LoadingState`, `ErrorState`, `ConfirmDialog`. | FR-001, FR-018, V de la constitución |
| `infrastructure` | Persistencia, transporte e imágenes. | Repositorios, migraciones, cliente/servidor de contratos, almacenamiento de imágenes. | Soporte transversal |

**Regla de dependencia**: `ui` depende de `application`; `application` depende de `domain`;
`infrastructure` implementa puertos de `application`/`domain`. El dominio no importa interfaz,
framework ni base de datos.

## Flow Design

### 1. Consulta de productos

1. El cliente abre el catálogo; la interfaz solicita la primera página y las categorías.
2. La aplicación valida los parámetros de búsqueda y filtros (texto, IDs, precios enteros no
   negativos, mínimo ≤ máximo, descuento entre 0 y 100).
3. El repositorio consulta solo productos disponibles, aplica búsqueda parcial por nombre o marca
   sin distinguir mayúsculas ni tildes y combina los filtros.
4. La interfaz muestra tarjetas con imagen, nombre y precio; si no hay resultados, muestra el estado
   vacío en español con opción de limpiar criterios.
5. Los errores de consulta se muestran con opción de reintentar; nunca se expone detalle técnico.

### 2. Creación de pedido

1. El cliente agrega productos; el carrito vive en el cliente y guarda solo `productoId` y
   `cantidad`. Los precios mostrados son informativos.
2. Al continuar, la interfaz valida los campos obligatorios, el teléfono (7 a 15 dígitos), las
   observaciones (máximo 500) y que exista al menos un artículo.
3. La interfaz envía un resumen no autoritativo y una clave de idempotencia junto con los datos de
   entrega y los artículos.
4. El servidor revalida todos los campos, recarga los productos y precios vigentes, verifica
   disponibilidad y recalcula subtotales y valor de productos con el módulo único de dinero.
5. Si un producto no está disponible o cambió de precio, el servidor rechaza la creación con un
   error de conflicto y el detalle actualizado; el cliente revisa y confirma de nuevo.
6. Si todo es válido, en una sola transacción se registran el cliente, el pedido y sus líneas con
   instantánea de nombre, precio unitario, cantidad y subtotal.
7. La clave de idempotencia evita duplicados: la misma clave con el mismo contenido devuelve el
   pedido ya creado; la misma clave con contenido distinto se rechaza.
8. La interfaz muestra la confirmación con el número de pedido y vacía el carrito.

### 3. Recepción y consulta por el administrador

1. El administrador se autentica y accede a la lista; el servidor verifica el rol en cada
   operación, no solo en la interfaz.
2. La lista muestra pedidos ordenados del más reciente al más antiguo con número, fecha y hora,
   nombre del cliente, estado y valor de los productos.
3. El detalle recupera el pedido con datos de contacto y entrega, líneas con cantidad, precio
   unitario y subtotal, observaciones, estado y resumen de valores.
4. El costo de envío y el total se muestran como pendientes mientras no exista regla aprobada; el
   sistema no calcula ni inventa valores.
5. Un pedido inexistente devuelve un mensaje en español; un usuario sin rol recibe acceso denegado.

### 4. Gestión del estado, contacto e impresión

1. La actualización de estado consulta si existe un catálogo de estados y transiciones aprobado
   (D-07). Si no existe, la acción está deshabilitada y se explica el motivo.
2. Cuando D-07 se apruebe, el caso de uso valida la transición permitida, actualiza el estado y
   conserva el estado anterior ante un rechazo.
3. La acción de contacto usa el teléfono registrado en el pedido; no se integra con servicios
   externos.
4. La impresión genera una vista imprimible con los datos del pedido, del cliente, los artículos y
   el resumen de valores disponible. Requisitos fiscales quedan sujetos a PF-05.
5. Los valores pendientes se imprimen como pendientes, nunca como ceros o valores inventados.

## Validation, Errors & Testing Strategy

### Matriz de validación

| Capa | Responsabilidad | Ejemplos |
|------|-----------------|----------|
| Interfaz | Retroalimentación inmediata, accesibilidad y prevención de envíos inválidos. | Campos obligatorios, formato de teléfono, cantidad entera positiva, rango de precio. |
| Aplicación / dominio | Autoridad final; reglas de negocio y cálculos. | Revalidar pedido completo, disponibilidad, precios vigentes, subtotales, total, idempotencia, transición de estado. |
| Persistencia | Integridad estructural. | Claves únicas de número de pedido y clave de idempotencia, claves foráneas, cantidades y precios no negativos. |
| Transversal | Seguridad y privacidad. | Rol administrador, HTTPS, redacción de PII en logs, errores sin datos personales. |

### Cálculos centralizados

- `calcularSubtotal(precioUnitario, cantidad)` en enteros de unidad mínima.
- `calcularValorProductos(lineas)` como suma de subtotales.
- `calcularTotal(valorProductos, costoEnvio)` devuelve un total solo si el costo de envío está
  definido; en caso contrario devuelve "pendiente" y la interfaz lo refleja así.
- La aplicación del porcentaje de descuento al precio está pendiente (PF-01). Mientras no se
  apruebe, el precio del producto es el valor mostrado y usado; el descuento solo se usa para
  filtrar.
- No se usa punto flotante para dinero.

### Manejo de errores y estados de carga

| Operación | Carga | Vacío | Error |
|-----------|-------|-------|-------|
| Catálogo | Esqueleto o indicador de carga. | Mensaje en español y limpiar filtros. | Mensaje con reintento. |
| Carrito | Actualización inmediata. | Mensaje y enlace al catálogo. | Cantidad inválida junto al campo. |
| Checkout | Botón deshabilitado mientras envía. | No aplica. | Errores por campo, conflicto de precio/disponibilidad y reintento seguro. |
| Lista administrativa | Esqueleto de filas. | Mensaje sin pedidos. | Mensaje con reintento. |
| Detalle administrativo | Esqueleto de detalle. | No aplica. | Pedido no encontrado o acceso denegado. |
| Estado | Indicador de actualización. | Estado pendiente de definición. | Transición inválida o reglas no configuradas. |
| Impresión | Vista lista para imprimir. | No aplica. | Valores pendientes visibles, sin inventar datos. |

### Estrategia de pruebas

- **Unidad**: dinero y redondeo entero, subtotales, valor de productos, total con y sin costo de
  envío; validadores de cantidad, teléfono, observaciones y rango de precio; normalización de
  búsqueda; política de transiciones cuando exista.
- **Integración**: consultas combinadas del catálogo, creación transaccional de pedido, idempotencia,
  revalidación de precio/disponibilidad, listado y detalle administrativo, control de rol.
- **Contrato**: esquemas de entrada/salida, moneda entera, errores de validación, conflicto e
  idempotencia, campos nulos de costo/total.
- **Extremo a extremo**: P1 catálogo, P2 carrito y envío, P3 recepción y detalle, P4 acciones con
  estado deshabilitado; textos en español; estados de carga y error; vistas responsivas.
- **Datos de prueba**: catálogo determinista con categorías, marcas, formas farmacéuticas,
  descuentos, productos disponibles y no disponibles; sin servicios externos.
- Cada historia de usuario MUST tener pruebas que cubran su flujo exitoso y sus validaciones, según
  la constitución.

## Implementation Order & Dependencies

| Orden | Etapa | Depende de | Entregable |
|-------|-------|------------|------------|
| 0 | Resolver decisiones bloqueantes | Aprobación del responsable | TDR-01 a TDR-09, PF-01 a PF-08, mockups y reglas D-02/D-07/D-16/D-17 |
| 1 | Fundación técnica | Etapa 0 | Proyecto, configuración, módulo de dinero/validación/errores, layout, componentes base, datos de prueba |
| 2 | Catálogo (P1) | Etapa 1 | Búsqueda, categorías, filtros, tarjetas y estados de catálogo |
| 3 | Carrito y pedido (P2) | Etapa 2 | Carrito, checkout, creación autoritativa, idempotencia y confirmación |
| 4 | Recepción administrativa (P3) | Etapa 3 | Lista, detalle y consulta de valores |
| 5 | Gestión administrativa (P4) | Etapa 4 y D-07 | Contacto, impresión y actualización de estado (habilitada solo si D-07 se aprueba) |
| 6 | Endurecimiento | Etapas 2 a 5 | Privacidad, responsividad, accesibilidad, pruebas E2E, documentación |

**Dependencias funcionales**: P1 no depende de otras historias; P2 depende de P1; P3 depende de P2;
P4 depende de P3 y de la definición de estados. La impresión y el contacto pueden desarrollarse sin
D-07; la actualización de estado no.

## Pending Decisions

Ninguna decisión de esta tabla se implementa por suposición. Las decisiones funcionales D-xx
provienen de [spec.md](./spec.md); las PF y TDR son nuevas y deben aprobarse antes de la etapa que
las requiera.

### Decisiones técnicas

| ID | Decisión | Estado actual | Bloquea |
|----|----------|---------------|---------|
| TDR-01 | Lenguaje, framework, dependencias y herramientas de prueba. | No hay stack en el repositorio; no se selecciona sin criterios del equipo. | Toda la implementación. |
| TDR-02 | Motor de base de datos y estrategia de migraciones. | Modelo relacional lógico listo; motor sin definir. | Persistencia e integración. |
| TDR-03 | Topología full-stack o frontend/backend separado y transporte (HTTP/JSON, RPC u otro). | Contratos lógicos definidos; enlace pendiente. | Contratos ejecutables y despliegue. |
| TDR-04 | Mecanismo de autenticación del administrador y gestión de sesión. | Requisitos definidos (rol, sesión segura, hash de contraseña); mecanismo pendiente. | Acceso administrativo. |
| TDR-05 | Volumen esperado de usuarios, pedidos y catálogo. | Objetivos funcionales definidos; carga sin confirmar. | Índices, caché y pruebas de carga. |
| TDR-06 | Almacenamiento y entrega de imágenes de producto. | Campo de referencia definido; almacenamiento pendiente. | Catálogo visual. |
| TDR-07 | Estrategia de búsqueda sin tildes y filtros según el motor elegido. | Requisito definido; implementación pendiente de TDR-02. | Calidad de búsqueda. |
| TDR-08 | Mockups finales y recursos visuales del proyecto. | No están en el repositorio. | Fidelidad de interfaz y validación visual. |
| TDR-09 | Hosting, HTTPS y estrategia de despliegue. | Requisito de HTTPS definido; proveedor pendiente. | Producción. |

### Decisiones funcionales adicionales

| ID | Decisión | Comportamiento vigente |
|----|----------|------------------------|
| PF-01 | ¿El precio del producto ya incluye el descuento o el porcentaje se aplica al calcular? (D-16) | El precio mostrado es el valor usado; el descuento solo filtra. No se aplica aritmética hasta aprobar. |
| PF-02 | Fórmula y valores del costo de envío (D-02). | Costo y total nulos/pendientes; no se inventan. |
| PF-03 | Catálogo de estados y transiciones (D-07). | Actualización deshabilitada; estado sin definir. |
| PF-04 | Registro e identidad del cliente (D-04). | Compra como invitado; un registro de cliente por pedido, sin cuenta ni deduplicación. |
| PF-05 | Requisitos legales o fiscales de la factura impresa (D-17). | Se imprime un resumen del pedido, no una factura fiscal certificada. |
| PF-06 | Moneda y tratamiento de impuestos (D-12). | COP sin desagregar impuestos; confirmar. |
| PF-07 | Disponibilidad, cambios de precio y reservas (D-10, D-15). | Disponibilidad es atributo; se revalida al crear; no hay reservas ni stock en tiempo real. |
| PF-08 | Carga y mantenimiento del catálogo (D-11). | Catálogo precargado por datos de prueba; sin administración de catálogo. |

## Risks & Mitigations

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Retraso en elegir stack (TDR-01). | No se puede implementar ni medir rendimiento. | Completar la evaluación con criterios de equipo, hosting y presupuesto antes de la etapa 1. |
| Mockups ausentes (TDR-08). | Interfaz no verificable contra el diseño aprobado. | Obtener los mockups finales antes de la etapa 2. |
| Regla de descuento no definida (PF-01). | Precios y totales podrían diferir de lo esperado. | Aprobar antes de implementar el catálogo y el cálculo. |
| Estados y transiciones no definidos (D-07/PF-03). | P4 incompleta. | Desarrollar P4 con actualización deshabilitada y habilitarla al aprobar. |
| Requisitos fiscales de la factura (PF-05). | Riesgo legal si se presenta como factura. | Etiquetar como resumen imprimible hasta confirmación. |
| Cambios de precio o disponibilidad entre carrito y envío. | Pedidos con datos inconsistentes. | Revalidar en servidor y devolver conflicto con el resumen actualizado. |
| Duplicación de pedidos por reintentos. | Pedidos repetidos. | Clave de idempotencia única y transacción. |
| Datos personales en logs o errores. | Incumplimiento de privacidad. | Redacción centralizada y pruebas de no exposición. |
| Crecimiento del alcance. | Retrabajo y desvío. | Aplicar el gobierno de la constitución; toda capacidad nueva requiere enmienda. |

## Complexity Tracking

No se identifican violaciones de la constitución que requieran justificación. No se solicita
ninguna excepción de complejidad; la arquitectura modular propuesta es la alternativa más simple
que cumple separación de responsabilidades, validación autoritativa y pruebas por funcionalidad.
