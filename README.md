# 🛒 E-Commerce Web Application (TPC - Programación III)

Aplicación web full-stack de comercio electrónico desarrollada como Trabajo Práctico Cuatrimestral para la materia **Programación III** de la Tecnicatura Universitaria en Programación (UTN FRGP). 

El sistema permite gestionar todo el ciclo de compra de un comercio minorista: desde la exploración del catálogo y gestión del carrito hasta el proceso de checkout, seguimiento de pedidos y un panel administrativo completo con control de acceso basado en roles jerárquicos.

---

## 🛠️ Stack Tecnológico

* **Backend & Lenguaje:** C# (.NET Framework 4.8)
* **Frontend & Vistas:** ASP.NET WebForms (`.aspx` / Code-Behind), HTML5, CSS3, Bootstrap 5
* **Base de Datos:** SQL Server (consultas parametrizadas mediante ADO.NET)
* **Arquitectura:** Diseño en capas (**Dominio**, **Negocio**, **Acceso a Datos** y **Presentación**)
* **Control de Versiones:** Git & GitHub

---

## ✨ Funcionalidades Principales

### 🛍️ Experiencia del Comprador (Tienda Pública y Privada)
* **Catálogo y Búsqueda:** Exploración de productos activos con filtrado por categorías, marcas y búsqueda por nombre.
* **Detalle de Producto:** Visualización de descripción, precio, imágenes y disponibilidad de stock en tiempo real.
* **Carrito de Compras:** Gestión dinámica de ítems (agregar, ajustar cantidades, quitar productos o vaciar carrito) con cálculo de subtotales y totales antes de finalizar.
* **Registro, Login y Mi Perfil:** Autenticación de usuarios con validación de estado activo, edición de datos personales y administración de dirección de envío predeterminada.
* **Checkout y Seguimiento:** Flujo de confirmación de compra con selección/edición de domicilio, elección de medio de pago (aplicando condiciones o descuentos según el método elegido), descuento automático de stock e historial de pedidos en la cuenta del cliente.

### ⚙️ Panel de Administración y Gobernanza
* **Gestión de Catálogo:** ABM completo de **Artículos**, **Marcas** y **Categorías**, incluyendo control de stock y activación/baja lógica.
* **Gestión de Pedidos:** Vista global de órdenes realizadas, filtrado por estado, consulta de detalle de compra y actualización del estado de cada pedido.
* **Gestión de Usuarios con Jerarquía de Roles (`Admin Maestro` vs. `Admin Secundario`):**
  * **Admin Maestro:** Control total sobre cuentas de compradores y administradores secundarios, asignación/revocación de roles y bloqueo/desbloqueo de usuarios.
  * **Admin Secundario:** Gestión operativa sobre usuarios compradores, con bloqueo tanto visual (grilla) como a nivel servidor y validación de parámetros por URL (`?id=`) para impedir la edición o desactivación de otros administradores o del Admin Maestro.
  * **Sincronización de Sesión:** Actualización inmediata del estado en `Session` cuando un administrador modifica los datos de su propia cuenta.

---

## 🏗️ Arquitectura del Proyecto

La solución está estructurada bajo el patrón de separación de responsabilidades en 4 proyectos principales:

1. **`dominio`:** Entidades del negocio (`Usuario`, `Articulo`, `Marca`, `Categoria`, `Cliente`, `Direccion`, `Pedido`, `Carrito`, etc.).
2. **`negocio`:** Lógica de negocio, reglas de validación y coordinación de operaciones (`UsuarioNegocio`, `ArticuloNegocio`, `PedidoNegocio`, `ClienteNegocio`, `DireccionNegocio`, etc.).
3. **`accesoDatos`:** Capa de abstracción sobre ADO.NET (`AccesoDatos`) para conexión a SQL Server, ejecución de consultas parametrizadas y manejo seguro de recursos.
4. **`TPC-E-commerce-grupo-i`:** Capa de presentación en ASP.NET WebForms, páginas maestras (`Site.Master`), validaciones de entrada y control de acceso por sesión y rol.

---

## 🚀 Instalación y Ejecución Local

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/DiegoMichelz/TPC-E-commerce-grupo-i.git](https://github.com/DiegoMichelz/TPC-E-commerce-grupo-i.git)

## 📸 Capturas de Pantalla

| Vista 1 | Vista 2 |
| :---: | :---: |
| ![Captura 1](E%20COMMERCE/Captura%20de%20pantalla%202026-12-15%20225333.png) | ![Captura 2](E%20COMMERCE/Captura%20de%20pantalla%202026-12-15%20225414.png) |

| Vista 3 | Vista 4 |
| :---: | :---: |
| ![Captura 3](E%20COMMERCE/Captura%20de%20pantalla%202026-12-15%20225448.png) | ![Captura 4](E%20COMMERCE/Captura%20de%20pantalla%202026-12-15%20225508.png) |

| Vista 5 | Vista 6 |
| :---: | :---: |
| ![Captura 5](E%20COMMERCE/Captura%20de%20pantalla%202026-12-15%20225543.png) | ![Captura 6](E%20COMMERCE/Captura%20de%20pantalla%202026-12-15%20225606.png) |
