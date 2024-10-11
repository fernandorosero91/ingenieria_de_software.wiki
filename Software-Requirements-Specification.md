# 1. Introduccion
***
## 1.1. Proposito

Este documento describe los requisitos de software para una aplicación de redes profesionales, diseñada para facilitar la interacción entre usuarios y empresas. El sistema permitirá a los usuarios crear y gestionar perfiles profesionales, enviar y recibir mensajes, compartir contenido multimedia, y postularse a ofertas de empleo. Además, incluirá funcionalidades para la publicación y gestión de vacantes por parte de las empresas, así como la capacidad de conectar usuarios mediante solicitudes de conexión. El objetivo es proporcionar una plataforma segura, escalable y eficiente que fomente el crecimiento profesional y el reclutamiento en diversos sectores 

***

## 1.2. Convenciones del documento
No aplica
***
## 1.3. Audiencia y sugerencias de lectura
Esta SRS está destinada a desarrolladores de software, gestores de proyectos, evaluadores, clientes finales y otros interesados en el proyecto.
***
## 1.4. Alcance del producto 
El sistema tiene como objetivo proporcionar una plataforma robusta para la creación de redes profesionales, permitiendo a los usuarios (individuos y empresas) crear perfiles, conectarse con otros, publicar contenido, postularse a empleos y comunicarse con su red.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">
<head>
<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/FERNAN~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/FERNAN~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#467886" vlink="#96607D">

No | Nombre
-- | --
RQ-001 | Crear perfil de usuario
RQ-002 | Autenticacion de usuarios
RQ-003 | Recuperacion de contraseñas
RQ-004 | Editar perfil profesional
RQ-005 | Eliminar perfil
RQ-006 | Subir foto de perfil
RQ-007 | Actualizar foto de perfil
RQ-008 | Eliminar foto de perfil
RQ-009 | Subir banner profesional
RQ-010 | Editar banner profesional
RQ-011 | Eliminar banner profesional
RQ-012 | Ajuste de privacidad de perfil
RQ-013 | Enviar solicitudes de conexión
RQ-014 | Recibir solicitudes de conexión
RQ-015 | Aceptar conexión
RQ-016 | Bloquear conexión
RQ-017 | Eliminar conexión
RQ-018 | Enviar mensajes
RQ-019 | Recibir mensajes
RQ-020 | Editar mensajes
RQ-021 | Eliminar mensajes
RQ-022 | Mensajes temporales
RQ-023 | Notificacion de solicitudes
RQ-024 | Notificaciones de mensajes
RQ-025 | Notificaciones de actualizaciones
RQ-027 | Crear actualizaciones de estados
RQ-028 | Editar estados de usuario
RQ-029 | Eliminar estados de usuario
RQ-030 | Crear articulos
RQ-031 | Editar articulos
RQ-032 | Eliminar articulos
RQ-033 | Compartir contenido multimedia
RQ-034 | Editar contenido multimedia
RQ-035 | Eliminar contenido multimedia
RQ-036 | Dar me gusta
RQ-037 | Quitar me gusta
RQ-038 | Escribir comentario a publicaciones
RQ-039 | Editar comentario a publicaciones
RQ-040 | Eliminar comentario a publicaciones
RQ-041 | Opcion de busqueda
RQ-042 | Filtrar datos buscados
RQ-043 | Eliminar historial de busqueda
RQ-044 | Crea ofertas de empleo
RQ-045 | Postulacion ofertas de empleo
RQ-046 | Editar ofertas de empleo
RQ-047 | Eliminar ofertas de empleo
RQ-048 | Permitir seguimiento del proceso de selección
RQ-049 | Dar finalizado el proceso de ofertas de empleo
RQ-050 | Consulta de postulaciones
RQ-051 | Importar datos de plataformas de terceros
RQ-052 | Compartir perfiles con otras redes sociales
RQ-053 | Compartir contenido en otras redes sociales
RQ-054 | Configurar notificaciones
</body>
</html>
***
## 1.5. Referencias
ISO/IEC 25010:2011 – Sistemas y software de ingeniería – Modelos de calidad
***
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




