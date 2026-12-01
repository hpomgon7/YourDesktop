# Análisis de riesgos — YourDesktop (YD)

- **Proyecto:** YourDesktop.
- **Equipo:** Hugo Martín Toledano y Hugo Pomares González, 2º DAW del IES Abdera.

## 1. Metodología y escala de valoración

Antes de empezar a programar identificamos los problemas que podrían afectar al proyecto. Cada riesgo se valora multiplicando su probabilidad (P) por su impacto (I):

**Valor del riesgo = P × I**

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Muy baja: poco probable. | Insignificante: no afecta al avance. |
| 2 | Baja: puede ocurrir, pero no es habitual. | Menor: necesita una corrección sencilla. |
| 3 | Media: puede aparecer durante el desarrollo. | Moderado: retrasa una tarea o afecta a una función. |
| 4 | Alta: es bastante probable. | Grave: bloquea un módulo o retrasa una fase. |
| 5 | Muy alta: es muy probable. | Catastrófico: impide la entrega o compromete gravemente los datos. |

| Nivel | P × I | Actuación |
|---|---:|---|
| 🟢 Bajo | 1–4 | Seguimiento normal. |
| 🟡 Medio | 5–9 | Aplicar medidas preventivas y revisar su evolución. |
| 🟠 Alto | 10–15 | Dar prioridad al riesgo y preparar la contingencia. |
| 🔴 Crítico | 16–25 | Actuar cuanto antes y resolver los bloqueos antes de avanzar. |

Los valores son estimaciones iniciales. La prevención indica qué haremos para reducir la posibilidad de que ocurra el problema; la contingencia indica cómo reaccionaremos si finalmente ocurre.

## 2. Registro de riesgos, prevención y contingencia

| ID | Área | Fase asociada | Riesgo | P | I | Nivel | Prevención | Contingencia | Responsable |
|---|---|---|---|---:|---:|---|---|---|---|
| R-01 | Planificación | 1. Planificación | Intentar desarrollar todos los módulos de YourDesktop desde el principio y no llegar a tiempo. | 4 | 5 | 🔴 20 (Crítico) | Definir la primera versión, establecer cinco hitos y priorizar el CRUD, roles, API y despliegue. | Posponer módulos secundarios como chat, comunidades o mapas avanzados y concentrar el trabajo en la versión mínima. | Ambos |
| R-02 | Aprendizaje | 2. Análisis y diseño | El tiempo necesario para aprender Angular y Laravel es mayor de lo estimado. | 4 | 4 | 🔴 16 (Crítico) | Practicar con un pequeño CRUD y estudiar la documentación oficial antes de implementar los módulos. | Revisar la estimación, dividir tareas difíciles y simplificar la interfaz sin quitar los requisitos obligatorios. | Ambos |
| R-03 | Docker y proxy | 3. Implementación | Fallan las redes de Docker, la resolución del dominio local o el certificado SSL/TLS. | 3 | 4 | 🟠 12 (Alto) | Diseñar la red interna, configurar el dominio y probar Nginx y HTTPS en una etapa temprana. | Consultar docker compose logs, comprobar nombres de servicios, configuración del proxy, resolución del hosts y certificado; corregir antes de la demo. | Hugo Pomares y Hugo Martín |
| R-04 | Base de datos | 3. Implementación | Se pierde información al reconstruir o eliminar contenedores de MySQL. | 2 | 4 | 🟡 8 (Medio) | Usar un volumen persistente, migraciones versionadas y copias de seguridad de datos de prueba. | Restaurar la base de datos desde la copia de seguridad y ejecutar las migraciones necesarias. | Hugo Pomares |
| R-05 | API externa | 3. Implementación | Open Library no responde, limita consultas o cambia los campos del JSON. | 3 | 3 | 🟡 9 (Medio) | Centralizar las peticiones, limitar resultados, respetar las condiciones de la API, validar el JSON y establecer un tiempo máximo de espera. | Mostrar un aviso y permitir reintentar después; ofrecer resultados cacheados si son válidos y mantener operativa la agenda. | Hugo Pomares |
| R-06 | Integración y sesión | 3. Implementación | Angular no se comunica correctamente con Laravel o la sesión caduca sin que la interfaz lo gestione. | 3 | 4 | 🟠 12 (Alto) | Definir las rutas de la API y servir ambas aplicaciones bajo el mismo dominio HTTPS con /api, proteger cookies y controlar errores de sesión. | Revisar el proxy, las credenciales de sesión y posibles errores CORS. Redirigir al login al caducar la sesión. | Ambos |
| R-07 | Roles y privacidad | 4. Pruebas y validaciones | Un usuario ve, modifica o elimina tareas de otro usuario por un fallo de permisos. | 3 | 5 | 🟠 15 (Alto) | Validar el rol y la propiedad de cada registro en Laravel; proteger rutas en Angular y diseñar pruebas para cada perfil. | Bloquear la ruta afectada, corregir la autorización y repetir pruebas cruzadas antes de publicar la versión. | Hugo Pomares |
| R-08 | Seguridad y GitHub | 3. Implementación | Se sube por error el .env o información personal al repositorio público. | 2 | 5 | 🟠 10 (Alto) | Añadir .env al .gitignore y versionar un .env.example sin claves. Usar cuentas ficticias y revisar cambios antes de hacer commit. | Revocar y regenerar credenciales, retirar el archivo y coordinar la limpieza del historial si procede; evaluar si se han expuesto datos personales. | Ambos |
| R-09 | Rendimiento | 4. Pruebas y validaciones | La aplicación funciona lentamente en móvil o falta tiempo para optimizarla. | 3 | 3 | 🟡 9 (Medio) | Aplicar HTML semántico, diseño adaptable, carga diferida y paginación desde la implementación. Reservar tiempo de pruebas. | Revisar con Lighthouse y DevTools, reducir recursos pesados, activar Gzip y corregir los cuellos de botella. | Hugo Martín |
| R-10 | Documentación | 5. Documentación final | Los retrasos de programación dejan poco tiempo para los manuales, el registro de prompts, si procede, y la defensa. | 4 | 4 | 🔴 16 (Crítico) | Guardar capturas, pasos de instalación y, si procede, prompts exactos durante todas las fases; reservar las últimas semanas para pruebas y documentación. | Congelar funciones nuevas, recopilar las evidencias disponibles y repartir los manuales entre los dos antes de la defensa. | Ambos |

## 3. Matriz visual de riesgos 5×5

En cada celda aparece el resultado de multiplicar probabilidad por impacto. Los identificadores R-01 a R-10 se colocan en su posición según la valoración de la tabla anterior.

| Probabilidad / Impacto | 1 Insignificante | 2 Menor | 3 Moderado | 4 Grave | 5 Catastrófico |
|---|---|---|---|---|---|
| 5 Muy alta | 🟡 5 | 🟠 10 | 🟠 15 | 🔴 20 | 🔴 25 |
| 4 Alta | 🟢 4 | 🟡 8 | 🟠 12 | 🔴 16: R-02, R-10 | 🔴 20: R-01 |
| 3 Media | 🟢 3 | 🟡 6 | 🟡 9: R-05, R-09 | 🟠 12: R-03, R-06 | 🟠 15: R-07 |
| 2 Baja | 🟢 2 | 🟢 4 | 🟡 6 | 🟡 8: R-04 | 🟠 10: R-08 |
| 1 Muy baja | 🟢 1 | 🟢 2 | 🟢 3 | 🟢 4 | 🟡 5 |

**Leyenda:** 🟢 Bajo (1–4), 🟡 Medio (5–9), 🟠 Alto (10–15), 🔴 Crítico (16–25).

Los riesgos R-01, R-02 y R-10 son los más importantes inicialmente. La amplitud de YourDesktop, el aprendizaje de los frameworks y la complejidad de la implementación pueden afectar directamente a los plazos. También prestaremos especial atención al riesgo R-07 porque los datos de los estudiantes deben quedar protegidos.

## 4. Seguimiento continuo

Revisaremos los riesgos al final de cada una de las cinco fases y durante las reuniones de seguimiento. Se anotarán los cambios de probabilidad o impacto, las medidas tomadas y cualquier riesgo nuevo.

Cuando se produzca un problema, se registrará en [GitHub Issues](https://github.com/hpomgon7/YourDesktop/issues) indicando el identificador de riesgo, descripción, prioridad, responsable y fase. Se incorporará al [tablero de GitHub Projects](https://github.com/users/hpomgon7/projects/2) y se asociará al milestone de la fase correspondiente.

Los errores de código se resolverán en una rama de corrección, mediante una Pull Request revisada por el otro integrante. Las incidencias no se marcarán como resueltas hasta comprobar la corrección. Si un riesgo crítico sigue bloqueando el trabajo, revisaremos el alcance y la planificación antes de pasar a la siguiente fase.