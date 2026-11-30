
SEMANA 13 - ACTIVIDAD 1
Desarrollar una API RESTful para la gestión de docentes utilizando Jakarta EE y Spring. La aplicación permitirá realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar y Otras) sobre una entidad llamada Docente, que estará asociada a una base de datos MySQL.
REQUISITOS FUNCIONALES
2.	Operaciones a implementar en la API:
o	Lista todos los docentes
o	Obtiene un docente por ID
o	Crea un nuevo docente
o	Actualiza los datos de un docente
o	Elimina un docente
o	Listar todos los docentes que residen en una ciudad específica (EndPoint:
/api/docentes/ciudad/Cusco) (2 PUNTOS)
o	Listar los docentes con al menos cierta cantidad de años de servicio (EndPoint:
/api/docentes/experiencia/10. (2 PUNTOS)
o	Calcula y devuelve la edad promedio de todos los docentes registrados (EndPoint: /api/docentes/edad-promedio. (2 PUNTOS)
o	Agregar documentación Swagger. (2 PUNTOS)
o	Manejo de excepciones globales. (2 PUNTOS)
o	Listar los docentes para paginación en el listado de docentes (EndPoint: GET
/api/docentes?page=0&size=10) page=0 es la primera página. size=10 indica que se devolverán 10 docentes por página. (8 PUNTOS)
3.	Validaciones mínimas:
o	El emailDocente debe tener el formato de correo (2 PUNTOS)
o	El tiempoServicio no puede ser negativo. (2 PUNTOS)
o	La fecNacimiento debe ser anterior a la fecha actual. (2 PUNTOS)
4.	Framework:
Utiliza Jakarta versión 24, SPRING y Spring Data y MySQL.


SEMANA 13 - ACTIVIDAD 2

Diseñar, implementar y documentar una API RESTful production-ready utilizando Django REST Framework (DRF), aplicando los principios arquitectónicos REST (stateless, cacheable, layered system, uniform interface, code on demand, client-server) y el estilo HATEOAS básico. Implementar serialización avanzada de modelos, configurar ViewSet + Router para routing automático, aplicar paginación estándar, filtrado por query parameters, y límites de tasa (throttling) para protección contra abuso. Configurar middleware de CORS y gestionar CSRF en entornos SPA/AJAX. Validar endpoints con herramientas HTTP (Postman/cURL), generar documentación OpenAPI/Swagger automática, y preparar la arquitectura para desacoplamiento y contenedores (Semana 14: Microservicios).

SEMANA 13 - ACTIVIDAD 3
La presente práctica desarrolla dos casos de estudio que requieren exponer datos de forma segura, documentada y reproducible mediante APIs RESTful construidas con Django REST Framework. El primero modela la gestión de la Biblioteca Central de la UNCP: catálogo de libros con autores y categorías, registro de préstamos con validaciones de negocio y perfiles de estudiantes, docentes y personal.
El segundo corresponde a TecnoMarket Perú, una plataforma de comercialización de productos tecnológicos que necesita catálogo con filtros avanzados, carrito de compras, checkout, órdenes con seguimiento de estados y reseñas de compra verificada. Ambos casos fueron implementados en un mismo proyecto Django con apps separadas, de modo que se reutilicen la autenticación, los permisos base, la paginación y la documentación OpenAPI.
