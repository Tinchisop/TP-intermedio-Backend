# TP Intermedio: diseño del modelo de datos

Curso: Backend Developer, Centro de e-Learning UTN BA
Proyecto: TechStore, e-commerce de tecnología

## 1. Elección del dominio

TechStore es una tienda online de tecnología (notebooks, celulares, periféricos, componentes de PC, etc.) donde los clientes navegan el catálogo y hacen pedidos, y los administradores gestionan los productos, las categorías y el estado de los pedidos.

Hay dos tipos de usuario. Los clientes se registran, buscan productos, filtran por categoría y hacen pedidos. Los administradores cargan y editan productos, crean categorías y van cambiando el estado de cada pedido (pendiente, enviado, entregado, etc.).

### Colecciones del modelo

| Colección | Rol en la consigna | Descripción |
|---|---|---|
| `usuarios` | Usuarios | Las personas que usan el sistema. Tienen un campo `rol` que puede ser `"admin"` o `"cliente"`. |
| `productos` | Entidad principal | El catálogo de la tienda. Cada producto pertenece a una categoría. |
| `categorias` | Entidad referenciada | Agrupan los productos (Notebooks, Celulares, Periféricos...). Van en una colección aparte y el producto guarda el `ObjectId` de su categoría. |
| `pedidos` | Colección adicional | Las compras de los clientes. Cada pedido guarda el `ObjectId` del usuario que lo hizo. |

Relaciones:

- Categoría 1:N Productos. Una categoría tiene muchos productos y cada producto pertenece a una sola categoría.
- Usuario 1:N Pedidos. Un cliente puede hacer muchos pedidos y cada pedido es de un solo usuario.

## 2. Diagrama del modelo

El diagrama está hecho en Mermaid, así que GitHub lo muestra directo al abrir este archivo. PK es la clave primaria (`_id`), FK un campo que guarda el `ObjectId` de otra colección y UK un campo que no se puede repetir.

```mermaid
erDiagram
    categorias ||--o{ productos : "agrupa (1:N)"
    usuarios ||--o{ pedidos : "hace (1:N)"
    usuarios ||--o{ productos : "admin que lo cargó (1:N)"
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
| Categoría y Productos | 1:N | `productos.categoria` guarda el `ObjectId` de la categoría. Es la referencia obligatoria de la consigna. |
| Usuario y Pedidos | 1:N | `pedidos.usuario` guarda el `ObjectId` del cliente que compró. |
| Usuario (admin) y Productos | 1:N | `productos.creadoPor` guarda el `ObjectId` del admin que cargó el producto. |
| Productos y Pedidos | N:M | Cada elemento de `pedidos.items` guarda el `ObjectId` del producto. Un pedido puede tener varios productos y un producto puede estar en muchos pedidos. |

### Campos embebidos

Estos objetos no son colecciones, viven adentro del documento padre:

| Campo | Dónde está | Estructura |
|---|---|---|
| `direccion` | `usuarios` | `{ calle: String, numero: String, ciudad: String, provincia: String, codigoPostal: String }` |
| `especificaciones` | `productos` | Objeto libre según el tipo de producto, por ejemplo `{ procesador: String, ram: String, almacenamiento: String }` en una notebook |
| `items` | `pedidos` | Array de `{ producto: ObjectId, nombre: String, precioUnitario: Number, cantidad: Number, subtotal: Number }` |
| `direccionEnvio` | `pedidos` | Misma estructura que `usuarios.direccion` |

El `numero` de la dirección y el `codigoPostal` son String y no Number porque pueden traer letras (por ejemplo "1234 B" o "C1425") y nunca se usan para hacer cuentas.

## 3. Justificación de embeber vs. referenciar

La regla que seguí fue esta: si un dato se comparte entre muchos documentos o tiene vida propia, va en su propia colección y se referencia por `ObjectId`. Si pertenece a un solo documento y siempre se lee junto con él, va embebido.

### Por qué las categorías van en una colección aparte

Una misma categoría la usan muchos productos. Si la embebiera, el nombre y la descripción de "Notebooks" se repetirían en cada notebook del catálogo, y con cientos de productos eso es mucha información duplicada.

El problema más grande aparece al editar. Si un admin cambia "Periféricos" por "Periféricos y accesorios", con la categoría referenciada se modifica un solo documento en `categorias` y todos los productos ven el cambio. Embebida, habría que actualizar todos los productos de esa categoría, y si alguno queda sin actualizar el catálogo muestra dos nombres distintos para la misma categoría.

Las categorías también existen por su cuenta. El admin las crea antes de cargar productos, el front las lista en el menú y en los filtros, y puede haber una categoría nueva todavía sin productos. Embebidas en el producto, una categoría vacía no existiría en ningún lado y para armar el menú habría que recorrer todos los productos.

Tampoco tendría sentido el camino inverso, meter los productos adentro de la categoría. Un producto se lee y se edita solo (en su página, en el carrito, en un pedido) y la cantidad de productos por categoría no tiene límite, así que el documento de la categoría podría crecer sin control y acercarse al máximo de 16 MB que tiene MongoDB por documento.

Con la referencia, filtrar por categoría es una consulta simple sobre `productos.categoria` (que va con índice, ver sección 4). Cuando hace falta mostrar el nombre de la categoría se usa `populate` en Mongoose.

### Otras referencias

`pedidos.usuario` referencia al cliente por el mismo motivo. El usuario existe aunque no compre nada, puede cambiar su email o teléfono y no queremos copiar sus datos en cada pedido. Los pedidos tampoco van embebidos dentro del usuario porque un cliente puede acumular muchos a lo largo del tiempo y el admin necesita listar los pedidos de todos los clientes juntos, por ejemplo para ver cuáles están pendientes de envío.

`productos.creadoPor` es una referencia simple al admin que cargó el producto. Sirve para saber quién lo dio de alta sin duplicar datos del usuario.

### Qué decidí embeber y por qué

`usuarios.direccion` es la dirección de ese usuario y nadie más la usa. Se lee siempre junto con el perfil y no tiene sentido buscarla por separado.

`productos.especificaciones` cambia según el tipo de producto: una notebook tiene procesador y RAM, un mouse tiene DPI y conexión. Embebido como objeto, cada producto guarda las que le corresponden sin forzar una estructura fija, y se muestran siempre en la página del producto.

`pedidos.items` es el caso más importante. Cada item guarda el `ObjectId` del producto, pero también una copia del nombre y del precio al momento de la compra. Si después el admin sube el precio de un producto o lo da de baja, los pedidos viejos tienen que seguir mostrando lo que el cliente pagó en ese momento. Los items solo se leen junto con su pedido y un pedido tiene una cantidad acotada de items, así que el documento no crece sin límite.

`pedidos.direccionEnvio` es una copia de la dirección a la que se mandó ese pedido. Si el cliente se muda y cambia su dirección en el perfil, el pedido anterior tiene que seguir mostrando adónde se envió.

Guardar `subtotal` en cada item y `total` en el pedido también sigue esa idea: se calculan una sola vez al confirmar la compra y quedan fijos, así el historial no depende de los precios actuales.

## 4. Índices propuestos

MongoDB ya crea solo el índice sobre `_id` en todas las colecciones, así que no lo repito en las tablas. Los demás los elegí pensando en las consultas que va a hacer la API.

### usuarios

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ email: 1 }` | Único | No permite registrar dos cuentas con el mismo email y hace rápida la búsqueda del usuario en el login. |

### categorias

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ nombre: 1 }` | Único | Evita que un admin cree dos veces la misma categoría. |
| `{ slug: 1 }` | Único | Busca la categoría a partir de la URL (por ejemplo `/categorias/notebooks`) y evita que dos categorías tengan la misma. |

### productos

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ categoria: 1, precio: 1 }` | Compuesto | Acelera los filtros por categoría, que son la consulta más común del catálogo, y permite ordenar esos resultados por precio sin que MongoDB tenga que ordenarlos en memoria. |
| `{ slug: 1 }` | Único | Busca el producto desde la URL de su página y evita slugs repetidos. |
| `{ nombre: "text", marca: "text", descripcion: "text" }` | Texto | Permite la barra de búsqueda: si alguien escribe "notebook lenovo" encuentra productos por nombre, marca o descripción. |

No puse un índice aparte solo en `{ categoria: 1 }` porque el compuesto ya lo cubre. MongoDB puede usar el primer campo de un índice compuesto (`categoria`) para las consultas que filtran solo por categoría, así que un segundo índice sería redundante y haría más lentas las escrituras.

### pedidos

| Índice | Tipo | Para qué sirve |
|---|---|---|
| `{ usuario: 1, createdAt: -1 }` | Compuesto | Trae la sección "Mis pedidos" de un cliente ordenada del más nuevo al más viejo. |
| `{ estado: 1, createdAt: 1 }` | Compuesto | Le sirve al admin para listar los pedidos en un estado (por ejemplo los pendientes) empezando por los más antiguos, que son los primeros que hay que despachar. |

### Campos sin índice

`usuarios.rol` y `productos.creadoPor` quedaron sin índice a propósito. `rol` tiene solo dos valores posibles, así que un índice casi no filtra nada, y por `creadoPor` no se busca seguido. Cada índice ocupa espacio y se actualiza en cada escritura, por eso solo puse los que responden a consultas que la aplicación va a hacer todo el tiempo.

## 5. Documentos de ejemplo

Los documentos están escritos en formato Extended JSON, el mismo que usan `mongoexport` y `mongoimport`. Por eso los `ObjectId` aparecen como `{ "$oid": "..." }` y las fechas como `{ "$date": "..." }`, así se ve el tipo real de cada campo. Los precios están en pesos argentinos y son Number enteros.

Los IDs están armados para que sea fácil seguir las referencias: los de `usuarios` empiezan con `665f1a`, los de `categorias` con `665f2b`, los de `productos` con `665f3c` y los de `pedidos` con `665f4d`. Todas las referencias apuntan a documentos que existen en estos ejemplos.

Hay algunos casos puestos a propósito:

- El primer pedido de Sofía tiene la notebook a $849.999, pero hoy el producto cuesta $899.999. Es el precio que pagó antes del aumento y muestra por qué los items guardan una copia del precio.
- El segundo pedido de Sofía se manda a una dirección distinta a la de su perfil, por eso `direccionEnvio` va embebida en el pedido.
- El teclado HyperX tiene `stock: 0` (producto sin stock que sigue publicado) y Valentina tiene `activo: false` (cuenta dada de baja que igual conserva su pedido cancelado).

### usuarios

Los valores de `password` son hashes de ejemplo de bcrypt, no contraseñas reales.

```json
[
  {
    "_id": {
      "$oid": "665f1a000000000000000001"
    },
    "nombre": "Martina",
    "apellido": "Gómez",
    "email": "martina.gomez@techstore.com",
    "password": "$2b$10$Qe8vJpZ1kM3xYw7HnA2uLe9rT4sB6cD1fG5hJ8kL0mN2pR4tV6xZa",
    "rol": "admin",
    "telefono": "1145678901",
    "direccion": {
      "calle": "Av. Corrientes",
      "numero": "1234",
      "ciudad": "CABA",
      "provincia": "Buenos Aires",
      "codigoPostal": "C1043"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-09-01T10:00:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-01T10:00:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f1a000000000000000002"
    },
    "nombre": "Lucas",
    "apellido": "Fernández",
    "email": "lucas.fernandez@techstore.com",
    "password": "$2b$10$Zx4cV7bN1mQ9wE3rT6yU8iO2pA5sD7fG0hJ3kL6zX9cV2bN5mQ8wE",
    "rol": "admin",
    "telefono": "1156789012",
    "direccion": {
      "calle": "Av. Santa Fe",
      "numero": "3050",
      "ciudad": "CABA",
      "provincia": "Buenos Aires",
      "codigoPostal": "C1425"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-09-01T10:05:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-01T10:05:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f1a000000000000000003"
    },
    "nombre": "Sofía",
    "apellido": "Pérez",
    "email": "sofi.perez@gmail.com",
    "password": "$2b$10$Hk2jL4mN6pQ8rS0tU2vW4xY6zA8bC0dE2fG4hI6jK8lM0nO2pQ4rS",
    "rol": "cliente",
    "telefono": "1167890123",
    "direccion": {
      "calle": "Mitre",
      "numero": "845",
      "ciudad": "Rosario",
      "provincia": "Santa Fe",
      "codigoPostal": "S2000"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-10-12T18:22:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-11-20T09:15:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f1a000000000000000004"
    },
    "nombre": "Juan",
    "apellido": "Rodríguez",
    "email": "juanrodriguez88@hotmail.com",
    "password": "$2b$10$Ab3cD5eF7gH9iJ1kL3mN5oP7qR9sT1uV3wX5yZ7aB9cD1eF3gH5iJ",
    "rol": "cliente",
    "telefono": "3514567890",
    "direccion": {
      "calle": "Bv. San Juan",
      "numero": "560 2B",
      "ciudad": "Córdoba",
      "provincia": "Córdoba",
      "codigoPostal": "X5000"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-10-25T14:40:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-10-25T14:40:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f1a000000000000000005"
    },
    "nombre": "Valentina",
    "apellido": "López",
    "email": "vale.lopez@yahoo.com",
    "password": "$2b$10$Mn8bV6cX4zL2kJ0hG8fD6sA4qW2eR0tY8uI6oP4aS2dF0gH8jK6lZ",
    "rol": "cliente",
    "telefono": "2614567123",
    "direccion": {
      "calle": "San Martín",
      "numero": "1520",
      "ciudad": "Mendoza",
      "provincia": "Mendoza",
      "codigoPostal": "M5500"
    },
    "activo": false,
    "createdAt": {
      "$date": "2026-11-02T11:10:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-12-01T16:30:00.000Z"
    }
  }
]
```

### categorias

```json
[
  {
    "_id": {
      "$oid": "665f2b000000000000000001"
    },
    "nombre": "Notebooks",
    "slug": "notebooks",
    "descripcion": "Notebooks para estudio, trabajo y gaming",
    "activa": true,
    "createdAt": {
      "$date": "2026-09-02T09:00:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-02T09:00:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f2b000000000000000002"
    },
    "nombre": "Celulares",
    "slug": "celulares",
    "descripcion": "Smartphones liberados de todas las marcas",
    "activa": true,
    "createdAt": {
      "$date": "2026-09-02T09:05:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-02T09:05:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f2b000000000000000003"
    },
    "nombre": "Periféricos",
    "slug": "perifericos",
    "descripcion": "Mouses, teclados, auriculares y monitores",
    "activa": true,
    "createdAt": {
      "$date": "2026-09-02T09:10:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-02T09:10:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f2b000000000000000004"
    },
    "nombre": "Componentes",
    "slug": "componentes",
    "descripcion": "Memorias, discos, placas de video y fuentes para armar o mejorar tu PC",
    "activa": true,
    "createdAt": {
      "$date": "2026-09-02T09:15:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-02T09:15:00.000Z"
    }
  }
]
```

### productos

```json
[
  {
    "_id": {
      "$oid": "665f3c000000000000000001"
    },
    "nombre": "Notebook Lenovo IdeaPad Slim 3 15\"",
    "slug": "notebook-lenovo-ideapad-slim-3-15",
    "descripcion": "Notebook liviana con pantalla Full HD de 15.6 pulgadas, ideal para estudio y oficina.",
    "marca": "Lenovo",
    "precio": 899999,
    "stock": 12,
    "categoria": {
      "$oid": "665f2b000000000000000001"
    },
    "creadoPor": {
      "$oid": "665f1a000000000000000001"
    },
    "imagenes": [
      "https://cdn.techstore.com/productos/ideapad-slim-3-frente.jpg",
      "https://cdn.techstore.com/productos/ideapad-slim-3-lateral.jpg"
    ],
    "especificaciones": {
      "procesador": "AMD Ryzen 5 7520U",
      "ram": "8 GB",
      "almacenamiento": "512 GB SSD",
      "pantalla": "15.6\" Full HD"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-09-03T12:00:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-11-15T10:00:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f3c000000000000000002"
    },
    "nombre": "Samsung Galaxy A55 5G 256 GB",
    "slug": "samsung-galaxy-a55-5g-256gb",
    "descripcion": "Celular con pantalla Super AMOLED de 6.6 pulgadas y triple cámara de 50 MP.",
    "marca": "Samsung",
    "precio": 649999,
    "stock": 20,
    "categoria": {
      "$oid": "665f2b000000000000000002"
    },
    "creadoPor": {
      "$oid": "665f1a000000000000000001"
    },
    "imagenes": [
      "https://cdn.techstore.com/productos/galaxy-a55-azul.jpg"
    ],
    "especificaciones": {
      "pantalla": "6.6\" Super AMOLED",
      "ram": "8 GB",
      "almacenamiento": "256 GB",
      "camara": "50 MP + 12 MP + 5 MP"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-09-03T12:30:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-03T12:30:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f3c000000000000000003"
    },
    "nombre": "Mouse Logitech G502 HERO",
    "slug": "mouse-logitech-g502-hero",
    "descripcion": "Mouse gamer con sensor HERO de 25.600 DPI y 11 botones programables.",
    "marca": "Logitech",
    "precio": 74999,
    "stock": 35,
    "categoria": {
      "$oid": "665f2b000000000000000003"
    },
    "creadoPor": {
      "$oid": "665f1a000000000000000002"
    },
    "imagenes": [
      "https://cdn.techstore.com/productos/g502-hero.jpg"
    ],
    "especificaciones": {
      "dpi": "25600",
      "conexion": "USB cableado",
      "botones": "11"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-09-04T15:00:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-04T15:00:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f3c000000000000000004"
    },
    "nombre": "Teclado mecánico HyperX Alloy Origins Core",
    "slug": "teclado-hyperx-alloy-origins-core",
    "descripcion": "Teclado mecánico TKL con switches HyperX Red e iluminación RGB.",
    "marca": "HyperX",
    "precio": 119999,
    "stock": 0,
    "categoria": {
      "$oid": "665f2b000000000000000003"
    },
    "creadoPor": {
      "$oid": "665f1a000000000000000002"
    },
    "imagenes": [
      "https://cdn.techstore.com/productos/alloy-origins-core.jpg"
    ],
    "especificaciones": {
      "switches": "HyperX Red",
      "formato": "TKL",
      "conexion": "USB-C cableado"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-09-04T15:20:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-11-28T08:45:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f3c000000000000000005"
    },
    "nombre": "Memoria RAM Kingston Fury Beast 16 GB DDR4",
    "slug": "ram-kingston-fury-beast-16gb-ddr4",
    "descripcion": "Módulo de memoria DDR4 de 16 GB a 3200 MHz para PC de escritorio.",
    "marca": "Kingston",
    "precio": 54999,
    "stock": 50,
    "categoria": {
      "$oid": "665f2b000000000000000004"
    },
    "creadoPor": {
      "$oid": "665f1a000000000000000001"
    },
    "imagenes": [
      "https://cdn.techstore.com/productos/fury-beast-16gb.jpg"
    ],
    "especificaciones": {
      "capacidad": "16 GB",
      "tipo": "DDR4",
      "frecuencia": "3200 MHz"
    },
    "activo": true,
    "createdAt": {
      "$date": "2026-09-05T10:00:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-09-05T10:00:00.000Z"
    }
  }
]
```

### pedidos

```json
[
  {
    "_id": {
      "$oid": "665f4d000000000000000001"
    },
    "usuario": {
      "$oid": "665f1a000000000000000003"
    },
    "items": [
      {
        "producto": {
          "$oid": "665f3c000000000000000001"
        },
        "nombre": "Notebook Lenovo IdeaPad Slim 3 15\"",
        "precioUnitario": 849999,
        "cantidad": 1,
        "subtotal": 849999
      },
      {
        "producto": {
          "$oid": "665f3c000000000000000003"
        },
        "nombre": "Mouse Logitech G502 HERO",
        "precioUnitario": 74999,
        "cantidad": 1,
        "subtotal": 74999
      }
    ],
    "total": 924998,
    "estado": "entregado",
    "direccionEnvio": {
      "calle": "Mitre",
      "numero": "845",
      "ciudad": "Rosario",
      "provincia": "Santa Fe",
      "codigoPostal": "S2000"
    },
    "createdAt": {
      "$date": "2026-10-20T21:05:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-10-24T13:00:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f4d000000000000000002"
    },
    "usuario": {
      "$oid": "665f1a000000000000000004"
    },
    "items": [
      {
        "producto": {
          "$oid": "665f3c000000000000000005"
        },
        "nombre": "Memoria RAM Kingston Fury Beast 16 GB DDR4",
        "precioUnitario": 54999,
        "cantidad": 2,
        "subtotal": 109998
      }
    ],
    "total": 109998,
    "estado": "enviado",
    "direccionEnvio": {
      "calle": "Bv. San Juan",
      "numero": "560 2B",
      "ciudad": "Córdoba",
      "provincia": "Córdoba",
      "codigoPostal": "X5000"
    },
    "createdAt": {
      "$date": "2026-11-30T16:45:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-12-02T10:20:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f4d000000000000000003"
    },
    "usuario": {
      "$oid": "665f1a000000000000000003"
    },
    "items": [
      {
        "producto": {
          "$oid": "665f3c000000000000000002"
        },
        "nombre": "Samsung Galaxy A55 5G 256 GB",
        "precioUnitario": 649999,
        "cantidad": 1,
        "subtotal": 649999
      }
    ],
    "total": 649999,
    "estado": "pendiente",
    "direccionEnvio": {
      "calle": "Córdoba",
      "numero": "1980",
      "ciudad": "Rosario",
      "provincia": "Santa Fe",
      "codigoPostal": "S2000"
    },
    "createdAt": {
      "$date": "2026-12-05T19:30:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-12-05T19:30:00.000Z"
    }
  },
  {
    "_id": {
      "$oid": "665f4d000000000000000004"
    },
    "usuario": {
      "$oid": "665f1a000000000000000005"
    },
    "items": [
      {
        "producto": {
          "$oid": "665f3c000000000000000004"
        },
        "nombre": "Teclado mecánico HyperX Alloy Origins Core",
        "precioUnitario": 119999,
        "cantidad": 1,
        "subtotal": 119999
      },
      {
        "producto": {
          "$oid": "665f3c000000000000000003"
        },
        "nombre": "Mouse Logitech G502 HERO",
        "precioUnitario": 74999,
        "cantidad": 1,
        "subtotal": 74999
      }
    ],
    "total": 194998,
    "estado": "cancelado",
    "direccionEnvio": {
      "calle": "San Martín",
      "numero": "1520",
      "ciudad": "Mendoza",
      "provincia": "Mendoza",
      "codigoPostal": "M5500"
    },
    "createdAt": {
      "$date": "2026-11-10T08:15:00.000Z"
    },
    "updatedAt": {
      "$date": "2026-11-11T09:00:00.000Z"
    }
  }
]
```
