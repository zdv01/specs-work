# Interface Contracts: Pedidos a domicilio DroPharma

**Feature**: `001-pedidos-domicilio` | **Date**: 2026-12-04

> **Estado**: contratos **lógicos**, independientes del transporte. La topología full-stack o
> frontend/backend separado y el enlace HTTP/RPC/server actions están pendientes (TDR-03). Las rutas
> HTTP de este documento son un binding de referencia, no una decisión tecnológica. Si el stack
> aprobado usa otro transporte, se conservan operaciones, esquemas, errores, validaciones,
> idempotencia y control de acceso.

## Convenciones

- **Formato**: JSON para datos; fechas ISO 8601 en UTC; dinero como entero en unidad mínima y campo
  `moneda` separado. La interfaz formatea los valores para mostrarlos.
- **Nombres**: campos en español, coherentes con [data-model.md](../data-model.md).
- **Autoridad**: el cliente envía referencias de producto y cantidades; **nunca** precios,
  subtotales ni totales autoritativos. El servidor los calcula.
- **Errores**: sobre común `{ "error": { "codigo", "mensaje", "campos"? } }`; `mensaje` siempre en
  español y sin datos personales ni detalles técnicos.
- **PII**: las respuestas administrativas contienen datos personales solo para el rol autorizado;
  los errores y logs no los incluyen.
- **Paginación**: `pagina` (entero ≥ 1) y `tamanoPagina` (entero ≥ 1, máximo a definir); respuesta
  con `total` y `pagina`.

## Sobre de error

```json
{
  "error": {
    "codigo": "VALIDACION",
    "mensaje": "Revisa los campos señalados.",
    "campos": [
      { "campo": "telefono", "mensaje": "El teléfono debe tener entre 7 y 15 dígitos." }
    ]
  }
}
```

| Código | HTTP de referencia | Uso |
|--------|--------------------|-----|
| `VALIDACION` | 422 | Datos inválidos; incluye errores por campo. |
| `SOLICITUD_INVALIDA` | 400 | Cuerpo o parámetros mal formados. |
| `NO_AUTENTICADO` | 401 | Falta sesión de administrador. |
| `NO_AUTORIZADO` | 403 | Rol sin permiso. |
| `NO_ENCONTRADO` | 404 | Pedido inexistente. |
| `PRODUCTO_NO_DISPONIBLE` | 409 | Un producto del carrito dejó de estar disponible. |
| `PRECIO_CAMBIADO` | 409 | El precio vigente difiere del mostrado; se devuelve el resumen actualizado. |
| `IDEMPOTENCIA_CONFLICTO` | 409 | Misma clave con contenido distinto. |
| `ESTADOS_NO_CONFIGURADOS` | 409 | No hay catálogo de estados/transiciones aprobado (D-07). |
| `TRANSICION_INVALIDA` | 409 | Transición no permitida (solo cuando D-07 exista). |
| `ERROR_INTERNO` | 500 | Fallo no esperado; mensaje genérico en español. |

## Autenticación y autorización

- No hay cuentas de cliente en el alcance actual (D-04 pendiente).
- Todas las operaciones `/admin/*` requieren una sesión autenticada con rol administrador,
  verificada en el servidor en cada solicitud.
- La interfaz puede ocultar enlaces, pero la autorización no depende de ello.
- El mecanismo de autenticación (sesión, token u otro) está pendiente (TDR-04). Las contraseñas, si
  existen, se almacenan con hash seguro y sal; nunca en texto plano.
- La transmisión debe ser HTTPS (TDR-09).

## Catálogo (cliente)

### Operación: Listar productos

`GET /catalog/products`

| Parámetro | Tipo | Regla |
|-----------|------|-------|
| `q` | texto | Búsqueda parcial por nombre o marca; sin distinguir mayúsculas, minúsculas ni tildes. |
| `categoriaId` | identificador | Categoría existente. |
| `precioMin` | entero | Unidad mínima; ≥ 0. |
| `precioMax` | entero | Unidad mínima; ≥ 0; ≥ `precioMin` si ambos existen. |
| `descuentoMin` | decimal | 0 a 100. |
| `marca` | texto | Marca exacta. |
| `formaFarmaceutica` | texto | Forma exacta. |
| `pagina` | entero | ≥ 1; por defecto 1. |
| `tamanoPagina` | entero | ≥ 1; máximo a definir. |

Comportamiento: devuelve solo productos `disponible = true`. Los filtros se combinan con AND. Un
rango inválido responde `VALIDACION`.

Respuesta `200`:

```json
{
  "items": [
    {
      "id": "prd_123",
      "nombre": "Acetaminofén 500 mg",
      "marca": "Genfar",
      "categoriaId": "cat_analgesicos",
      "formaFarmaceutica": "Tableta",
      "precio": 500000,
      "descuentoPorcentaje": 10,
      "imagenUrl": "https://.../acetaminofen.png",
      "disponible": true
    }
  ],
  "total": 1,
  "pagina": 1,
  "moneda": "COP"
}
```

Notas:
- `precio` está en unidad mínima (500000 = 5.000 COP si la unidad es centavo).
- `descuentoPorcentaje` es informativo para filtrar; no se aplica al precio hasta PF-01.
- `imagenUrl` puede ser nulo; la interfaz muestra un marcador de posición.

### Operación: Listar categorías

`GET /catalog/categories` → `200`

```json
{
  "items": [
    { "id": "cat_analgesicos", "nombre": "Analgésicos" }
  ]
}
```

### Operación: Opciones de filtro

`GET /catalog/filter-options` → `200`

```json
{
  "marcas": ["Genfar", "Bayer"],
  "formasFarmaceuticas": ["Tableta", "Jarabe"],
  "precioMinimo": 0,
  "precioMaximo": 15000000
}
```

Las opciones se calculan sobre productos disponibles. Si no se implementa el rango, se omiten esos
campos; no se inventan valores.

## Pedidos (cliente)

### Operación: Crear pedido

`POST /orders`

Cabecera obligatoria: `Idempotency-Key: <uuid>` (generada por el cliente; único por intento lógico).

Solicitud:

```json
{
  "cliente": {
    "nombre": "María Gómez",
    "telefono": "3001234567"
  },
  "entrega": {
    "direccion": "Calle 10 # 5-20",
    "ciudad": "Villamaría",
    "barrio": "Centro"
  },
  "observaciones": "Timbre azul",
  "items": [
    { "productoId": "prd_123", "cantidad": 2 }
  ]
}
```

Reglas de la solicitud:
- No se aceptan precios, subtotales, totales, estado ni número de pedido enviados por el cliente.
- `items` debe tener al menos una línea; `cantidad` entero > 0; un producto no puede repetirse.
- Nombre, teléfono, dirección, ciudad y barrio obligatorios; no vacíos.
- Teléfono solo dígitos, 7 a 15 caracteres (D-14).
- Observaciones máximo 500 caracteres (D-14).
- El servidor verifica existencia y disponibilidad de cada producto y recarga su precio vigente.
- El servidor calcula subtotales y `valorProductos` con el módulo único de dinero.
- `costoEnvio` y `total` son nulos mientras D-02/PF-02 no esté aprobado.

Respuesta `201`:

```json
{
  "pedidoId": "ord_123",
  "numero": "DP-000123",
  "fechaHora": "2026-12-04T15:30:00Z",
  "estadoCodigo": null,
  "cliente": {
    "nombre": "María Gómez",
    "telefono": "3001234567"
  },
  "entrega": {
    "direccion": "Calle 10 # 5-20",
    "ciudad": "Villamaría",
    "barrio": "Centro"
  },
  "observaciones": "Timbre azul",
  "items": [
    {
      "productoId": "prd_123",
      "nombreProducto": "Acetaminofén 500 mg",
      "precioUnitario": 500000,
      "cantidad": 2,
      "subtotal": 1000000
    }
  ],
  "valorProductos": 1000000,
  "costoEnvio": null,
  "total": null,
  "moneda": "COP"
}
```

Conflictos:
- Producto no disponible → `409 PRODUCTO_NO_DISPONIBLE` con `productos` afectados.
- Precio distinto al mostrado → `409 PRECIO_CAMBIADO` con el resumen actualizado; el cliente debe
  revisar y reenviar con una nueva clave de idempotencia.
- Misma `Idempotency-Key` y mismo contenido → `200` con el pedido ya creado (no duplica).
- Misma clave y contenido distinto → `409 IDEMPOTENCIA_CONFLICTO`.

Errores de validación → `422 VALIDACION` con `campos`.

### Operación: Consultar confirmación

`GET /orders/{numero}` (solo datos de confirmación, sin exponer pedidos de terceros)

La confirmación se muestra inmediatamente después de crear el pedido. Si se consulta por número, el
sistema debe impedir el acceso a pedidos ajenos. Mientras no exista identidad de cliente (D-04), se
recomienda no exponer una consulta pública por número; la confirmación se entrega en la respuesta de
creación y se conserva solo en la sesión de navegación. Esta restricción evita adivinar números de
pedido.

## Administración

### Operación: Listar pedidos

`GET /admin/orders?estado=<codigo>&pagina=1&tamanoPagina=20`

Requiere rol administrador. Orden por `fechaHora` descendente.

Respuesta `200`:

```json
{
  "items": [
    {
      "pedidoId": "ord_123",
      "numero": "DP-000123",
      "fechaHora": "2026-12-04T15:30:00Z",
      "clienteNombre": "María Gómez",
      "estadoCodigo": null,
      "valorProductos": 1000000,
      "costoEnvio": null,
      "total": null,
      "moneda": "COP"
    }
  ],
  "total": 1,
  "pagina": 1
}
```

`estadoCodigo` nulo se presenta como "Pendiente de definición". El filtro por estado queda
deshabilitado hasta D-07.

### Operación: Consultar detalle

`GET /admin/orders/{pedidoId}` → `200`

```json
{
  "pedidoId": "ord_123",
  "numero": "DP-000123",
  "fechaHora": "2026-12-04T15:30:00Z",
  "cliente": {
    "nombre": "María Gómez",
    "telefono": "3001234567"
  },
  "entrega": {
    "direccion": "Calle 10 # 5-20",
    "ciudad": "Villamaría",
    "barrio": "Centro"
  },
  "observaciones": "Timbre azul",
  "estadoCodigo": null,
  "items": [
    {
      "productoId": "prd_123",
      "nombreProducto": "Acetaminofén 500 mg",
      "precioUnitario": 500000,
      "cantidad": 2,
      "subtotal": 1000000
    }
  ],
  "valorProductos": 1000000,
  "costoEnvio": null,
  "total": null,
  "moneda": "COP"
}
```

- Sin observaciones → `observaciones: null`; la interfaz muestra "Sin observaciones".
- Pedido inexistente → `404 NO_ENCONTRADO` sin revelar otros pedidos.
- Sin rol → `403 NO_AUTORIZADO`.

### Operación: Actualizar estado

`PATCH /admin/orders/{pedidoId}/status`

```json
{ "estadoCodigo": "<codigo-aprobado>" }
```

Estado actual: **deshabilitada**. Sin catálogo de estados/transiciones aprobado (D-07), responde
`409 ESTADOS_NO_CONFIGURADOS` y no modifica el pedido. Cuando D-07 se apruebe, debe validar la
transición permitida, actualizar `estadoCodigo`, incrementar `version` y conservar el estado anterior
si se rechaza (`409 TRANSICION_INVALIDA`). No se definen códigos de estado en este contrato.

### Operación: Obtener factura imprimible

`GET /admin/orders/{pedidoId}/invoice`

Representación de referencia: documento HTML imprimible (si el transporte es HTTP) o vista
equivalente del stack. Contenido mínimo:

- Número y fecha/hora del pedido.
- Nombre, dirección, ciudad, barrio y teléfono del cliente.
- Artículos con nombre, cantidad, precio unitario y subtotal.
- Valor de productos; costo de envío y total si están definidos; si no, "Pendiente de definición".
- Observaciones y estado.
- Etiqueta "Resumen de pedido" mientras PF-05 no defina requisitos fiscales.

Requiere rol administrador. No incluye datos de otros pedidos.

### Operación: Datos para contacto

No se crea un servicio externo ni una integración de mensajería. La interfaz usa el
`cliente.telefono` del detalle del pedido para iniciar el contacto con el mecanismo del dispositivo.
El servidor solo debe entregar el teléfono al rol autorizado.

## Contratos de interfaz (pantallas)

| Pantalla | Estados obligatorios | Validaciones visibles |
|----------|----------------------|-----------------------|
| Catálogo | Cargando, con resultados, sin resultados, error con reintento. | Rango de precio inválido. |
| Carrito | Con líneas, vacío. | Cantidad entera positiva; errores junto al campo. |
| Checkout | Formulario, enviando, error de validación, conflicto de precio/disponibilidad. | Campos obligatorios, teléfono, observaciones, carrito no vacío. |
| Confirmación | Pedido creado con número. | No permite reenviar el mismo pedido. |
| Lista administrativa | Cargando, con pedidos, sin pedidos, acceso denegado, error con reintento. | No aplica. |
| Detalle administrativo | Cargando, completo, no encontrado, acceso denegado. | No aplica. |
| Estado | Deshabilitado con explicación (D-07) o selector cuando exista. | Transición permitida. |
| Factura imprimible | Lista para imprimir; valores pendientes visibles. | No aplica. |

## Reglas de consistencia entre capas

- La interfaz no calcula totales autoritativos; puede mostrar los del resumen del servidor.
- Los campos de dinero siempre viajan como enteros y se formatean solo para presentación.
- Los errores de validación usan los mismos códigos de campo en interfaz, aplicación y contrato.
- Cualquier cambio futuro de contrato debe reflejarse en la especificación, el modelo de datos y las
  pruebas de contrato.
