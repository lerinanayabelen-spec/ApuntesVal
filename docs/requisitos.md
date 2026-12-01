# Requisitos · ApuntesVal

## 1. Roles
| Rol | Quién es | Qué necesita conseguir |
|-----|----------|------------------------|
| Visitante | Persona sin cuenta o sin sesión iniciada | Consultar el catálogo público de apuntes y libros |
| Estudiante | Alumno/a que comparte y pide material | Subir recursos, solicitar préstamos y gestionar sus peticiones |
| Moderador/a | Persona que revisa material e incidencias | Aprobar/rechazar recursos y marcar devoluciones o incidencias |

## 2. Requisitos funcionales
| ID | El sistema permite… | Rol | Prioridad |
|----|---------------------|-----|-----------|
| RF-01 | buscar apuntes o libros por asignatura, curso o palabra clave | Visitante | M |
| RF-02 | ver la ficha de un recurso con su disponibilidad y descripción | Visitante | M |
| RF-03 | registrarse e iniciar sesión con una cuenta de estudiante | Estudiante | M |
| RF-04 | publicar un nuevo apunte o libro disponible para compartir o prestar | Estudiante | M |
| RF-05 | solicitar el préstamo de un recurso disponible por un plazo determinado | Estudiante | M |
| RF-06 | cancelar una solicitud de préstamo que aún esté pendiente | Estudiante | S |
| RF-07 | consultar el historial de préstamos activos y pasados | Estudiante | S |
| RF-08 | aprobar o rechazar recursos subidos antes de mostrarlos en el catálogo | Moderador/a | M |
| RF-09 | marcar un préstamo como devuelto o registrar una incidencia | Moderador/a | M |
| RF-10 | dejar una valoración o comentario breve sobre un recurso utilizado | Estudiante | C |

## 3. Requisitos no funcionales
| ID | Tipo | Requisito medible | ¿Cómo lo compruebo? |
|----|------|---------------------|---------------------|
| RNF-01 | Rendimiento | La búsqueda y carga del catálogo tarda menos de 2 segundos | Pestaña Red (Network) de las DevTools |
| RNF-02 | Responsive | Se ve y se usa bien en un ancho de 360 px | Modo dispositivo (360 px) de las DevTools |
| RNF-03 | Usabilidad | Solicitar un préstamo se completa en 3 clics o menos | Prueba con un compañero contando clics |
| RNF-04 | Seguridad | Solo admite PDF de hasta 10 MB y bloquea otros formatos hasta 10 MB por archivo | Subiendo archivos de prueba inválidos o pesados |
| RNF-05 | Accesibilidad | Formularios y botones tienen etiquetas accesibles | Comprobación con Lighthouse o inspector |
