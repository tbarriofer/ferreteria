1. Título y Descripción
Ferretería API - Sistema de Gestión de Inventario
Este es un proyecto desarrollado con Spring Boot para la gestión integral de productos en una ferretería. La aplicación permite realizar operaciones CRUD, búsquedas avanzadas y cuenta con un sistema de autenticación de usuarios con contraseñas encriptadas.

2. Tecnologías utilizadas
    Lenguaje: Java 21
    Framework: Spring Boot 3.4.3
    Base de Datos: MySQL
    Seguridad: Spring Security (BCrypt para encriptación)
    Gestión de Dependencias: Maven
    Pruebas de API: Postman

3. Características principales
    Gestión de Mercancía: Alta, baja, modificación y consulta de productos.
    Búsqueda avanzada: Filtrado de productos por id.
    Seguridad: Acceso restringido mediante usuario y contraseña.
    Persistencia: Almacenamiento robusto en base de datos relacional.

4. Configuración del proyecto
Para ejecutar este proyecto localmente, sigue estos pasos:
Requisitos previos
    Tener instalado MySQL Server.
    Tener JDK 21 o superior.
    Maven.

Base de datos

Crea la base de datos en tu entorno local:
SQL
    CREATE DATABASE ferreteria_db;

Postman:
GET: http://localhost:8081/api/articulos
     username: user1
     password: admin123


5. Documentación de la API (Endpoints)

Puedes probar los endpoints usando Postman.
Método	Endpoint	Descripción
GET	/api/articulos	Lista todos los productos.
GET	/api/articulos/{id}	Busca un producto por ID.
POST	/api/articulos	Añade nueva mercancía.
PUT	/api/articulos/{id}	Actualiza un producto existente.
DELETE	/api/articulos/{id}	Elimina un producto.
