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

_(pendiente)_

## 4. Índices propuestos

_(pendiente)_

## 5. Documentos de ejemplo

_(pendiente)_
