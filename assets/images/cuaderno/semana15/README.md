Informe del sistema CanchaYa - PARCIAL
Funcionalidades y vistas por rol · 9 de diciembre de 2026
Este informe presenta las funciones principales de CanchaYa y las pantallas disponibles para los cinco roles implementados. Las imágenes se capturaron de la interfaz React compilada, con respuestas del backend Django y los datos de la base local de demostración.
Descripción general
CanchaYa permite publicar y reservar canchas sintéticas, administrar equipos y organizar campeonatos amateur. El frontend usa React, Vite y Tailwind CSS; el backend expone una API REST con Django y Django REST Framework. El acceso se protege con JWT y verificación por correo. La navegación del panel cambia según el rol del usuario.
Acceso por rol
Rol	Vistas propias del panel
Administrador	Usuarios, campeonatos, reservas, complejos, canchas, equipos y aprobaciones
Dueño de complejo	Mis complejos y reservas recibidas
Organizador	Mis campeonatos
Capitán	Explorar canchas, reservas, equipo, campeonatos e invitaciones
Jugador	Explorar canchas, reservas e invitaciones
Todos los roles tienen Inicio y Mi perfil. La portada pública, el registro, el acceso y el detalle público de campeonatos se encuentran fuera del panel.
