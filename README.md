📚 Examen: Diseño de Base de Datos - Tienda de Libros

Este repositorio contiene el desarrollo completo del examen práctico de diseño de bases de datos para la gestión de inventario, ventas y clientes de una tienda de libros. El objetivo principal es transformar una estructura de datos inicial sin normalizar en un modelo relacional robusto, eficiente y libre de redundancias.

📋 Contenido del Repositorio

El proyecto está organizado en tres partes principales que siguen el ciclo de diseño lógico y conceptual de una base de datos:

/
├── README.md
├── 01_normalizacion/
│   └── proceso_normalizacion.md    # Desarrollo paso a paso (0FN -> 3FN)
├── 02_diagrama_conceptual/
│   └── diagrama_er_conceptual.png  # Diagrama Entidad-Relación (Notación Chen/Crow's Foot)
└── 03_diagrama_uml/
    └── diagrama_uml_er.png         # Diagrama UML E-R con PK, FK y tipos de datos

🛠️ Parte 1: Normalización (Hasta 3FN)

A partir de una tabla inicial no normalizada que agrupa información de libros, autores, clientes, pedidos y transacciones, se aplicó el proceso de normalización paso a paso:

Primera Forma Normal (1FN):

Eliminación de grupos repetitivos y atributos multivaluados.

Aseguramiento de la atomicidad en cada columna y definición de la clave primaria inicial.

Segunda Forma Normal (2FN):

Eliminación de dependencias funcionales parciales.

Separación de atributos que no dependen de la totalidad de la clave primaria compuesta.

Tercera Forma Normal (3FN):

Eliminación de dependencias funcionales transitivas.

Garantía de que los atributos no clave dependan únicamente de la clave primaria.

📄 Detalle completo: Consulta el documento en /01_normalizacion/proceso_normalizacion.md para ver las tablas resultantes y la justificación de cada paso.

🔗 Parte 2: Diagrama Conceptual de Entidad-Relación (E-R)

Con base en las entidades obtenidas en la 3FN, se diseñó el modelo conceptual para representar las reglas de negocio y la lógica del sistema de la librería:

Entidades principales: Libros, Autores, Clientes, Pedidos, Detalle_Pedido, Transacciones, entre otras.

Relaciones y cardinalidades: Definición clara de relaciones (1:1, 1:N, N:M) y restricciones de participación.


🏗️ Parte 3: Diagrama UML E-R

A partir del diagrama conceptual, se construyó el diagrama UML E-R que define la estructura final lista para su implementación en un Sistema Gestor de Bases de Datos (SGBD):

Entidades y atributos: Definidos con su respectiva nomenclatura y tipos de datos.

Claves: Identificación explícita de Claves Primarias (PK) y Claves Foráneas (FK).

Cardinalidades y multiplicidades: Especificadas en cada relación para asegurar la integridad referencial.

 (Reemplaza esta ruta con el archivo o imagen de tu diagrama UML)

💡 Justificación de Decisiones de Diseño

En esta sección se documentan las decisiones clave tomadas durante el modelado:

Descomposición de relaciones muchos a muchos (N:M): Se crearon tablas intermedias (por ejemplo, Detalle_Pedido entre Pedidos y Libros, o Libro_Autor entre Libros y Autores) para evitar redundancia y permitir registrar atributos propios de la relación (como cantidad y precio unitario en el momento de la venta).

Histórico de precios: (Opcional: explica si guardas el precio_unitario en el detalle del pedido para que cambios futuros en el precio del libro no alteren las facturas históricas).

Separación de Pedidos y Transacciones: Permite manejar estados de pago, múltiples intentos de pago o diferentes métodos de pago asociados a un mismo pedido.
