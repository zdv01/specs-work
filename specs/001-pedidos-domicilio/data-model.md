# Data Model: Pedidos a domicilio DroPharma

**Feature**: `001-pedidos-domicilio` | **Date**: 2026-12-04

> **Estado**: modelo lógico relacional. El motor de base de datos no está definido (TDR-02). Los
> tipos físicos, índices y migraciones se ajustarán al motor aprobado sin cambiar las entidades,
> relaciones ni reglas. El dinero usa enteros en la unidad mínima de la moneda; no se usa punto
> flotante.

## Convenciones

- **Identificadores**: opacos y únicos (UUID o equivalente generado por la aplicación/base). El tipo
  físico queda sujeto a TDR-02.
- **Fechas**: instantes en UTC; la interfaz los presenta en la zona horaria del proyecto.
- **Dinero**: entero en unidad mínima (por ejemplo, centavos de COP). Siempre acompañado de
  `moneda` (ISO 4217). La moneda por defecto es COP, sujeta a D-12/PF-06.
- **Porcentajes**: valor decimal entre 0 y 100, no es dinero.
- **Textos**: se almacenan sin recortar espacios internos; la validación rechaza cadenas vacías o
  compuestas solo por espacios.
- **Eliminación**: no se define borrado físico ni retención hasta D-13. Los pedidos y sus líneas
  conservan instantáneas para trazabilidad.

## Diagrama de entidades

```mermaid
erDiagram
    CATEGORIA ||--o{ PRODUCTO : agrupa
    CLIENTE ||--o{ PEDIDO : realiza
    PEDIDO ||--|{ PEDIDO_ITEM : contiene
    PRODUCTO ||--o{ PEDIDO_ITEM : referencia

    CATEGORIA {
        id categoria_id PK
        string nombre UK
        datetime creado_en
        datetime actualizado_en
    }

    PRODUCTO {
        id producto_id PK
        string nombre
        string marca
        id categoria_id FK
        string forma_farmaceutica
        integer precio
        decimal descuento_porcentaje
        string imagen_ref
        boolean disponible
        datetime creado_en
        datetime actualizado_en
    }

    CLIENTE {
        id cliente_id PK
        string nombre
        string telefono
        datetime creado_en
    }

    PEDIDO {
        id pedido_id PK
        string numero UK
        id cliente_id FK
        string nombre_contacto
        string telefono_contacto
        string direccion_entrega
        string ciudad
        string barrio
        string observaciones
        datetime fecha_hora
        string estado_codigo
        integer valor_productos
        integer costo_envio
        integer total
        string moneda
        string idempotency_key UK
        integer version
    }

    PEDIDO_ITEM {
        id pedido_item_id PK
        id pedido_id FK
        id producto_id FK
        string nombre_producto
        integer precio_unitario
        integer cantidad
        integer subtotal
        decimal descuento_porcentaje
    }
```

## Entidades

### Categoria

Agrupación del catálogo usada para consultar productos.

| Campo | Tipo lógico | Reglas |
|-------|-------------|--------|
| `id` | identificador | PK, obligatorio, inmutable. |
| `nombre` | texto | Obligatorio, no vacío, único, longitud máxima a definir con UI. |
| `creado_en` | instante UTC | Obligatorio. |
| `actualizado_en` | instante UTC | Obligatorio. |

Relaciones: una categoría tiene muchos productos; un producto pertenece a una categoría.

### Producto

Artículo del catálogo. La disponibilidad es un atributo administrado, **no** existencias en tiempo
real ni una reserva.

| Campo | Tipo lógico | Reglas |
|-------|-------------|--------|
| `id` | identificador | PK, obligatorio, inmutable. |
| `nombre` | texto | Obligatorio, no vacío. |
| `marca` | texto | Obligatorio, no vacío; se usa en búsqueda y filtro. |
| `categoria_id` | identificador | FK a `Categoria`, obligatorio. |
| `forma_farmaceutica` | texto | Obligatorio, no vacío; se usa en filtro. |
| `precio` | entero (unidad mínima) | Mayor o igual a 0. Es el precio mostrado y usado mientras PF-01 no se apruebe. |
| `descuento_porcentaje` | decimal | Entre 0 y 100; se usa para filtrar. No se aplica al precio hasta aprobar PF-01. |
| `imagen_ref` | texto | Referencia de imagen; puede ser nula si falta el recurso (se muestra marcador de posición). Almacenamiento pendiente TDR-06. |
| `disponible` | booleano | Solo los productos disponibles se muestran y se pueden pedir. |
| `creado_en` | instante UTC | Obligatorio. |
| `actualizado_en` | instante UTC | Obligatorio. |

Relaciones: un producto pertenece a una categoría y puede aparecer en muchas líneas de pedido. No se
elimina un producto referenciado por pedidos; se marca no disponible.

Índices candidatos (se confirman con TDR-02/TDR-07): `disponible`, `categoria_id`, `marca`,
`forma_farmaceutica`, `precio`, `descuento_porcentaje` y un índice de búsqueda por `nombre`/`marca`
normalizados sin tildes.

### Cliente

Persona que realiza el pedido. En el alcance actual **no hay cuenta ni autenticación de cliente**
(D-04 pendiente). Se registra un cliente por pedido; no se deduplica por teléfono ni se asume
identidad única. Si D-04 se aprueba, esta entidad podrá evolucionar a una cuenta.

| Campo | Tipo lógico | Reglas |
|-------|-------------|--------|
| `id` | identificador | PK, obligatorio. |
| `nombre` | texto | Obligatorio, no vacío. |
| `telefono` | texto | Obligatorio; solo dígitos; 7 a 15 caracteres (D-14). |
| `creado_en` | instante UTC | Obligatorio. |

Relaciones: un cliente puede tener muchos pedidos. No se almacenan correo, fecha de nacimiento,
documento ni otros datos no requeridos (FR-038).

### Pedido

Solicitud de entrega creada por un cliente.

| Campo | Tipo lógico | Reglas |
|-------|-------------|--------|
| `id` | identificador | PK, obligatorio, inmutable. |
| `numero` | texto | Único, inmutable, generado por el servidor; se muestra al cliente. Formato pendiente de implementación, no es regla de negocio. |
| `cliente_id` | identificador | FK a `Cliente`, obligatorio. |
| `nombre_contacto` | texto | Instantánea del nombre al crear el pedido; obligatorio. |
| `telefono_contacto` | texto | Instantánea del teléfono; obligatorio; 7 a 15 dígitos; se usa para contactar. |
| `direccion_entrega` | texto | Obligatorio, no vacío. |
| `ciudad` | texto | Obligatorio, no vacío. |
| `barrio` | texto | Obligatorio, no vacío. |
| `observaciones` | texto | Opcional; máximo 500 caracteres; nulo o vacío se muestra como "sin observaciones". |
| `fecha_hora` | instante UTC | Obligatorio, generado al crear. |
| `estado_codigo` | texto | Opcional. **Sin estados ni transiciones definidas** hasta D-07/PF-03. Nulo significa "pendiente de definición". |
| `valor_productos` | entero (unidad mínima) | Calculado por el servidor; igual a la suma de subtotales; mayor o igual a 0. |
| `costo_envio` | entero (unidad mínima) | Nulo mientras D-02/PF-02 no esté aprobado. No se inventa. |
| `total` | entero (unidad mínima) | Nulo mientras el costo de envío sea nulo. Si existe, igual a `valor_productos + costo_envio`. |
| `moneda` | texto ISO 4217 | Obligatorio; COP por defecto, sujeto a D-12. |
| `idempotency_key` | texto | Único; obligatorio; generado por el cliente para evitar duplicados. |
| `version` | entero | Control de concurrencia para actualizaciones; inicia en 1. |

Relaciones: un pedido pertenece a un cliente y tiene una o más líneas de pedido. Un pedido no puede
quedar sin líneas.

**Invariantes**:

- `valor_productos = Σ(subtotal de líneas)`.
- `subtotal = precio_unitario × cantidad`.
- Si `costo_envio` es nulo, `total` es nulo; si no, `total = valor_productos + costo_envio`.
- `cantidad` es entero mayor que 0.
- `precio_unitario` es entero mayor o igual a 0.
- No puede existir más de una línea para el mismo producto en el mismo pedido.
- El pedido conserva la instantánea de nombre, teléfono, precio y nombre del producto aunque el
  catálogo cambie después.

### PedidoItem

Línea de un pedido con la instantánea del producto al momento de la creación.

| Campo | Tipo lógico | Reglas |
|-------|-------------|--------|
| `id` | identificador | PK, obligatorio. |
| `pedido_id` | identificador | FK a `Pedido`, obligatorio; eliminación en cascada solo dentro de la creación transaccional; no se borran líneas de pedidos existentes. |
| `producto_id` | identificador | FK a `Producto`, obligatorio; el producto no se elimina mientras tenga pedidos. |
| `nombre_producto` | texto | Instantánea del nombre; obligatorio. |
| `precio_unitario` | entero (unidad mínima) | Instantánea del precio vigente al crear; mayor o igual a 0. |
| `cantidad` | entero | Mayor que 0. |
| `subtotal` | entero (unidad mínima) | Igual a `precio_unitario × cantidad`; mayor o igual a 0. |
| `descuento_porcentaje` | decimal | Instantánea del porcentaje informativo; entre 0 y 100. No altera el subtotal hasta PF-01. |

Restricción única: `(pedido_id, producto_id)`.

### Entidades reservadas, no implementadas

- **EstadoPedido**: catálogo de estados y transiciones. No se crea ni se implementa hasta D-07.
- **ReglaDomicilio**: configuración de costo y cobertura. No se implementa hasta D-02/D-03.
- **Sede** e **InventarioSede**: no se modelan ni implementan hasta que se aprueben las reglas de
  inventario por sede (D-10). La disponibilidad actual es el atributo `Producto.disponible`.
- **HistorialEstado**: no se implementa hasta definir los estados y su auditoría (D-07).

## Relaciones y cardinalidades

| Relación | Cardinalidad | Regla |
|----------|--------------|-------|
| Categoria → Producto | 1 a muchos | Todo producto tiene categoría. |
| Cliente → Pedido | 1 a muchos | Todo pedido tiene cliente. |
| Pedido → PedidoItem | 1 a muchos (mínimo 1) | Todo pedido tiene al menos una línea. |
| Producto → PedidoItem | 1 a muchos | Un producto puede estar en muchos pedidos; una sola línea por pedido. |

## Reglas de validación por capa

| Regla | Interfaz | Aplicación / dominio | Persistencia |
|-------|----------|----------------------|--------------|
| Nombre, dirección, ciudad y barrio obligatorios y no vacíos | Sí | Sí | Restricción NOT NULL/CHECK. |
| Teléfono solo dígitos, 7 a 15 caracteres | Sí | Sí | Restricción de longitud. |
| Observaciones máximo 500 | Sí | Sí | Restricción de longitud. |
| Al menos una línea en el pedido | Sí | Sí | Restricción de pedido con líneas (aplicación). |
| Cantidad entera positiva | Sí | Sí | CHECK > 0. |
| Producto disponible | Al mostrar | Sí, al crear | No aplica como CHECK estático. |
| Rango de precio válido y mínimo ≤ máximo | Sí | Sí | No aplica. |
| Descuento entre 0 y 100 | Sí | Sí | CHECK. |
| Precio y subtotal no negativos | No | Sí | CHECK. |
| `subtotal = precio_unitario × cantidad` | Informativo | Sí, cálculo autoritativo | Verificación/CHECK cuando el motor lo permita. |
| `valor_productos = Σ subtotales` | Informativo | Sí | Verificación/CHECK cuando el motor lo permita. |
| `total = valor_productos + costo_envio` solo si el costo existe | Informativo | Sí | Verificación. |
| Idempotencia de creación | No | Sí | Índice único. |
| Rol administrador | Ocultar/mostrar | Sí, autorización | No aplica. |

## Transiciones de estado

No definidas. `estado_codigo` permanece nulo y la interfaz muestra "pendiente de definición". No se
crea un enum, tabla de estados ni transiciones hasta que D-07/PF-03 se apruebe. Cuando se apruebe,
se agregará:

- Catálogo de estados con código y etiqueta en español.
- Política de transiciones permitidas.
- Registro de cambios con fecha, hora y administrador, si se requiere auditoría.
- Validación de concurrencia con `version`.

## Consultas principales

| Consulta | Filtros / orden | Datos devueltos |
|----------|-----------------|-----------------|
| Catálogo | `q`, `categoria_id`, `precio_min`, `precio_max`, `descuento_min`, `marca`, `forma_farmaceutica`, solo disponibles; paginado. | Tarjetas con id, nombre, marca, precio, descuento, imagen y disponibilidad. |
| Opciones de filtro | Catálogo disponible. | Categorías, marcas y formas farmacéuticas distintas; rango de precios si se calcula. |
| Pedido por número/id | Número o id. | Pedido, cliente, líneas y valores. |
| Lista administrativa | Estado opcional; orden por `fecha_hora` descendente; paginado. | Número, fecha, nombre del cliente, estado, valor de productos, total y moneda. |

## Privacidad y datos personales

- Datos personales: `Cliente.nombre`, `Cliente.telefono`, `Pedido.nombre_contacto`,
  `Pedido.telefono_contacto`, `Pedido.direccion_entrega`, `Pedido.ciudad`,
  `Pedido.barrio`, `Pedido.observaciones` (puede contener datos del cliente).
- No se almacenan correo, documento, fecha de nacimiento ni datos de pago.
- El administrador solo accede a pedidos y datos necesarios para gestionarlos.
- Los datos personales no se escriben en logs, trazas ni mensajes de error.
- La retención queda pendiente (D-13); no se define borrado automático.
- La sesión del administrador debe ser segura y el acceso a datos debe verificar el rol en el
  servidor, no solo ocultar la interfaz.
