# TP Intermedio: diseño del modelo de datos

Curso: Backend Developer, Centro de e-Learning UTN BA
Proyecto: TechStore, e-commerce de tecnologia

## 1. Elección del dominio

TechStore es una tienda online de tecnologia (notebooks, celulares, perifericos, componentes de PC, etc) donde los clientes navegan el catalogo y hacen pedidos, y los administradores gestionan los productos, las categorias y el estado de los pedidos.

Hay dos tipos de usuario. Los clientes se registran, buscan productos, filtran por categoria y hacen pedidos. Los administradores cargan y editan productos, crean categorias y van cambiando el estado de cada pedido (pendiente, enviado, entregado, etc).

### Colecciones del modelo

| Colección | Rol en la consigna | Descripción |
|---|---|---|
| `usuarios` | Usuarios | Las personas que usan el sistema. Tienen un campo `rol` que puede ser `"admin"` o `"cliente"`. |
| `productos` | Entidad principal | El catalogo de la tienda. Cada producto pertenece a una categoria. |
| `categorias` | Entidad referenciada | Agrupan los productos (Notebooks, Celulares, Perifericos...). Van en una coleccion aparte y el producto guarda el `ObjectId` de su categoria. |
| `pedidos` | Colección adicional | Las compras de los clientes. Cada pedido guarda el `ObjectId` del usuario que lo hizo. |

Relaciones:

- Categoria 1:N Productos. Una categoria tiene muchos productos y cada producto pertenece a una sola categoria.
- Usuario 1:N Pedidos. Un cliente puede hacer muchos pedidos y cada pedido es de un solo usuario.

## 2. Diagrama del modelo

El diagrama esta hecho en Mermaid, asi que GitHub lo muestra directo al abrir este archivo. PK es la clave primaria (`_id`), FK un campo que guarda el `ObjectId` de otra coleccion y UK un campo que no se puede repetir.

```mermaid
erDiagram
    categorias ||--o{ productos : "agrupa (1:N)"
    usuarios ||--o{ pedidos : "hace (1:N)"
    usuarios ||--o{ productos : "admin que lo cargo (1:N)"
    productos }o--o{ pedidos : "items[].producto (N:M)"

    usuarios {
        ObjectId _id PK
        String nombre
        String apellido
        String email UK
        String password "hash, nunca en texto plano"
        String rol "admin | cliente"
        String telefono
        Object direccion "embebido"
        Boolean activo
        Date createdAt
        Date updatedAt
    }

    categorias {
        ObjectId _id PK
        String nombre UK
        String slug UK
        String descripcion
        Boolean activa
        Date createdAt
        Date updatedAt
    }

    productos {
        ObjectId _id PK
        String nombre
        String slug UK
        String descripcion
        String marca
        Number precio
        Number stock
        ObjectId categoria FK "ref categorias, obligatorio"
        ObjectId creadoPor FK "ref usuarios (admin)"
        Array imagenes "lista de URLs"
        Object especificaciones "embebido"
        Boolean activo
        Date createdAt
        Date updatedAt
    }

    pedidos {
        ObjectId _id PK
        ObjectId usuario FK "ref usuarios, obligatorio"
        Array items "embebidos"
        Number total
        String estado "pendiente | pagado | enviado | entregado | cancelado"
        Object direccionEnvio "embebido"
        Date createdAt
        Date updatedAt
    }
```

### Relaciones

| Relación | Cardinalidad | Cómo se guarda |
|---|---|---|
| Categoria y Productos | 1:N | `productos.categoria` guarda el `ObjectId` de la categoria. Es la referencia obligatoria de la consigna. |
| Usuario y Pedidos | 1:N | `pedidos.usuario` guarda el `ObjectId` del cliente que compro. |
| Usuario (admin) y Productos | 1:N | `productos.creadoPor` guarda el `ObjectId` del admin que cargo el producto. |
| Productos y Pedidos | N:M | Cada elemento de `pedidos.items` guarda el `ObjectId` del producto. Un pedido puede tener varios productos y un producto puede estar en muchos pedidos. |

### Campos embebidos

Estos objetos no son colecciones, viven adentro del documento padre:

| Campo | Dónde está | Estructura |
|---|---|---|
| `direccion` | `usuarios` | `{ calle: String, numero: String, ciudad: String, provincia: String, codigoPostal: String }` |
| `especificaciones` | `productos` | Objeto libre segun el tipo de producto, por ejemplo `{ procesador: String, ram: String, almacenamiento: String }` en una notebook |
| `items` | `pedidos` | Array de `{ producto: ObjectId, nombre: String, precioUnitario: Number, cantidad: Number, subtotal: Number }` |
| `direccionEnvio` | `pedidos` | Misma estructura que `usuarios.direccion` |

El `numero` de la direccion y el `codigoPostal` son String y no Number porque pueden traer letras (por ejemplo "1234 B" o "C1425") y nunca se usan para hacer cuentas.

## 3. Justificación de embeber vs. referenciar

La regla que segui fue esta: si un dato se comparte entre muchos documentos o tiene vida propia, va en su propia coleccion y se referencia por `ObjectId`. Si pertenece a un solo documento y siempre se lee junto con el, va embebido.

### Por qué las categorias van en una coleccion aparte

Una misma categoria la usan muchos productos. Si la embebiera, el nombre y la descripcion de "Notebooks" se repetirian en cada notebook del catalogo, y con cientos de productos eso es mucha informacion duplicada.

El problema mas grande aparece al editar. Si un admin cambia "Perifericos" por "Perifericos y accesorios", con la categoria referenciada se modifica un solo documento en `categorias` y todos los productos ven el cambio. Embebida, habria que actualizar todos los productos de esa categoria, y si alguno queda sin actualizar el catalogo muestra dos nombres distintos para la misma categoria.

Las categorias tambien existen por su cuenta. El admin las crea antes de cargar productos, el front las lista en el menu y en los filtros, y puede haber una categoria nueva todavia sin productos. Embebidas en el producto, una categoria vacia no existiria en ningun lado y para armar el menu habria que recorrer todos los productos.

Tampoco tendria sentido el camino inverso, meter los productos adentro de la categoria. Un producto se lee y se edita solo (en su pagina, en el carrito, en un pedido) y la cantidad de productos por categoria no tiene limite, asi que el documento de la categoria podria crecer sin control y acercarse al maximo de 16 MB que tiene MongoDB por documento.

Con la referencia, filtrar por categoria es una consulta simple sobre `productos.categoria` (que va con indice, ver seccion 4). Cuando hace falta mostrar el nombre de la categoria se usa `populate` en Mongoose.

### Otras referencias

`pedidos.usuario` referencia al cliente por el mismo motivo. El usuario existe aunque no compre nada, puede cambiar su email o telefono y no queremos copiar sus datos en cada pedido. Los pedidos tampoco van embebidos dentro del usuario porque un cliente puede acumular muchos a lo largo del tiempo y el admin necesita listar los pedidos de todos los clientes juntos, por ejemplo para ver cuales estan pendientes de envio.

`productos.creadoPor` es una referencia simple al admin que cargo el producto. Sirve para saber quien lo dio de alta sin duplicar datos del usuario.

### Qué decidi embeber y por qué

`usuarios.direccion` es la direccion de ese usuario y nadie mas la usa. Se lee siempre junto con el perfil y no tiene sentido buscarla por separado.

`productos.especificaciones` cambia segun el tipo de producto: una notebook tiene procesador y RAM, un mouse tiene DPI y conexion. Embebido como objeto, cada producto guarda las que le corresponden sin forzar una estructura fija, y se muestran siempre en la pagina del producto.

`pedidos.items` es el caso mas importante. Cada item guarda el `ObjectId` del producto, pero tambien una copia del nombre y del precio al momento de la compra. Si despues el admin sube el precio de un producto o lo da de baja, los pedidos viejos tienen que seguir mostrando lo que el cliente pago en ese momento. Los items solo se leen junto con su pedido y un pedido tiene una cantidad acotada de items, asi que el documento no crece sin limite.

`pedidos.direccionEnvio` es una copia de la direccion a la que se mando ese pedido. Si el cliente se muda y cambia su direccion en el perfil, el pedido anterior tiene que seguir mostrando a donde se envio.

Guardar `subtotal` en cada item y `total` en el pedido tambien sigue esa idea: se calculan una sola vez al confirmar la compra y quedan fijos, asi el historial no depende de los precios actuales.

## 4. Índices propuestos

MongoDB ya crea solo el indice sobre `_id` en todas las colecciones, asi que no lo repito en las tablas. Los demas los elegi pensando en las consultas que va a hacer la API.

### usuarios

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ email: 1 }` | Único | No permite registrar dos cuentas con el mismo email y hace rapida la busqueda del usuario en el login. |

### categorias

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ nombre: 1 }` | Único | Evita que un admin cree dos veces la misma categoria. |
| `{ slug: 1 }` | Único | Busca la categoria a partir de la URL (por ejemplo `/categorias/notebooks`) y evita que dos categorias tengan la misma. |

### productos

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ categoria: 1, precio: 1 }` | Compuesto | Acelera los filtros por categoria, que son la consulta mas comun del catalogo, y permite ordenar esos resultados por precio sin que MongoDB tenga que ordenarlos en memoria. |
| `{ slug: 1 }` | Único | Busca el producto desde la URL de su pagina y evita slugs repetidos. |
| `{ nombre: "text", marca: "text", descripcion: "text" }` | Texto | Permite la barra de busqueda: si alguien escribe "notebook lenovo" encuentra productos por nombre, marca o descripcion. |

No puse un indice aparte solo en `{ categoria: 1 }` porque el compuesto ya lo cubre. MongoDB puede usar el primer campo de un indice compuesto (`categoria`) para las consultas que filtran solo por categoria, asi que un segundo indice seria redundante y haria mas lentas las escrituras.

### pedidos

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ usuario: 1, createdAt: -1 }` | Compuesto | Trae la seccion "Mis pedidos" de un cliente ordenada del mas nuevo al mas viejo. |
| `{ estado: 1, createdAt: 1 }` | Compuesto | Le sirve al admin para listar los pedidos en un estado (por ejemplo los pendientes) empezando por los mas antiguos, que son los primeros que hay que despachar. |

### Campos sin indice

`usuarios.rol` y `productos.creadoPor` quedaron sin indice a proposito. `rol` tiene solo dos valores posibles, asi que un indice casi no filtra nada, y por `creadoPor` no se busca seguido. Cada indice ocupa espacio y se actualiza en cada escritura, por eso solo puse los que responden a consultas que la aplicacion va a hacer todo el tiempo.

## 5. Documentos de ejemplo

_(pendiente)_
