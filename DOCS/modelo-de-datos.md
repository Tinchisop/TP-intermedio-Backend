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

_(pendiente)_

## 3. Justificación de embeber vs. referenciar

_(pendiente)_

## 4. Índices propuestos

_(pendiente)_

## 5. Documentos de ejemplo

_(pendiente)_
