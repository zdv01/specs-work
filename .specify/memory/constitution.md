<!--
Sync Impact Report
==================
- Version change: (sin versión) → 1.0.0
- Modified principles: Ninguno (adopción inicial; el documento era una plantilla sin personalizar)
- Added principles:
  - I. Alcance y Roles Definidos
  - II. Requisitos Aprobados y Decisiones Documentadas
  - III. Validación de Datos y Cálculos Consistentes
  - IV. Protección de Datos Personales
  - V. Interfaz Clara en Español
  - VI. Calidad de Código y Pruebas por Funcionalidad
- Added sections: Restricciones Adicionales; Flujo de Desarrollo y Puertas de Calidad
- Removed sections: Ninguna
- Follow-up TODOs: Ninguno
-->

# Constitución del Proyecto DroPharma

## Core Principles

### I. Alcance y Roles Definidos

El sistema digitaliza el proceso de pedidos a domicilio de Droguerías DroPharma y MUST
limitarse a dos roles: **cliente** y **administrador**. El alcance aprobado comprende
únicamente la consulta de productos, la realización de pedidos por parte del cliente y la
recepción y gestión de pedidos por parte del administrador.

- El cliente MUST poder consultar productos y crear pedidos; el administrador MUST poder
  recibir y gestionar los pedidos entrantes.
- El sistema MUST aplicar control de acceso basado en rol: cada rol solo accede a las
  capacidades que le corresponden.
- Queda prohibido implementar la gestión de domiciliarios, asignación de rutas o cualquier
  funcionalidad fuera del alcance aprobado.
- Toda capacidad nueva que no figure en el alcance MUST tratarse como un cambio de alcance
  y aprobarse mediante el procedimiento de gobierno antes de implementarse.

**Rationale**: un alcance explícito y acotado evita crecimiento no controlado, protege la
entrega y garantiza que el producto resuelva exactamente el proceso definido por DroPharma.

### II. Requisitos Aprobados y Decisiones Documentadas

Cada funcionalidad MUST derivarse de requisitos aprobados y de los mockups del proyecto.
El equipo MUST NOT asumir funcionalidades, reglas de negocio, precios, zonas de domicilio,
horarios, formas de pago ni comportamientos no definidos.

- Toda decisión pendiente MUST documentarse en la especificación correspondiente, con su
  contexto, opciones y decisión, antes de implementarse.
- Ante ambigüedad o conflicto entre fuentes, el equipo MUST detenerse y escalar la decisión;
  no MUST resolverla por conveniencia de implementación.
- Los requisitos aprobados y los mockups son la fuente de verdad funcional y visual. Cualquier
  desviación MUST justificarse y aprobarse.

**Rationale**: documentar las decisiones pendientes evita suposiciones silenciosas, retrabajo
y funcionalidades que no correspondan a lo acordado con DroPharma.

### III. Validación de Datos y Cálculos Consistentes

El sistema MUST validar los datos ingresados antes de aceptar cualquier pedido y MUST rechazar
pedidos con información incompleta o cantidades inválidas.

- Las validaciones MUST ejecutarse en el servidor como autoridad final; las validaciones en el
  cliente son complementarias y no sustituyen la validación del servidor.
- Un pedido MUST contener todos los campos obligatorios definidos y al menos un producto.
- Las cantidades MUST ser enteros positivos dentro de los límites definidos; se MUST rechazar
  valores no numéricos, cero, negativos, fraccionarios o superiores al máximo permitido.
- Los precios de productos, el costo de domicilio y los totales MUST calcularse a partir de una
  única fuente de verdad, sin duplicar fórmulas.
- Los valores monetarios MUST almacenarse y calcularse con tipos decimales o enteros en la
  unidad mínima; MUST NOT usarse punto flotante para dinero.
- El total del pedido MUST recalcularse en el servidor; los totales mostrados en el cliente son
  informativos y MUST NOT considerarse autoritativos.

**Rationale**: la validación y el cálculo centralizados garantizan pedidos íntegros, cobros
correctos y resultados reproducibles ante cualquier interfaz o intento de manipulación.

### IV. Protección de Datos Personales

El sistema MUST recolectar únicamente los datos personales necesarios para procesar y entregar
el pedido, y MUST evitar almacenar información innecesaria.

- Solo se MUST solicitar los datos personales definidos y aprobados en la especificación.
- Las contraseñas MUST almacenarse con hash seguro y sal; MUST NOT almacenarse en texto plano.
- Los datos personales MUST NOT registrarse en logs, mensajes de error ni trazas.
- La transmisión de datos MUST realizarse por canales cifrados (HTTPS) y los datos sensibles
  MUST protegerse en reposo.
- Cada rol MUST ver únicamente los datos que necesita para su función; el acceso del
  administrador MUST limitarse a lo requerido para gestionar pedidos.
- La retención de datos MUST limitarse al periodo definido en la especificación.

**Rationale**: la minimización y protección de datos reduce riesgos legales y de seguridad, y
resguarda la privacidad de los clientes de DroPharma.

### V. Interfaz Clara en Español

La interfaz MUST ser sencilla, clara e intuitiva, y todos los textos visibles para el usuario
MUST estar en español.

- Etiquetas, mensajes de validación, confirmaciones y estados MUST usar español consistente y
  comprensible, sin jerga técnica innecesaria.
- Cada formulario MUST indicar sus campos obligatorios y mostrar errores de validación claros
  junto al campo correspondiente.
- Las acciones destructivas o irreversibles MUST solicitar confirmación explícita.
- La navegación y los estados del pedido MUST ser predecibles y coherentes entre pantallas.
- La interfaz MUST respetar los mockups aprobados y los patrones visuales del proyecto.

**Rationale**: una experiencia clara y en el idioma del usuario reduce errores de captura y
facilita la adopción del sistema por clientes y administradores.

### VI. Calidad de Código y Pruebas por Funcionalidad

El código MUST estar organizado, ser mantenible y evitar la duplicación de lógica. Cada
funcionalidad MUST contar con pruebas automatizadas que verifiquen su comportamiento.

- La lógica de negocio compartida (validación, precios, domicilio y totales) MUST vivir en
  módulos o servicios reutilizables, no duplicados entre capas o pantallas.
- El código MUST separar responsabilidades de forma explícita (presentación, dominio y acceso a
  datos) y MUST seguir las convenciones del proyecto.
- Cada funcionalidad MUST incluir pruebas que cubran el flujo exitoso, los casos límite y las
  validaciones de error.
- Las pruebas MUST ejecutarse de forma automatizada y pasar antes de integrar cambios.
- Las pruebas MUST ser deterministas y no depender de datos o servicios externos no
  controlados.

**Rationale**: la modularidad y las pruebas automatizadas permiten evolucionar el sistema con
seguridad, detectar regresiones y mantener el costo de cambio bajo.

## Restricciones Adicionales

- **Fuera de alcance**: gestión de domiciliarios, asignación de rutas, funcionalidades de
  inventario avanzado no especificadas y cualquier capacidad no incluida en el alcance
  aprobado. Implementarlas requiere una enmienda de alcance.
- **Decisiones de negocio pendientes**: precios, costo y cobertura de domicilio, horarios,
  disponibilidad de productos, formas de pago, estados del pedido y política de retención de
  datos MUST definirse en la especificación antes de implementarse. El equipo MUST NOT
  inventar valores por defecto.
- **Datos**: se MUST aplicar minimización de datos; no se MUST almacenar información personal
  que no sea necesaria para el pedido o la cuenta.
- **Idioma**: el código y los identificadores MAY usar inglés, pero todo texto expuesto al
  usuario MUST estar en español.
- **Trazabilidad**: toda funcionalidad MUST poder rastrearse hasta un requisito aprobado.
- **Tecnología**: el stack y la arquitectura MUST definirse en el plan técnico aprobado y
  respetarse durante la implementación.

## Flujo de Desarrollo y Puertas de Calidad

1. **Especificar**: documentar requisitos, criterios de aceptación y decisiones pendientes;
   resolver ambigüedades antes de planificar.
2. **Planificar**: verificar el cumplimiento de esta constitución, definir arquitectura y
   registrar cualquier excepción justificada.
3. **Implementar**: construir únicamente lo especificado y conforme a los mockups aprobados.
4. **Probar**: agregar pruebas automatizadas por funcionalidad y verificar los criterios de
   aceptación.
5. **Revisar**: toda revisión MUST comprobar alcance, validaciones, cálculos, privacidad,
   idioma y pruebas. Un cambio que incumpla esta constitución MUST corregirse o rechazarse.

## Governance

Esta constitución prevalece sobre cualquier otra práctica o convención del proyecto. Los
documentos de especificación, plan y tareas MUST ser consistentes con ella.

- **Enmiendas**: toda enmienda MUST presentarse por escrito con el cambio propuesto, su
  justificación, el impacto en alcance y funcionalidades existentes, y la aprobación del
  responsable del proyecto. La enmienda MUST actualizar este documento y su fecha de última
  modificación.
- **Versionado**: se MUST usar versionado semántico. MAJOR para cambios incompatibles de
  gobierno, eliminación o redefinición de principios; MINOR para nuevos principios, secciones
  o ampliaciones materiales de guía; PATCH para aclaraciones, correcciones de redacción o
  refinamientos no semánticos.
- **Cumplimiento**: cada especificación, plan, conjunto de tareas y revisión de código MUST
  verificar el cumplimiento de esta constitución. Las excepciones MUST documentarse y
  aprobarse; la complejidad o el alcance no justificados MUST rechazarse.
- **Decisiones pendientes**: las decisiones no definidas MUST documentarse antes de
  implementarse y no MUST sustituirse por supuestos implícitos.
- **Guía de desarrollo**: los requisitos aprobados, los mockups y las especificaciones del
  proyecto son la guía operativa para el desarrollo diario.

**Version**: 1.0.0 | **Ratified**: 2026-12-04 | **Last Amended**: 2026-12-04
