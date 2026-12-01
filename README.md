# YourDesktop (YD) — Proyecto Final de DAW

**Tu espacio. Tus estudios. Tu futuro.**

YourDesktop es una propuesta de aplicación web dirigida a estudiantes de ESO, Bachillerato, FP y universidad. La idea es reunir en un mismo sitio la organización de los estudios, la consulta de opciones académicas y, más adelante, la colaboración entre estudiantes. Así no será necesario utilizar una aplicación distinta para cada cosa.

- **Equipo:** Hugo Martín Toledano ([hugomt7](https://github.com/hugomt7)) y Hugo Pomares González ([hpomgon7](https://github.com/hpomgon7)), de 2º DAW del IES Abdera.
- **Repositorio oficial:** [YourDesktop](https://github.com/hpomgon7/YourDesktop).
- **Tablero de trabajo:** [YourDesktop - Desarrollo](https://github.com/users/hpomgon7/projects/2).
- **Dominio local propuesto para el despliegue:** `https://pomares-gonzalez-hugo.proyecto-daw.iesabdera.local`. Se seguirá el formato indicado por el centro; queda pendiente confirmar el dominio del equipo con el profesor.

## 1. Alcance funcional

El objetivo es facilitar tanto la organización diaria de los estudiantes como la búsqueda de información sobre su futuro académico.

### Funciones de la primera versión

- Registro, inicio y cierre de sesión y perfil personal.
- Escritorio con cursos, asignaturas, tareas y exámenes.
- Calendario para consultar las próximas actividades.
- Consulta de un catálogo inicial de universidades, grados y ciclos de FP mediante búsqueda y filtros básicos.
- Biblioteca con un buscador de libros y recursos bibliográficos.
- Pantalla de administración para gestionar usuarios y el catálogo académico.

YourDesktop contempla también horarios con cambios semanales, notas y asistencia, materiales compartidos, mapas, comparación de estudios, comunidades, mensajería, notificaciones e importación y exportación. Estas funciones siguen formando parte de la idea de YourDesktop, pero las más complejas se dejarán para ampliaciones si el tiempo lo permite. Tendremos prioridad en conseguir una primera versión completa y funcional antes de añadir más módulos.

### CRUD principal: tareas académicas

| Operación | Funcionamiento |
|---|---|
| Crear | Añadir una tarea indicando su título, asignatura, fecha de entrega y descripción opcional. |
| Leer | Consultar las tareas propias, ver su detalle y filtrarlas por asignatura o estado. |
| Actualizar | Modificar los datos de una tarea o marcarla como terminada. |
| Eliminar | Borrar una tarea propia después de confirmar la acción. |

Los formularios validarán los campos obligatorios y las fechas en Angular. El backend comprobará de nuevo los datos y que la tarea pertenece al usuario autenticado antes de realizar cualquier operación en la base de datos.

### Perfiles de usuario

| Usuario | Permisos |
|---|---|
| Sin registro (invitado) | Consultar la página inicial, el catálogo público de estudios y el buscador bibliográfico. Registrarse o iniciar sesión. No puede acceder a escritorios privados. |
| Registrado | Gestionar su perfil, cursos, asignaturas, tareas y calendario. Cada usuario solo tendrá acceso a sus datos personales. |
| Administrador | Gestionar las cuentas, los roles y el catálogo de orientación. Podrá administrar contenidos públicos; no tendrá acceso indiscriminado a información privada de estudiantes. |

Las rutas privadas estarán protegidas tanto en Angular como en Laravel. La sesión caducará por inactividad, con un tiempo que se concretará en la fase de diseño, y se solicitará un nuevo inicio de sesión.

### API pública externa

Se propone integrar la **Open Library Search API** en la biblioteca de YourDesktop. Permitirá buscar referencias bibliográficas por título o autor, consultar los resultados y mostrar información como el título, autores y año de publicación.

El backend realizará peticiones HTTP a `https://openlibrary.org/search.json` y tratará los datos JSON recibidos. Se limitará el número de resultados, se validarán los campos y se controlarán posibles errores o demoras del servicio. Si no está disponible, el resto del escritorio seguirá funcionando.

[Documentación de Open Library Search API](https://openlibrary.org/dev/docs/api/search).

## 2. Tecnologías previstas

| Capa | Tecnología | Uso |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript/TypeScript, Angular y Bootstrap 5 | Interfaz SPA, componentes reutilizables, formularios y diseño adaptable. |
| Backend | PHP 8 y Laravel | API REST, autenticación, permisos, validación y lógica de la aplicación mediante MVC y Eloquent. |
| Base de datos | MySQL | Usuarios, cursos, asignaturas, tareas y catálogo académico. Claves foráneas, índices en campos de búsqueda y transacciones en operaciones que lo necesiten. |
| API externa | Open Library Search API | Búsqueda bibliográfica mediante HTTP y JSON. |
| Despliegue | Docker y Docker Compose | Entorno reproducible con servicios separados, redes internas y volúmenes persistentes. |
| Servidor y proxy inverso | Nginx y certificado SSL/TLS local | Entrada por HTTPS y distribución de peticiones al frontend o a la API. |
| Diseño y desarrollo | Figma, VS Code, MySQL Workbench, Draw.io | Bocetos, programación y diagramas. |
| Control de versiones | Git, GitHub, Projects, Issues y Milestones | Organización del trabajo, revisión de cambios y seguimiento de las fases. |

Leaflet y OpenStreetMap se contemplan como opciones para una futura ampliación de mapas.

## 3. Fases del proyecto

| Fase | Actividades | Entregables |
|---|---|---|
| 1. Planificación | Concretar el alcance, elegir las tecnologías, estimar el esfuerzo, redactar los documentos previos y preparar la organización de GitHub. | README.md, ESTUDIO_VIABILIDAD.md, ANALISIS_RIESGOS.md y organización de tareas e hitos. |
| 2. Análisis de requisitos y diseño | Definir requisitos, operaciones del CRUD, permisos de los tres perfiles y contrato con la API externa. Diseñar base de datos, pantallas y arquitectura de contenedores. | Diagrama E-R, esquema de tablas, wireframes, definición de rutas y diagrama de despliegue. |
| 3. Implementación | Preparar el entorno Docker, implementar MySQL, autenticación y API REST en Laravel. Desarrollar las pantallas en Angular y Bootstrap, integrar el CRUD, catálogo y API externa, y configurar Nginx con HTTPS. | Código fuente, migraciones de base de datos, Dockerfile, docker-compose.yml y configuración de Nginx/SSL. |
| 4. Pruebas y validaciones | Probar el CRUD, formularios, permisos, expiración de sesión, respuesta ante fallos de la API y persistencia de datos. Corregir errores y revisar accesibilidad, diseño responsive y rendimiento. | Registro de pruebas, issues de errores corregidos mediante PR y revisión de rendimiento y seguridad. |
| 5. Documentación final | Explicar la instalación y el despliegue, documentar el uso real de la aplicación con capturas, FAQ y errores habituales, recopilar los prompts de IA utilizados, si procede, y su justificación y preparar la defensa. | manual_tecnico.md, manual_usuario.md, registro de prompts y presentación. |

## 4. Cronograma provisional e hitos

El cronograma se expresa en semanas desde el inicio de esta planificación, no como fechas oficiales de entrega. Es una primera estimación de 12 semanas y 180 horas de trabajo conjunto (90 horas por integrante si se reparte de forma equilibrada). Se revisará antes de iniciar la programación según el calendario de clase, la dificultad de las tecnologías y el tiempo disponible.

| Fase | Semanas | Horas del equipo | Dependencia | Hito de control |
|---|---|---:|---|---|
| 1. Planificación | 1 | 12 | Ninguna | H1: documentación previa y alcance acordados. |
| 2. Análisis y diseño | 2–3 | 28 | H1 | H2: requisitos, diseño y arquitectura definidos. |
| 3. Implementación | 4–9 | 100 | H2 | H3: primera versión funcional y desplegada con HTTPS. |
| 4. Pruebas y validaciones | 10–11 | 24 | H3 | H4: pruebas principales superadas y errores críticos corregidos. |
| 5. Documentación final | 12 | 16 | H4 | H5: manuales y defensa preparados. |
| **Total** | **12** | **180** | | |

Dentro de la implementación prepararemos primero la estructura de datos, el entorno y la autenticación. A partir del contrato de la API, podremos desarrollar en paralelo el backend y las pantallas. Después se integrarán los módulos y se comprobará el despliegue completo. Guardaremos evidencias y redactaremos notas técnicas durante el desarrollo para no acumular toda la documentación al final.

Cada hito se asociará a un Milestone de GitHub para organizar las tareas y revisar los entregables correspondientes a cada fase.

## 5. Recursos y logística por fase

| Fase | Horas | Recursos | Organización |
|---|---:|---|---|
| 1 | 12 | Ordenadores personales, navegador, editor Markdown y GitHub. | Repositorio y tablero compartido, reparto de tareas y documentación previa. |
| 2 | 28 | Figma, Draw.io, MySQL Workbench y documentación oficial. | Revisar conjuntamente el modelo de datos, permisos, wireframes y arquitectura en una carpeta docs. |
| 3 | 100 | VS Code, Node.js, Angular CLI, PHP, Composer, Laravel, MySQL, Docker Desktop/Compose y OpenSSL. | Cada integrante trabajará en su rama; necesitaremos virtualización, conexión a Internet para dependencias y suficiente espacio en disco para imágenes Docker. |
| 4 | 24 | Navegadores, herramientas de desarrollo, Postman o equivalente, Lighthouse y cuentas de prueba. | Probar en móvil y escritorio, con los tres perfiles. Registrar fallos en GitHub Issues. |
| 5 | 16 | Editor Markdown, capturas y herramienta de presentación. | Completar manuales y ensayar la defensa entre los dos. |

### Reparto inicial de trabajo

- Hugo Martín: diseño de pantallas, frontend Angular/Bootstrap, escritorio y calendario.
- Hugo Pomares: backend Laravel, MySQL, autenticación, permisos e integración de búsquedas.
- Ambos: diseño de requisitos, Docker, integración, pruebas, documentación y revisión de cambios.

El reparto es orientativo. Los dos deberán comprender el funcionamiento de la aplicación completa para poder defenderla.

## 6. Arquitectura y despliegue previstos

La aplicación tendrá cuatro servicios principales:

| Servicio | Función |
|---|---|
| proxy-ssl (Nginx) | Recibir las peticiones del navegador por HTTPS, enviar las rutas de interfaz al frontend y las rutas /api al backend. |
| frontend-angular | Servir la aplicación SPA compilada. |
| backend-api | Ejecutar la aplicación Laravel y comunicarse con MySQL y Open Library. |
| database (MySQL) | Almacenar los datos de forma persistente. Solo tendrá acceso desde la red interna. |

El archivo `docker-compose.yml` definirá estos servicios, su red interna y un volumen nombrado para los datos de MySQL. Un Dockerfile por cada aplicación definirá sus dependencias y configuración. Las credenciales y la clave de aplicación se guardarán en `.env`, excluido de Git, y se compartirá únicamente una plantilla `.env.example` sin secretos.

Una vez implementado el entorno, el despliegue local se realizará así:

1. Clonar el repositorio y configurar las variables de entorno a partir de `.env.example`.
2. Configurar el certificado SSL/TLS local y añadir la resolución del dominio al archivo hosts del equipo (127.0.0.1).
3. Ejecutar `docker compose up -d --build` y aplicar las migraciones de Laravel.
4. Abrir la aplicación desde el dominio HTTPS particularizado.

Estos pasos corresponden al despliegue previsto en la Fase 3.

En la fase de pruebas se revisará el HTML semántico y SEO de las vistas públicas, la carga diferida de rutas e imágenes, la minificación al compilar Angular, la compresión Gzip en Nginx (Brotli si es compatible) y la caché de recursos estáticos. Se evaluará la opción PWA sin almacenar información privada de otros usuarios ni sesiones en caché.

## 7. Control de versiones y documentación

Se mantendrá la rama `main` como versión estable, `develop` para integrar cambios y ramas `feature/*` y `fix/*` para funcionalidades y correcciones. Cada cambio tendrá un commit descriptivo. Se revisarán las Pull Requests antes de integrar los cambios.

- [GitHub Projects](https://github.com/users/hpomgon7/projects/2): tablero, backlog y roadmap.
- [GitHub Issues](https://github.com/hpomgon7/YourDesktop/issues): tareas, incidencias y criterios de aceptación.
- [Milestones](https://github.com/hpomgon7/YourDesktop/milestones): se crearán los cinco hitos previstos para controlar el cierre de cada fase.

### Documentación

- [README.md](./README.md): presentación y planificación previa.
- [ESTUDIO_VIABILIDAD.md](./ESTUDIO_VIABILIDAD.md): estudio técnico, operativo, económico y legal.
- [ANALISIS_RIESGOS.md](./ANALISIS_RIESGOS.md): valoración y tratamiento de riesgos.
- `manual_tecnico.md` y `manual_usuario.md`: previstos para la Fase 5.