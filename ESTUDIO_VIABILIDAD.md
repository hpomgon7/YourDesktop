# Estudio de viabilidad — YourDesktop (YD)

- **Proyecto:** YourDesktop.
- **Equipo:** Hugo Martín Toledano y Hugo Pomares González, 2º DAW del IES Abdera.
- **Dominio local propuesto:** `pomares-gonzalez-hugo.proyecto-daw.iesabdera.local`, pendiente de confirmación por el centro.

## 1. Objetivo y conclusión inicial

Este estudio sirve para comprobar si podemos desarrollar YourDesktop con los medios, conocimientos y tiempo que tenemos antes de empezar a programar.

El proyecto está pensado para reunir la organización académica, la orientación sobre estudios y la colaboración entre estudiantes. Al tratarse de una idea bastante amplia, hemos separado las funciones principales de las ampliaciones. El objetivo inicial es una aplicación funcional que permita gestionar estudios y tareas, consultar información académica y realizar búsquedas bibliográficas.

**Dictamen: proyecto viable para el alcance de la primera versión**, siempre que se controle el tiempo, se dediquen horas al aprendizaje de las tecnologías nuevas y no se añadan funciones complejas antes de terminar las obligatorias. El coste directo previsto para el desarrollo y la demostración local es de 0,00 €.

## 2. Viabilidad técnica

| Elemento | Tecnología elegida | Alternativa valorada | Motivo de la elección |
|---|---|---|---|
| Frontend | Angular + Bootstrap 5 | HTML, CSS y JavaScript sin framework | Angular permite dividir la interfaz en componentes, manejar formularios y conectar con la API REST. Bootstrap permite adaptar la interfaz a diferentes pantallas sin crear todos los estilos desde cero. |
| Backend | PHP 8 + Laravel | PHP sin framework o Python con Flask | Ya tenemos conocimientos básicos de PHP. Laravel facilita organizar el código mediante MVC, controlar rutas, usar Eloquent, validar formularios y proteger el acceso mediante middleware. |
| Base de datos | MySQL | MongoDB o ficheros de texto | Los usuarios, asignaturas y tareas tienen relaciones claras entre sí. MySQL permite usar claves foráneas, restricciones, índices y transacciones, y ya conocemos SQL. |
| Despliegue | Docker + Docker Compose | Instalar PHP y MySQL manualmente con XAMPP | Con Docker podemos reproducir el mismo entorno en los dos ordenadores, separar servicios y mantener los datos en volúmenes aunque se reconstruyan los contenedores. |
| Proxy inverso y HTTPS | Nginx + SSL/TLS local | Apache o exposición directa de puertos HTTP | Nginx permite usar un dominio único, distribuir las peticiones hacia Angular y Laravel, habilitar compresión Gzip y evitar exponer MySQL al navegador. |
| API externa | Open Library Search API | Crear un catálogo propio de libros | Permite consultar referencias existentes por título y autor mediante JSON sin mantener manualmente una base de datos de libros. El uso estará limitado a búsquedas de bajo volumen. |
| Gestión | Git y GitHub Projects, Issues y Milestones | Documentos o listas de tareas separados | Permite relacionar el avance de las tareas con los cambios de código y revisar el trabajo de ambos integrantes desde un mismo repositorio. |

Angular consumirá la API REST de Laravel a través del mismo dominio HTTPS. Laravel será responsable de acceder a MySQL y consultar la API bibliográfica, comprobar las entradas de los formularios y autorizar las operaciones. Esto evitará que el frontend se conecte directamente a la base de datos.

La parte más novedosa para nosotros será Angular y Laravel. Aunque ya tenemos una base de HTML, CSS, JavaScript, PHP y MySQL, necesitaremos practicar los frameworks antes de desarrollar los módulos principales. También probaremos Docker y el proxy desde el principio para no dejar problemas de despliegue para el final.

La API bibliográfica es pública y facilita una integración de tamaño manejable para la primera versión. Sus resultados servirán como referencias, no como descarga de libros protegidos. Consultaremos sus límites y condiciones antes de integrarla: [documentación de búsqueda](https://openlibrary.org/dev/docs/api/search) y [recursos para desarrolladores](https://openlibrary.org/developers).

## 3. Viabilidad operativa y temporal

El proyecto será desarrollado por dos personas, siguiendo las cinco fases de planificación, diseño, implementación, pruebas y documentación.

| Fase | Duración prevista | Horas de trabajo conjunto |
|---|---|---:|
| Planificación | Semana 1 | 12 |
| Análisis de requisitos y diseño | Semanas 2–3 | 28 |
| Implementación | Semanas 4–9 | 100 |
| Pruebas y validaciones | Semanas 10–11 | 24 |
| Documentación final | Semana 12 | 16 |
| **Total** | **12 semanas** | **180 h** |

La estimación equivale aproximadamente a 90 horas por persona. No es un plazo oficial: se ajustará al calendario real y se revisará al terminar cada fase.

Dentro de la Fase 3 se reservará tiempo inicial para aprender y probar Angular, Laravel y Docker; después se desarrollarán la autenticación y el CRUD de tareas, las vistas de organización, el catálogo académico y la búsqueda bibliográfica. Los módulos de mayor dificultad, como comunidades, mensajería, mapas avanzados y la compartición de archivos, no serán requisitos de la primera versión.

La fase de pruebas incluirá los tres perfiles (administrador, registrado e invitado), el CRUD completo, datos no válidos, expiración de sesiones, errores de Open Library y persistencia de MySQL. También se revisarán la accesibilidad, el diseño responsive, SEO semántico en páginas públicas, carga diferida, minificación, compresión Gzip/Brotli y caché de recursos estáticos. Se valorará PWA si el tiempo y la seguridad lo permiten.

Para organizarnos utilizaremos el tablero [YourDesktop - Desarrollo](https://github.com/users/hpomgon7/projects/2). Cada tarea tendrá responsable, estado y criterio de aceptación. Se ajustarán las issues existentes al alcance real y se crearán milestones por fase. Se revisará el progreso semanalmente entre los dos.

En caso de retrasos reduciremos las ampliaciones y mantendremos los requisitos mínimos de la asignatura. De esta forma podremos reservar tiempo para pruebas, manual técnico, manual de usuario y defensa.

## 4. Viabilidad económica y recursos

El planteamiento está pensado para no necesitar inversión adicional. Disponemos de ordenadores y conexión a Internet y utilizaremos un despliegue local para el desarrollo y la presentación académica.

| Recurso | Herramienta o modalidad | Coste directo previsto |
|---|---|---:|
| Ordenadores y conexión | Recursos disponibles de los integrantes | 0,00 € adicionales |
| Editor y diseño | VS Code, Figma en plan gratuito y Draw.io | 0,00 € |
| Frontend y backend | Angular, Bootstrap, PHP y Laravel (software libre) | 0,00 € |
| Base de datos | MySQL Community Edition | 0,00 € |
| Contenedores | Docker Engine/Compose o Docker Desktop para uso educativo | 0,00 € |
| Servidor y HTTPS | Nginx y OpenSSL con certificado local | 0,00 € |
| API externa | Open Library, consultas públicas de bajo volumen | 0,00 € |
| Repositorio y gestión | Git y plan gratuito de GitHub | 0,00 € |
| Dominio de demostración | Dominio local indicado por el centro | 0,00 € |
| **Total** | | **0,00 €** |

La estimación no incluye el valor de nuestras horas, electricidad o equipamiento que ya tenemos. Tampoco contempla la contratación de un servidor público o de un dominio de Internet. Si en el futuro decidimos publicar YourDesktop para usuarios reales, tendremos que volver a evaluar el coste, la seguridad, el alojamiento y el mantenimiento.

## 5. Viabilidad legal, seguridad y transparencia

YourDesktop manejará datos personales de estudiantes, algunos de ellos menores de edad. Antes de abrirlo al público se deberán comprobar los requisitos aplicables del RGPD y de la LOPDGDD y las condiciones de uso de los servicios externos. La primera versión se probará con cuentas y datos ficticios.

Medidas previstas:

- Solicitar únicamente los datos necesarios para crear la cuenta y prestar el servicio. Informar sobre su finalidad, conservación y eliminación y facilitar la gestión de los datos personales.
- No guardar contraseñas en texto plano; utilizar el sistema de hash de Laravel con bcrypt o Argon2.
- Comprobar la autenticación, el rol y la propiedad de los registros en el servidor en cada operación privada. La sesión caducará tras un periodo de inactividad.
- Validar las entradas tanto en Angular como en Laravel y utilizar Eloquent o consultas parametrizadas para evitar inyecciones SQL.
- Usar HTTPS mediante Nginx y el certificado local. Guardar credenciales en .env, fuera del repositorio, y no publicar datos personales en GitHub.
- Revisar las licencias y atribuciones del software, los recursos gráficos y los datos externos. No publicar materiales de terceros sin permiso.
- Si se desarrolla la parte social más adelante, será necesario diseñar mecanismos de privacidad, moderación, bloqueo y denuncia, y la restricción prevista de mensajería para menores de 16 años. Esta será una medida de diseño, no una garantía de cumplimiento legal.

En caso de utilizar inteligencia artificial como apoyo, se revisarán los resultados y se incluirán los prompts exactos, su finalidad y su justificación en la documentación final.

## Conclusión

Con los recursos actuales, YourDesktop puede ser viable como primera versión académica y demostración local. La condición principal será ajustar las funciones al tiempo del que dispongamos, aprender antes los frameworks y comprobar que el CRUD, los tres perfiles, la API pública y el despliegue Docker con HTTPS funcionan correctamente.
