# 🛒 Diseño de Base de Datos para Tienda Online (ERD)

Este repositorio documenta el diseño conceptual y lógico (Diagrama Entidad-Relación - ERD) para la base de datos de una tienda de comercio electrónico.

---

## 🎯 Objetivo del Proyecto

El objetivo principal de este esquema es gestionar las relaciones fundamentales entre:

1.  **Clientes** (quién compra).
2.  **Productos** (qué se vende).
3.  **Pedidos** (la transacción).

## 🏛️ Estructura del Modelo

El diseño está compuesto por cuatro entidades principales:

| Entidad | Descripción | Relaciones Clave |
| :--- | :--- | :--- |
| **Clientes** | Información personal de los usuarios. | 1:N con `Pedidos`. |
| **Productos** | Catálogo de artículos. | N:M con `Pedidos` (a través de `Detalles_Pedido`). |
| **Pedidos** | Registro de las compras realizadas por un cliente. | N:M con `Productos`. |
| **Detalles_Pedido** | Tabla de enlace que almacena qué productos y en qué cantidad fueron comprados en cada pedido. | FK a `Pedidos` y `Productos`. |

---

## 📐 Diagrama Entidad-Relación (ERD)

El diagrama completo de la base de datos, incluyendo llaves primarias y foráneas, se encuentra en el archivo **[nombre_del_archivo_diagrama.png]** (u otro formato gráfico como SQL, Visio, etc.) dentro de este repositorio.

El esquema lógico de las relaciones es el siguiente:

* **Clientes (1) ➔ (N) Pedidos** (Un cliente puede realizar muchos pedidos).
* **Pedidos (1) ➔ (N) Detalles_Pedido** (Un pedido contiene muchas líneas de detalle).
* **Productos (1) ➔ (N) Detalles_Pedido** (Un producto puede aparecer en muchas líneas de detalle).

---

## 🛠️ Tecnologías Utilizadas

* **Diseño:** Modelo Entidad-Relación (ER).
* **Implementación (Futura):** SQL (MySQL, PostgreSQL, etc.).

---

## 🤝 Contribuciones

Si tienes ideas para mejorar la escalabilidad del esquema (ej. añadir categorías de productos o una tabla de envíos), por favor abre un *Issue* o envía un *Pull Request*.