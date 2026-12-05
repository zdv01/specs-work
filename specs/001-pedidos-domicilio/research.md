# Research: Pedidos a domicilio DroPharma

**Feature**: `001-pedidos-domicilio` | **Date**: 2026-12-04

## Objetivo

Resolver las incógnitas técnicas y funcionales del plan sin asumir reglas ni tecnologías no
definidas. El repositorio no contiene código de aplicación ni configuración de stack; por lo tanto,
las decisiones que dependen de información ausente se registran como pendientes bloqueantes.

## Hallazgo del repositorio

- Solo existen `.specify/`, `.opencode/` y `specs/`; no hay `src/`, manifiestos de dependencias,
  base de datos, migraciones, pruebas, CI/CD ni mockups.
- `.specify/` y `.opencode/` son herramientas de proceso de Spec Kit, no tecnologías de la
  aplicación.
- No hay stack previo que preservar ni criterios (equipo, hosting, presupuesto, base instalada) para
  justificar una elección tecnológica.
- **Conclusión**: no se elige lenguaje, framework, base de datos ni herramienta de pruebas. Se
  documentan como TDR-01 a TDR-09 y la implementación queda bloqueada hasta su aprobación.

## Decisiones de diseño

### D-R01: Monolito modular por funcionalidades

- **Decisión**: un único despliegue lógico con módulos `catalogo`, `carrito`, `pedidos` y
  `administracion`, cada uno con capas `domain`, `application`, `infrastructure` y `ui`.
- **Rationale**: el alcance es acotado (tres sedes, dos roles, cuatro historias), requiere
  transacciones consistentes al crear pedidos y no justifica la complejidad operativa de servicios
  distribuidos. La organización por funcionalidad reduce acoplamiento y facilita pruebas por
  historia.
- **Alternativas consideradas**:
  - Microservicios por catálogo, pedidos y administración: rechazado por costo operativo,
    transacciones distribuidas y equipo/volumen no justificados.
  - Monolito en capas puramente técnicas (controladores, servicios, repositorios): rechazado porque
    dispersa cada funcionalidad y dificulta la trazabilidad de requisitos.
  - Serverless: prematuro sin stack, hosting ni volumen definidos.

### D-R02: Separación estricta de responsabilidades

- **Decisión**: la interfaz compone pantallas y valida para experiencia; la aplicación orquesta
  casos de uso; el dominio contiene reglas y cálculos; la infraestructura implementa persistencia,
  transporte e imágenes.
- **Rationale**: cumple la constitución (presentación, dominio y datos separados) y permite probar
  reglas sin framework ni base de datos.
- **Alternativas**: lógica en componentes de interfaz o controladores: rechazada por duplicación y
  validación no autoritativa.

### D-R03: Validación autoritativa en servidor

- **Decisión**: la validación de interfaz es complementaria; la aplicación y el dominio revalidan
  todos los datos y recalculan precios antes de persistir.
- **Rationale**: FR-016 a FR-021, FR-029 y la constitución exigen rechazar pedidos incompletos o
  inválidos y evitar manipulación de precios.
- **Alternativas**: confiar en validación de cliente: rechazada por seguridad e integridad.

### D-R04: Dinero en enteros de unidad mínima

- **Decisión**: precios, subtotales, valor de productos, costo de envío y total se representan como
  enteros en la unidad mínima de la moneda, con la moneda como campo separado. Los cálculos viven en
  `shared/dinero`.
- **Rationale**: evita errores de punto flotante y centraliza subtotal, valor de productos y total.
- **Alternativas**: decimales de punto flotante: rechazado; cadenas formateadas como fuente de
  cálculo: rechazado.
- **Pendiente**: moneda e impuestos (D-12/PF-06). Se muestra COP por ser la moneda local, sujeto a
  confirmación.

### D-R05: Carrito en el cliente, pedido autoritativo en el servidor

- **Decisión**: el carrito guarda `productoId` y `cantidad` en el cliente. Al crear el pedido, el
  servidor recarga productos, valida disponibilidad, toma precios vigentes y calcula todo.
- **Rationale**: permite compra como invitado (D-04 pendiente), minimiza datos almacenados y evita
  confiar en precios enviados por el cliente. Los totales del carrito son informativos.
- **Alternativas**:
  - Carrito persistido en servidor: requiere identidad/sesión de cliente no definida; se pospone.
  - Enviar precios desde el cliente: rechazado por manipulación.

### D-R06: Contratos lógicos independientes del transporte

- **Decisión**: definir operaciones, esquemas, errores, idempotencia y control de acceso en
  [contracts/interface-contracts.md](./contracts/interface-contracts.md). El enlace HTTP/RPC/server
  actions queda pendiente de TDR-03.
- **Rationale**: el usuario exige contratos claros si existen frontend y backend, pero el stack y la
  topología no están definidos.
- **Alternativas**: elegir REST/OpenAPI ahora: prematuro y potencialmente incompatible con el stack
  aprobado.

### D-R07: Idempotencia en creación de pedidos

- **Decisión**: la creación de pedido recibe una clave de idempotencia generada por el cliente y
  almacenada con restricción única. Misma clave y mismo contenido devuelve el pedido existente;
  misma clave con contenido distinto se rechaza.
- **Rationale**: FR-021 y el caso límite de reintentos exigen evitar pedidos duplicados.
- **Alternativas**: deduplicar por teléfono y ventana de tiempo: rechazado por reglas de identidad no
  definidas y falsos positivos.

### D-R08: Revalidación de precio y disponibilidad al crear el pedido

- **Decisión**: al confirmar, el servidor revalida disponibilidad y precio vigente. Si cambiaron,
  responde con conflicto y el resumen actualizado para que el cliente confirme de nuevo.
- **Rationale**: cumple el caso límite de cambio de precio y disponibilidad sin asumir reservas ni
  inventario en tiempo real.
- **Alternativas**: aceptar el precio visto por el cliente: rechazado; reservar stock: fuera de
  alcance (D-10).

### D-R09: Búsqueda y filtros en la capa de datos

- **Decisión**: búsqueda parcial por nombre o marca, sin distinguir mayúsculas ni tildes, y filtros
  combinables en la consulta al repositorio. Solo productos disponibles.
- **Rationale**: el catálogo es acotado; no se justifica un motor de búsqueda externo. La
  normalización y los índices concretos dependen del motor (TDR-02/TDR-07).
- **Alternativas**: motor de búsqueda dedicado: sobredimensionado para el alcance y tecnología
  adicional sin justificación.

### D-R10: Estado del pedido deshabilitado hasta su definición

- **Decisión**: el pedido almacena un código de estado opcional. No se define ningún estado ni
  transición. La interfaz muestra "pendiente de definición" y la actualización está deshabilitada.
- **Rationale**: D-07/PF-03 no están aprobadas; inventar estados violaría la constitución.
- **Alternativas**: usar estados genéricos (recibido, en preparación, entregado): rechazado por ser
  una regla de negocio no aprobada.

### D-R11: Punto de extensión de inventario sin implementarlo

- **Decisión**: aislar la disponibilidad del catálogo detrás de un puerto de aplicación que en esta
  entrega lee el atributo `disponible` del producto. No se crean reglas de sede, reservas ni
  sincronización.
- **Rationale**: prepara una futura integración por sede sin implementar supuestos (FR-036).
- **Alternativas**: agregar campos de sede e inventario ahora: rechazado por alcance y reglas no
  confirmadas.

### D-R12: Imágenes por referencia

- **Decisión**: el producto guarda una referencia de imagen; la forma de almacenarla y servirla
  queda pendiente (TDR-06). La tarjeta debe prever un marcador de posición si falta la imagen.
- **Rationale**: FR-001 exige imagen, pero no se define el almacenamiento ni un servicio externo.

### D-R13: Factura imprimible como resumen, no documento fiscal

- **Decisión**: generar una vista imprimible con los datos del pedido y el resumen de valores. No se
  asume cumplimiento fiscal ni se integra facturación electrónica.
- **Rationale**: el mockup pide imprimir la factura, pero los requisitos legales no están definidos
  (PF-05). Etiquetarlo como resumen evita una afirmación incorrecta.
- **Alternativas**: asumir factura electrónica: rechazado por alcance y regulación no confirmada.

### D-R14: Estrategia de pruebas

- **Decisión**: pirámide con pruebas unitarias de dominio/dinero/validación, integración de
  repositorios y casos de uso, contrato de esquemas/errores y extremo a extremo de las cuatro
  historias. Datos deterministas y sin servicios externos.
- **Rationale**: cumple la constitución y permite verificar cada funcionalidad de forma
  independiente.
- **Alternativas**: solo pruebas E2E: lentas y poco precisas para cálculos; solo unitarias: no
  verifican integración ni flujos.
- **Pendiente**: herramientas y comandos (TDR-01).

### D-R15: Interfaz responsiva y componentes reutilizables

- **Decisión**: componentes compartidos (`Button`, `Input`, `FieldError`, `EmptyState`,
  `LoadingState`, `ErrorState`, `ConfirmDialog`) y composición por pantalla. Los mockups finales son
  la referencia visual; al no estar en el repositorio, la fidelidad queda pendiente (TDR-08).
- **Rationale**: constitución V y requisitos de simplicidad, consistencia y adaptación a pantalla.
- **Pendiente**: tamaños de pantalla soportados y breakpoints; no se asumen hasta contar con los
  mockups o una definición del proyecto.

## Resolución de incógnitas del Technical Context

| Incógnita | Resolución |
|-----------|------------|
| Lenguaje, framework y dependencias | Pendiente TDR-01; no hay stack ni criterios para elegir. |
| Almacenamiento | Modelo relacional lógico definido; motor pendiente TDR-02. |
| Pruebas | Estrategia definida; herramientas pendientes TDR-01. |
| Plataforma objetivo | Web responsiva; runtime, hosting y HTTPS pendientes TDR-03/TDR-09. |
| Tipo de proyecto | Aplicación web con dos superficies; topología pendiente TDR-03. |
| Rendimiento | Objetivos funcionales definidos (SC-003); carga pendiente TDR-05. |
| Escala | Tres sedes y dos roles; volumen pendiente TDR-05. |
| Mockups | No disponibles; TDR-08. |
| Descuento | Aplicación pendiente PF-01; por ahora solo filtro. |
| Costo de envío y total | Pendiente D-02/PF-02; se muestran como pendientes. |
| Estados | Pendiente D-07/PF-03; actualización deshabilitada. |

## Evaluación de stacks candidatos (sin selección)

La siguiente tabla documenta alternativas para cuando existan criterios de decisión. **Ninguna se
adopta en este plan.**

| Candidato | Ventajas | Costos / riesgos | ¿Seleccionado? |
|-----------|----------|------------------|----------------|
| TypeScript full-stack (por ejemplo, React + Node) con base relacional | Un solo lenguaje, tipado extremo a extremo, ecosistema amplio de pruebas y componentes. | Requiere definir framework, ORM y hosting; riesgo de complejidad si el equipo no domina el ecosistema. | No |
| Python (por ejemplo, Django) con base relacional | Framework integrado, administración y validación maduras; buena productividad. | Interfaz y backend pueden requerir dos ecosistemas; decisiones de frontend aparte. | No |
| Java (por ejemplo, Spring Boot) + frontend separado | Tipado fuerte, madurez empresarial, transacciones robustas. | Mayor verbosidad y costo inicial para un alcance pequeño. | No |
| PHP (por ejemplo, Laravel) con base relacional | Productividad y despliegue sencillo; ecosistema completo. | Requiere evaluar experiencia del equipo y pruebas de interfaz. | No |

**Criterios para TDR-01**: experiencia del equipo, hosting disponible, presupuesto, requisitos de
pruebas, soporte de interfaz responsiva, facilidad de despliegue con HTTPS y disponibilidad de
personal de mantenimiento. La decisión MUST registrarse antes de la etapa 1.

## Decisiones pendientes consolidadas

- **Técnicas**: TDR-01 stack, TDR-02 motor de datos, TDR-03 topología/transporte, TDR-04
  autenticación, TDR-05 escala, TDR-06 imágenes, TDR-07 búsqueda/índices, TDR-08 mockups, TDR-09
  hosting/HTTPS.
- **Funcionales**: PF-01 descuento (D-16), PF-02 domicilio/total, PF-03 estados, PF-04 identidad de
  cliente, PF-05 requisitos fiscales (D-17), PF-06 moneda/impuestos, PF-07 disponibilidad/precio,
  PF-08 mantenimiento del catálogo; más D-01 a D-17 de la especificación.

## Riesgos de investigación

- Elegir un stack sin criterios produciría una decisión no justificada y difícil de mantener.
- Implementar la interfaz sin mockups impediría validar fidelidad visual.
- Implementar precios sin definir el descuento o el domicilio generaría totales incorrectos.
- Implementar estados sin reglas aprobadas crearía un flujo de negocio inventado.
- Presentar el resumen imprimible como factura fiscal sin requisitos legales crearía riesgo.
