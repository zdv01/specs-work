# Feature Specification: Pedidos a domicilio DroPharma

**Feature Branch**: `001-pedidos-domicilio`

**Created**: 2026-12-04

**Status**: Draft

**Input**: User description: "Aplicación web para Droguerías DroPharma, cadena de tres sedes en
Villamaría, Caldas, que digitalice la realización y recepción de pedidos a domicilio. Dos tipos de
usuario: cliente (consultar catálogo, ver tarjetas con imagen, nombre y precio, buscar por nombre
o marca, consultar por categorías, filtrar por rango de precio, porcentaje de descuento, marca y
forma farmacéutica, agregar al carrito, revisar cantidades, registrar datos de entrega y enviar el
pedido) y administrador (recibir pedidos, consultar detalle, ver datos del cliente, artículos,
cantidades, precios unitarios, subtotales, valor de productos, costo de envío y total, observaciones,
estado, y acciones para actualizar estado, contactar al cliente e imprimir la factura). Los mockups
de referencia son el catálogo de productos y el detalle del pedido. Quedan pendientes de definición
los medios de pago, el cálculo de domicilios, las zonas de cobertura, el registro obligatorio de
clientes, la validación de fórmulas médicas, las promociones, el historial de compras, los reportes
administrativos y las reglas para aceptar, rechazar, modificar o cancelar pedidos."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Consultar y encontrar productos en el catálogo (Priority: P1)

Como cliente, quiero ver los productos disponibles en tarjetas con imagen, nombre y precio, y
poder buscarlos y filtrarlos, para encontrar lo que necesito antes de pedir.

**Why this priority**: Sin un catálogo consultable no existe el punto de partida del pedido; es la
funcionalidad que entrega valor por sí sola y habilita las demás historias.

**Independent Test**: Con un catálogo de productos cargado, abrir la vista de catálogo, buscar por
nombre y marca, recorrer categorías y aplicar combinaciones de filtros; verificar que las tarjetas
muestran imagen, nombre y precio y que los resultados corresponden a los criterios aplicados.

**Acceptance Scenarios**:

1. **Given** que existen productos disponibles, **When** el cliente abre el catálogo, **Then** ve
   una lista de tarjetas con imagen, nombre y precio de cada producto.
2. **Given** que el cliente escribe parte del nombre o de la marca de un producto, **When**
   confirma la búsqueda, **Then** solo se muestran los productos cuyo nombre o marca coincide,
   sin distinguir mayúsculas, minúsculas ni tildes.
3. **Given** que el cliente selecciona una categoría, **When** se aplica la selección, **Then**
   solo se muestran los productos de esa categoría.
4. **Given** que el cliente combina rango de precio, porcentaje de descuento, marca y forma
   farmacéutica, **When** aplica los filtros, **Then** se muestran solo los productos que cumplen
   todos los criterios seleccionados.
5. **Given** que no existe ningún producto que cumpla los criterios, **When** se aplican la
   búsqueda o los filtros, **Then** se muestra un mensaje claro en español y una opción para
   limpiar los criterios.
6. **Given** que el cliente ingresa un rango de precio inválido (valores no numéricos, negativos o
   precio mínimo mayor que el máximo), **When** intenta aplicarlo, **Then** el sistema muestra un
   mensaje de validación en español y no aplica el filtro inválido.

---

### User Story 2 - Armar el carrito y enviar el pedido (Priority: P2)

Como cliente, quiero agregar productos al carrito, revisar cantidades y precios, registrar mis
datos de entrega y enviar el pedido, para que el administrador lo reciba.

**Why this priority**: Es la conversión del interés en un pedido real; sin esta historia el
catálogo no produce valor para el negocio.

**Independent Test**: Agregar varios productos, modificar y eliminar cantidades, completar los
datos de entrega y enviar el pedido; verificar la confirmación, que el pedido conserva las
cantidades y precios revisados, y que los datos incompletos o las cantidades inválidas bloquean
el envío.

**Acceptance Scenarios**:

1. **Given** un producto visible en el catálogo, **When** el cliente lo agrega al carrito,
   **Then** el producto aparece en el carrito con cantidad inicial uno.
2. **Given** un producto que ya está en el carrito, **When** el cliente lo vuelve a agregar,
   **Then** se incrementa su cantidad y no se crea una línea duplicada.
3. **Given** un carrito con productos, **When** el cliente revisa el carrito, **Then** ve por cada
   producto su nombre, precio unitario, cantidad y subtotal, además del valor total de los
   productos.
4. **Given** un producto en el carrito, **When** el cliente cambia su cantidad por un entero
   positivo, **Then** el subtotal de la línea y el valor total de los productos se recalculan de
   forma consistente.
5. **Given** un producto en el carrito, **When** el cliente ingresa una cantidad cero, negativa,
   fraccionaria o no numérica, **Then** el sistema rechaza el cambio con un mensaje en español y
   mantiene la cantidad anterior.
6. **Given** un producto en el carrito, **When** el cliente lo elimina, **Then** la línea
   desaparece y los totales se recalculan.
7. **Given** un carrito vacío, **When** el cliente intenta continuar con el pedido, **Then** el
   sistema impide el envío e indica que debe agregar al menos un producto.
8. **Given** un carrito con productos y datos de entrega incompletos o inválidos, **When** el
   cliente intenta enviar el pedido, **Then** el sistema bloquea el envío y señala en español los
   campos que deben corregirse.
9. **Given** un carrito válido y los datos de entrega completos, **When** el cliente envía el
   pedido, **Then** el sistema registra el pedido, muestra una confirmación con su número y deja
   el carrito vacío.
10. **Given** que el cliente presiona enviar más de una vez, **When** la solicitud ya fue
    procesada, **Then** se crea un solo pedido y se muestra la misma confirmación.
11. **Given** que el cliente envía un pedido, **When** completa el flujo, **Then** el sistema no
    le solicita medios de pago ni datos no necesarios para la entrega.

---

### User Story 3 - Recibir y consultar los pedidos (Priority: P3)

Como administrador, quiero ver los pedidos recibidos y consultar su detalle completo, para
gestionar la preparación y entrega de cada pedido.

**Why this priority**: Cierra el ciclo del pedido; sin recepción y detalle, el cliente envía
información que nadie puede atender.

**Independent Test**: Enviar un pedido como cliente y, como administrador, localizarlo en la
lista de pedidos y abrir su detalle; verificar que la información del cliente, los artículos, las
cantidades, los precios, los subtotales, las observaciones y el estado coinciden con lo enviado.

**Acceptance Scenarios**:

1. **Given** que un cliente envió un pedido, **When** el administrador abre la lista de pedidos,
   **Then** el pedido aparece identificado por número, fecha y hora, nombre del cliente, estado y
   valor de los productos.
2. **Given** un pedido en la lista, **When** el administrador abre su detalle, **Then** ve nombre,
   dirección, ciudad, barrio y teléfono del cliente; los productos con cantidad, precio unitario y
   subtotal; el valor de los productos; el costo de envío y el total cuando su regla esté
   definida; las observaciones y el estado actual.
3. **Given** un pedido sin observaciones, **When** el administrador abre el detalle, **Then** se
   indica de forma explícita que no hay observaciones.
4. **Given** un pedido con costo de envío y total pendientes de definición, **When** el
   administrador abre el detalle, **Then** el sistema muestra que esos valores están pendientes y
   no presenta valores calculados con reglas no aprobadas.
5. **Given** que el administrador consulta un pedido, **When** revisa los artículos, **Then** las
   cantidades y los precios unitarios coinciden con los del pedido enviado y cada subtotal es
   igual a cantidad por precio unitario.
6. **Given** un identificador de pedido que no existe, **When** el administrador intenta abrirlo,
   **Then** el sistema muestra un mensaje en español y no expone información de otros pedidos.
7. **Given** un usuario sin rol de administrador, **When** intenta acceder a la lista o al detalle
   de pedidos, **Then** el sistema le impide el acceso.

---

### User Story 4 - Gestionar el estado y las acciones del pedido (Priority: P4)

Como administrador, quiero consultar y actualizar el estado del pedido, contactar al cliente e
imprimir la factura, para atender el pedido desde la aplicación.

**Why this priority**: Completa la gestión operativa, pero depende de que existan pedidos y de que
se aprueben las reglas de estados y transiciones.

**Independent Test**: Con un pedido recibido y un catálogo de estados aprobado, cambiar el estado
de un pedido y verificar que se conserva; iniciar la acción de contacto con los datos del cliente y
generar una vista imprimible con la información del pedido. Sin estados aprobados, verificar que la
actualización está deshabilitada con una explicación y que contacto e impresión siguen disponibles.

**Acceptance Scenarios**:

1. **Given** un catálogo de estados y transiciones aprobado, **When** el administrador selecciona
   un estado permitido y confirma, **Then** el pedido queda con el nuevo estado y este se muestra
   actualizado en la lista y en el detalle.
2. **Given** un catálogo de estados y transiciones aprobado, **When** el administrador intenta un
   cambio no permitido, **Then** el sistema lo rechaza con un mensaje en español y conserva el
   estado anterior.
3. **Given** que las reglas de estados y transiciones aún no están aprobadas, **When** el
   administrador abre el detalle, **Then** la actualización de estado está deshabilitada y se
   explica que falta definición, sin inventar estados ni transiciones.
4. **Given** un pedido con datos de contacto del cliente, **When** el administrador usa la acción
   de contactar, **Then** el sistema presenta los datos de contacto registrados y permite iniciar
   el contacto.
5. **Given** un pedido recibido, **When** el administrador elige imprimir la factura, **Then** se
   genera una vista imprimible con número y fecha del pedido, datos del cliente, artículos con
   cantidades, precios unitarios y subtotales, valor de los productos, costo de envío y total
   cuando estén definidos, observaciones y estado.
6. **Given** que el administrador actualiza un pedido, **When** otro usuario consulta el pedido
   después, **Then** este refleja el estado vigente.

---

### Edge Cases

- El catálogo no tiene productos disponibles: se muestra un mensaje en español y no se permite
  agregar productos al carrito.
- La búsqueda o los filtros no arrojan resultados: se informa la ausencia de coincidencias y se
  ofrece limpiar los criterios.
- Un producto deja de estar disponible después de agregarlo al carrito: al intentar enviar el
  pedido, el sistema informa la situación y no registra el pedido hasta resolverlo.
- Un producto cambia de precio entre la revisión del carrito y el envío: el sistema muestra el
  precio vigente antes de confirmar y registra en el pedido el precio con el que se confirmó.
- El cliente ingresa cantidades con espacios, separadores de miles, decimales o texto: se valida
  como cantidad inválida.
- Los datos de entrega contienen solo espacios en blanco: se consideran incompletos.
- El cliente intenta enviar el pedido con el carrito vacío o sin haber confirmado sus datos: se
  bloquea el envío con un mensaje claro.
- El cliente pierde la conexión durante el envío: no se debe crear un pedido incompleto ni
  duplicado; al reintentar, se informa el resultado real.
- El administrador abre un pedido inexistente o sin permisos: se muestra un mensaje en español sin
  revelar datos de otros pedidos.
- El estado o la transición solicitada no está definida: se rechaza el cambio y se conserva el
  estado actual.
- Las observaciones superan el máximo permitido: se bloquea el envío e se indica el límite en
  español.
- La regla de cálculo de domicilio no está definida: el pedido se registra sin inventar costo de
  envío ni total, y el detalle del administrador lo indica como pendiente.

## Requirements *(mandatory)*

### Functional Requirements

**Catálogo de productos (cliente)**

- **FR-001**: El sistema MUST mostrar los productos disponibles en tarjetas que incluyan imagen,
  nombre y precio.
- **FR-002**: El sistema MUST permitir buscar productos por nombre o marca, con coincidencia
  parcial y sin distinguir mayúsculas, minúsculas ni tildes.
- **FR-003**: El sistema MUST permitir consultar los productos por categoría.
- **FR-004**: El sistema MUST permitir filtrar por rango de precio, porcentaje de descuento, marca
  y forma farmacéutica, y MUST permitir combinar estos filtros.
- **FR-005**: El sistema MUST permitir limpiar la búsqueda y los filtros aplicados.
- **FR-006**: El sistema MUST validar que el rango de precio use valores numéricos no negativos y
  que el mínimo no sea mayor que el máximo.
- **FR-007**: El sistema MUST mostrar un mensaje en español cuando no haya productos que cumplan
  los criterios.
- **FR-008**: El sistema MUST mostrar únicamente productos marcados como disponibles; la
  disponibilidad MUST NOT depender de inventario en tiempo real ni de un sistema externo.

**Carrito de compras (cliente)**

- **FR-009**: El sistema MUST permitir agregar productos al carrito de compras.
- **FR-010**: El sistema MUST incrementar la cantidad cuando se agrega un producto que ya está en
  el carrito, sin duplicar la línea.
- **FR-011**: El sistema MUST permitir revisar los productos del carrito con nombre, precio
  unitario, cantidad y subtotal por producto, y el valor total de los productos.
- **FR-012**: El sistema MUST permitir modificar cantidades y eliminar productos del carrito.
- **FR-013**: El sistema MUST aceptar únicamente cantidades enteras positivas y MUST rechazar
  cantidades cero, negativas, fraccionarias o no numéricas; no se aplica un máximo por producto
  mientras no se apruebe una regla al respecto.
- **FR-014**: El sistema MUST calcular el subtotal de cada producto y el valor total de los
  productos a partir de los precios vigentes, sin duplicar fórmulas.
- **FR-015**: El sistema MUST impedir el envío de un pedido con el carrito vacío.

**Datos de entrega y envío del pedido (cliente)**

- **FR-016**: El sistema MUST solicitar como obligatorios el nombre del cliente, teléfono,
  dirección, ciudad y barrio, y MUST aceptar observaciones opcionales.
- **FR-017**: El sistema MUST validar que los campos obligatorios no estén vacíos ni contengan
  solo espacios en blanco, y MUST validar que el teléfono contenga únicamente dígitos y tenga
  entre 7 y 15 caracteres (valor por defecto sujeto a D-14).
- **FR-018**: El sistema MUST mostrar un resumen del pedido con productos, cantidades, precios,
  subtotales, observaciones y datos de entrega antes del envío.
- **FR-019**: El sistema MUST registrar el pedido con un número único, fecha y hora, datos de
  entrega, observaciones, artículos y una instantánea de los precios y cantidades confirmados.
- **FR-020**: El sistema MUST mostrar una confirmación en español con el número del pedido después
  del envío y MUST vaciar el carrito.
- **FR-021**: El sistema MUST evitar la creación de pedidos duplicados cuando el cliente repite el
  envío.
- **FR-022**: El sistema MUST NOT solicitar ni procesar medios de pago en el alcance inicial.
- **FR-023**: El sistema MUST NOT exigir el registro obligatorio de clientes mientras esa decisión
  no esté aprobada; el pedido MUST poder completarse con los datos de entrega.
- **FR-024**: El sistema MUST NOT validar zonas de cobertura ni seleccionar una sede de despacho
  mientras esas reglas no estén definidas.

**Recepción y gestión de pedidos (administrador)**

- **FR-025**: El sistema MUST restringir la lista y el detalle de pedidos al rol administrador.
- **FR-026**: El sistema MUST mostrar al administrador los pedidos recibidos, identificados al
  menos por número, fecha y hora, nombre del cliente, estado y valor de los productos.
- **FR-027**: El sistema MUST mostrar en el detalle del pedido el nombre, dirección, ciudad, barrio
  y teléfono del cliente, los productos con cantidad, precio unitario y subtotal, el valor de los
  productos, las observaciones y el estado.
- **FR-028**: El sistema MUST mostrar el costo de envío y el total del pedido únicamente cuando la
  regla de cálculo esté aprobada; mientras no lo esté, MUST indicar que están pendientes y MUST
  NOT inventar valores.
- **FR-029**: El sistema MUST verificar que cada subtotal sea igual a cantidad por precio unitario
  y que el valor de los productos sea la suma de los subtotales.
- **FR-030**: El sistema MUST mostrar explícitamente cuando un pedido no tiene observaciones.
- **FR-031**: El sistema MUST permitir actualizar el estado del pedido solo cuando el catálogo de
  estados y las transiciones aplicables estén aprobados; MUST rechazar cambios no permitidos y
  MUST conservar el estado anterior.
- **FR-032**: El sistema MUST permitir iniciar el contacto con el cliente usando los datos de
  contacto registrados en el pedido.
- **FR-033**: El sistema MUST generar una vista imprimible de la factura con la información del
  pedido, del cliente, los artículos y el resumen de valores disponible.
- **FR-034**: El sistema MUST conservar el estado vigente del pedido para consultas posteriores.

**Límites del alcance y protección de datos**

- **FR-035**: El sistema MUST NOT incluir gestión de domiciliarios, asignación de rutas ni
  seguimiento de repartidores.
- **FR-036**: El sistema MUST NOT asumir ni implementar integración con un sistema externo de
  inventario, actualización de existencias en tiempo real o reglas de selección entre sedes.
- **FR-037**: El sistema MUST NOT implementar validación de fórmulas médicas, motor de
  promociones, historial de compras ni reportes administrativos mientras no se aprueben.
- **FR-038**: El sistema MUST recolectar únicamente los datos personales necesarios para procesar
  y entregar el pedido.
- **FR-039**: El sistema MUST NOT exponer datos personales de un cliente a otros clientes ni al
  administrador más allá de lo necesario para gestionar el pedido.
- **FR-040**: El sistema MUST rechazar el envío cuando las observaciones superen los 500
  caracteres (límite por defecto sujeto a D-14) e indicar el límite en español.

### Key Entities *(include if feature involves data)*

- **Producto**: artículo del catálogo. Atributos relevantes: identificador, nombre, marca,
  categoría, forma farmacéutica, precio, porcentaje de descuento, imagen y disponibilidad. No
  representa existencias en tiempo real.
- **Categoría**: agrupación de productos usada para la consulta del catálogo.
- **Carrito**: selección temporal de productos y cantidades de un cliente antes de enviar el
  pedido.
- **Línea de pedido**: producto incluido en un pedido con cantidad, precio unitario confirmado y
  subtotal. Conserva la instantánea del precio al momento del envío.
- **Pedido**: solicitud de entrega con número único, fecha y hora, datos de entrega, observaciones,
  líneas de pedido, valor de los productos, costo de envío y total cuando estén definidos, y estado.
- **Datos de entrega**: nombre, teléfono, dirección, ciudad y barrio necesarios para entregar el
  pedido.
- **Estado del pedido**: situación vigente del pedido. Su catálogo y transiciones quedan pendientes
  de aprobación.
- **Regla de domicilio**: definición del costo de envío y su aplicación. Pendiente de aprobación.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Al menos 90% de los clientes que buscan un producto concreto lo encuentran usando
  búsqueda o filtros en menos de 60 segundos durante las pruebas de aceptación.
- **SC-002**: Un cliente puede completar un pedido desde el carrito hasta la confirmación en menos
  de 4 minutos, sin ayuda externa.
- **SC-003**: 100% de los pedidos enviados con datos válidos aparecen en la lista del administrador
  en un máximo de 5 segundos.
- **SC-004**: 100% de los pedidos consultados por el administrador muestran todos los datos
  obligatorios definidos en el detalle, sin campos faltantes.
- **SC-005**: 0 pedidos con datos incompletos, cantidades inválidas o carrito vacío son aceptados
  por el sistema en la suite de validación.
- **SC-006**: 100% de los pedidos verificados cumplen que cada subtotal es igual a cantidad por
  precio unitario y que el valor de los productos es la suma de los subtotales; cuando la regla de
  domicilio existe, el total es igual al valor de los productos más el costo de envío.
- **SC-007**: Al menos 90% de los clientes de primera vez completan su primer pedido sin asistencia
  durante las pruebas de aceptación.
- **SC-008**: 100% de los pedidos con datos completos ofrecen las acciones de contacto e impresión
  al administrador.
- **SC-009**: 100% de los campos de datos personales recolectados están justificados por la
  operación del pedido; no se recolectan campos adicionales.
- **SC-010**: El administrador puede abrir el detalle de un pedido desde la lista en un máximo de
  3 interacciones.

## Decisiones Pendientes

Las siguientes decisiones MUST documentarse y aprobarse antes de implementarse. El sistema MUST NOT
asumirlas. El comportamiento indicado es el que rige mientras no exista aprobación.

| ID | Decisión pendiente | Comportamiento actual en el alcance |
|----|--------------------|-------------------------------------|
| D-01 | Medios de pago aceptados | No se solicitan ni procesan pagos. |
| D-02 | Fórmula y valores del costo de envío | No se calcula ni se muestra un valor inventado; se indica pendiente. |
| D-03 | Zonas de cobertura y sede que despacha | No se valida cobertura ni se selecciona sede. |
| D-04 | Registro obligatorio de clientes | Se permite completar el pedido con los datos de entrega, sin cuenta. |
| D-05 | Validación de fórmulas médicas | No se valida ni se solicita fórmula médica. |
| D-06 | Promociones y reglas de descuento | Solo se usa el porcentaje de descuento existente para filtrar; no hay motor de promociones. |
| D-07 | Catálogo de estados y reglas para aceptar, rechazar, modificar o cancelar pedidos | La actualización de estado está deshabilitada hasta su aprobación. |
| D-08 | Historial de compras para el cliente | No se implementa. |
| D-09 | Reportes administrativos | No se implementan. |
| D-10 | Integración con inventario y actualización en tiempo real | No se implementa; la disponibilidad es un atributo del producto. |
| D-11 | Gestión del catálogo (quién y cómo carga o actualiza productos) | El catálogo se entrega precargado; no se implementa su administración. |
| D-12 | Moneda y tratamiento de impuestos | Se muestran valores en pesos colombianos (COP) sin desagregar impuestos; confirmar. |
| D-13 | Política de retención de datos personales | Se solicita solo lo necesario; el periodo de retención queda por definir. |
| D-14 | Formato y longitud del teléfono y máximo de observaciones | Se exige teléfono de 7 a 15 dígitos y un máximo de 500 caracteres en observaciones; confirmar. |
| D-15 | Manejo de pedidos cuando un producto deja de estar disponible o cambia de precio | Se informa antes de confirmar y se registra la instantánea del precio confirmado. |
| D-16 | Aplicación del porcentaje de descuento al precio del producto | El descuento se usa solo para filtrar; el precio mostrado es el valor usado. No se aplica aritmética hasta su aprobación. |
| D-17 | Requisitos legales o fiscales de la factura impresa | Se imprime un resumen del pedido, no una factura fiscal certificada. |

## Assumptions

- El catálogo de productos y sus categorías, marcas, formas farmacéuticas y descuentos existen como
  datos del sistema antes de usar la aplicación; su mantenimiento no forma parte de este alcance.
- La aplicación se usa con conexión a internet estable y desde un navegador web actualizado.
- El cliente puede completar el pedido como invitado; no se crea una cuenta ni se almacena
  historial mientras D-04 y D-08 no se aprueben.
- El administrador cuenta con un mecanismo de acceso y un rol diferenciado; el detalle del
  mecanismo de autenticación se definirá en la planificación.
- Los valores monetarios se muestran en COP con dos decimales cuando corresponda; la moneda y los
  impuestos quedan sujetos a D-12.
- Las observaciones del pedido tienen un máximo de 500 caracteres, sujeto a D-14.
- La disponibilidad de un producto es un atributo administrado del catálogo y no representa
  existencias ni reservas en tiempo real.
- Un pedido se atiende con los datos registrados por el cliente; no se integra con domiciliarios,
  inventario externo, pasarelas de pago ni servicios de reportes.
- Las tres sedes de DroPharma existen, pero la asignación de sede y la cobertura de entrega no se
  definen en esta especificación (D-03).
