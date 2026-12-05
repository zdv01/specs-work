# Quickstart Validation: Pedidos a domicilio DroPharma

**Feature**: `001-pedidos-domicilio` | **Date**: 2026-12-04

> **Estado de ejecución**: bloqueado. El repositorio no tiene stack de aplicación (TDR-01), motor de
> datos (TDR-02), topología (TDR-03) ni mockups (TDR-08). Los comandos concretos se registran cuando
> esas decisiones se aprueben. Este documento define las validaciones que la implementación MUST
> satisfacer y cómo comprobarlas.

## Prerrequisitos

- Stack, motor de datos y herramientas de prueba aprobados (TDR-01, TDR-02).
- Mockups finales disponibles (TDR-08).
- Decisiones funcionales que afectan la validación resueltas: PF-01 descuento, PF-02 domicilio y
  total, PF-03 estados, PF-05 factura. Para las validaciones de "pendiente", se prueba el
  comportamiento actual documentado.
- Catálogo de prueba determinista con categorías, marcas, formas farmacéuticas, descuentos,
  productos disponibles y al menos un producto no disponible.
- Un usuario administrador de prueba y un medio de autenticación definido (TDR-04).
- HTTPS o entorno local seguro para desarrollo.

## Comandos pendientes

Sustituir cuando TDR-01/TDR-02 se aprueben:

| Acción | Comando |
|--------|---------|
| Instalar dependencias | `<pendiente TDR-01>` |
| Preparar base de datos y datos de prueba | `<pendiente TDR-02>` |
| Ejecutar la aplicación en desarrollo | `<pendiente TDR-01/TDR-03>` |
| Ejecutar pruebas unitarias | `<pendiente TDR-01>` |
| Ejecutar pruebas de integración | `<pendiente TDR-01/TDR-02>` |
| Ejecutar pruebas de contrato | `<pendiente TDR-03>` |
| Ejecutar pruebas extremo a extremo | `<pendiente TDR-01/TDR-03>` |

## Escenarios de validación manual

### VS-01: Catálogo visible

1. Abrir la aplicación como cliente y entrar al catálogo.
2. Verificar que se muestran tarjetas con imagen, nombre y precio.
3. Verificar que los productos marcados como no disponibles no aparecen.

**Resultado esperado**: catálogo con productos disponibles y campos visibles; sin errores.

### VS-02: Búsqueda por nombre y marca

1. Buscar parte de un nombre sin tildes y con mayúsculas distintas.
2. Buscar parte de una marca.

**Resultado esperado**: coincidencias parciales sin distinguir mayúsculas, minúsculas ni tildes.

### VS-03: Filtros combinados

1. Seleccionar categoría, rango de precio, descuento mínimo, marca y forma farmacéutica.
2. Combinar al menos tres criterios.
3. Limpiar los filtros.

**Resultado esperado**: solo productos que cumplen todos los criterios; al limpiar, vuelve el
catálogo completo. Un rango inválido muestra error y no se aplica.

### VS-04: Sin resultados

1. Buscar un texto inexistente o aplicar filtros sin coincidencias.

**Resultado esperado**: mensaje en español, sin errores técnicos y con opción de limpiar criterios.

### VS-05: Carrito y cantidades

1. Agregar un producto y verificar cantidad 1.
2. Agregar el mismo producto y verificar que la cantidad aumenta sin duplicar la línea.
3. Cambiar la cantidad por un entero positivo y verificar subtotal y valor de productos.
4. Intentar cantidades 0, negativa, decimal y texto.
5. Eliminar una línea y verificar los totales.

**Resultado esperado**: líneas sin duplicados; cálculos consistentes; cantidades inválidas
rechazadas con mensaje junto al campo y sin alterar la cantidad anterior.

### VS-06: Validación de datos de entrega

1. Intentar enviar con carrito vacío.
2. Completar solo espacios en blanco en campos obligatorios.
3. Ingresar un teléfono con letras, menos de 7 dígitos o más de 15.
4. Superar los 500 caracteres en observaciones.

**Resultado esperado**: envío bloqueado; mensajes en español por campo; el carrito no se modifica.

### VS-07: Creación y confirmación de pedido

1. Completar un pedido válido y enviarlo.
2. Verificar la confirmación con número de pedido y el carrito vacío.
3. Consultar el pedido como administrador.

**Resultado esperado**: un solo pedido creado con los datos, cantidades y precios confirmados; el
valor de productos es la suma de subtotales; costo de envío y total se muestran como pendientes si
D-02 no está aprobado.

### VS-08: Duplicados por reintento

1. Simular doble envío o repetición de la solicitud con la misma clave de idempotencia y el mismo
   contenido.
2. Repetir con la misma clave y contenido distinto.

**Resultado esperado**: el primer caso devuelve el mismo pedido sin duplicar; el segundo se rechaza
con conflicto de idempotencia y mensaje en español.

### VS-09: Cambio de precio o disponibilidad

1. Agregar un producto al carrito.
2. Cambiar el precio o marcarlo no disponible en los datos de prueba antes de enviar.
3. Intentar confirmar el pedido.

**Resultado esperado**: el servidor rechaza la creación, informa el cambio y muestra el resumen
actualizado; no se registra un pedido con datos inconsistentes.

### VS-10: Recepción y detalle administrativo

1. Abrir la lista de pedidos como administrador.
2. Verificar número, fecha y hora, nombre, estado y valor de productos.
3. Abrir el detalle.
4. Verificar datos del cliente, artículos, cantidades, precios unitarios, subtotales, observaciones
   y resumen de valores.
5. Abrir un pedido sin observaciones y uno inexistente.

**Resultado esperado**: lista ordenada del más reciente al más antiguo; detalle completo; "Sin
observaciones" cuando corresponda; mensaje de no encontrado sin revelar otros pedidos.

### VS-11: Control de acceso

1. Intentar abrir `/admin/orders` y un detalle sin sesión de administrador.
2. Intentar con un rol distinto.

**Resultado esperado**: acceso denegado en el servidor, mensaje en español y sin datos de pedidos.

### VS-12: Estado pendiente de definición

1. Abrir el detalle de un pedido como administrador.
2. Intentar actualizar el estado sin reglas aprobadas.
3. Verificar contacto e impresión.

**Resultado esperado**: actualización deshabilitada con explicación; no se inventan estados;
contacto e impresión disponibles con los datos del pedido.

### VS-13: Factura imprimible

1. Abrir la impresión de un pedido con datos completos.
2. Verificar número, fecha, cliente, artículos, cantidades, precios, subtotales y resumen.
3. Verificar un pedido con costo de envío y total pendientes.
4. Revisar que la etiqueta sea "Resumen de pedido" mientras PF-05 no esté aprobado.

**Resultado esperado**: documento imprimible completo; valores pendientes visibles como tales; sin
datos de otros pedidos.

### VS-14: Experiencia responsiva y estados

1. Probar el catálogo, carrito, checkout, lista y detalle en los tamaños de pantalla aprobados.
2. Provocar carga lenta y error de red.
3. Verificar textos en español y navegación por teclado.

**Resultado esperado**: diseño usable y consistente en los tamaños soportados; estados de carga,
vacío y error claros; foco y etiquetas accesibles; sin textos en otro idioma.

## Pruebas automatizadas esperadas

| Nivel | Cobertura mínima |
|-------|------------------|
| Unidad | Dinero, subtotal, valor de productos, total con/sin envío; validadores; búsqueda normalizada; política de estados cuando exista. |
| Integración | Filtros combinados; creación transaccional; idempotencia; revalidación de precio/disponibilidad; lista/detalle; autorización. |
| Contrato | Esquemas de solicitud/respuesta; dinero entero; error por campo; conflictos; valores nulos de envío/total. |
| Extremo a extremo | VS-01 a VS-14 en los flujos P1 a P4; textos en español; estados de carga/error; responsividad. |

Cada historia de usuario MUST tener pruebas que cubran su flujo exitoso, casos límite y
validaciones de error, conforme a la constitución.

## Criterios de salida

- [ ] VS-01 a VS-14 ejecutados con el resultado esperado.
- [ ] Pruebas unitarias, de integración, de contrato y E2E en verde.
- [ ] 0 pedidos inválidos aceptados (SC-005).
- [ ] 100% de consistencia de subtotales y valor de productos (SC-006).
- [ ] Valores de envío y total mostrados como pendientes cuando no exista regla aprobada.
- [ ] Sin datos personales en logs, errores ni respuestas no autorizadas.
- [ ] Textos visibles en español y diseño usable en los tamaños de pantalla aprobados.

## Referencias

- Especificación: [spec.md](./spec.md)
- Plan: [plan.md](./plan.md)
- Modelo de datos: [data-model.md](./data-model.md)
- Contratos: [contracts/interface-contracts.md](./contracts/interface-contracts.md)
- Investigación y decisiones pendientes: [research.md](./research.md)
