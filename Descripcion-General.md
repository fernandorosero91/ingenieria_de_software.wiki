# 2. Descripcion general
## 2.1. Perspectiva del producto
El producto se concibe como una plataforma en línea donde los usuarios pueden crear y gestionar redes profesionales. Se diferenciará de otras plataformas al proporcionar integración con redes sociales existentes y herramientas avanzadas para el seguimiento de procesos de selección.

### 2.1.1 Diagrama de contexto usuario
![Diagrama De Contexto (1)](https://github.com/user-attachments/assets/2b54d3e5-cf32-4e55-bd00-0fdf25321872)
***
### 2.1.2 Diagrama de contexto empresa
![Diagrama De Contexto](https://github.com/user-attachments/assets/38cf34b1-62fc-42bb-b43b-dcc1ae9588cc)
***
## 2.2. Funciones del producto
Las principales funciones que se implementarán en el sistema son:
* Creación, edición y eliminación de perfiles de usuarios y empresas.
* Envío y recepción de mensajes.
* Gestión de conexiones profesionales.
* Publicación y postulación de ofertas de empleo.
* Compartir contenido multimedia y actualizaciones de estado.

### 2.2.1. Diagrama de clases Redes profesionales 

![DiagramaClasesRedesProfesionales](https://github.com/user-attachments/assets/3e6184fb-500d-44b0-b2cd-3130c97e0c90)

***
## 2.3. Clases y características de los usuarios

Habrá dos tipos principales de usuarios:

* Individuos (personas): Profesionales que buscan conectarse, compartir contenido y postularse a empleos.
* Empresas (Representante legal o persona encargada del registro): Organizaciones que desean gestionar su presencia en línea y publicar vacantes de empleo.

***
## 2.4. Entorno operativo
El sistema operará en navegadores web modernos, compatible tanto en dispositivos móviles como en escritorio. Requiere soporte de tecnologías como HTML5, CSS3, JavaScript y un entorno de servidor con capacidad para manejar grandes volúmenes de datos.
***
## 2.5. Restricciones de diseño e implementación
El sistema se desarrollará utilizando Python con el framework Django para el backend, y html y css para el frontend. Las bases de datos se gestionarán en SQLite y la autenticación de usuarios utilizará se realizara  a través de Google y Facebook.
***
## 2.6. Documentación del usuario
La documentación del usuario incluirá varios componentes que ayudarán a los usuarios a entender y utilizar eficientemente la aplicación de redes profesionales. Los elementos de la documentación serán los siguientes:

### Manual del Usuario: 
Un documento detallado que guiará a los usuarios a través de todas las funcionalidades de la aplicación, incluyendo la creación de perfiles, envío de mensajes, gestión de conexiones, y publicación de contenido. Este manual incluirá capturas de pantalla y ejemplos prácticos para facilitar la comprensión.

### Guías Rápidas: 
Documentos concisos que resumirán las tareas más comunes, permitiendo a los usuarios acceder rápidamente a la información necesaria sin tener que leer el manual completo.

### Tutoriales en Línea: 
Videos cortos y tutoriales interactivos que mostrarán paso a paso cómo realizar tareas específicas dentro de la aplicación. Estos recursos estarán disponibles en la plataforma y en el sitio web del proyecto.

### FAQs (Preguntas Frecuentes): 
Una sección que abordará las preguntas más comunes que los usuarios pueden tener sobre el uso de la aplicación, así como problemas frecuentes y sus soluciones.

### Soporte Técnico: 
Información sobre cómo los usuarios pueden contactar al soporte técnico en caso de encontrar problemas o tener dudas. Esto incluirá un correo electrónico de contacto, un número de teléfono, y posiblemente un sistema de tickets para solicitudes de asistencia.

La documentación se proporcionará en formato digital, accesible a través de la aplicación y en el sitio web, para asegurar que todos los usuarios tengan fácil acceso a la información necesaria.

***

## 2.7. Suposiciones y dependencias
Esta sección identifica las suposiciones y dependencias que pueden afectar el desarrollo y la implementación de la aplicación de redes profesionales.

### Suposiciones:

* Se asume que los usuarios tienen acceso a Internet y dispositivos compatibles (computadoras, tabletas o teléfonos inteligentes) para utilizar la aplicación.
* Se supone que los usuarios tienen conocimientos básicos de tecnología y redes sociales, lo que les permitirá navegar y utilizar la aplicación con facilidad.
* Se espera que las empresas interesadas en publicar ofertas de empleo tengan un proceso de reclutamiento y selección establecido que complementará el uso de la plataforma.

### Dependencias:

* La aplicación dependerá de servicios de terceros para la autenticación de usuarios, como Google y Facebook, lo que implica que su funcionamiento puede verse afectado por cambios en las API de estos servicios.

* Se requiere un servidor backend robusto y escalable para manejar la carga de usuarios y datos, así como para garantizar un rendimiento adecuado.
Dependencias de bases de datos: La aplicación utilizará una base de datos, como SQLite, que deberá estar correctamente configurada y mantenida para garantizar la integridad y disponibilidad de los datos.

* También se dependerá de bibliotecas y frameworks específicos, como Django para el backend y Html y css para el frontend, lo que implica que el equipo de desarrollo debe tener experiencia en estas tecnologías.

***