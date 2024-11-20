# ¿Por qué usar Jira?

Elegir **Jira** como herramienta de gestión de proyectos puede ser una excelente opción por varias razones, dependiendo de las necesidades del equipo y el tipo de proyecto. Algunas de las principales ventajas son las siguientes:

## 1. Flexibilidad y Adaptabilidad
- **Flujos de trabajo personalizables**: Puedes configurar diferentes flujos según el tipo de proyecto o equipo, desde simples listas de tareas hasta procesos complejos de desarrollo.
- **Soporte para metodologías diversas**: Jira funciona bien con metodologías ágiles como Scrum, Kanban o incluso modelos híbridos. También puede ajustarse a proyectos tradicionales con un enfoque más lineal.

## 2. Gestión Integral de Proyectos
- **Seguimiento detallado**: Permite rastrear tareas, incidencias, bugs o cualquier tipo de elemento con información detallada, como prioridad, estado, responsable, etc.
- **Jerarquía de tareas**: Puedes desglosar proyectos en **épicas, historias, subtareas**, etc., para tener un control granular.

## 3. Colaboración y Transparencia
- **Visibilidad del progreso**: Los tableros y vistas permiten que todos en el equipo estén al tanto del estado del proyecto.
- **Notificaciones y comentarios**: Facilita la comunicación dentro de las tareas, manteniendo a todos alineados.

## 4. Informes y Métricas
- **Análisis en tiempo real**: Genera informes automáticos como **burndown charts**, **gráficos de flujo acumulado** o **informes de tiempo**, que ayudan a medir el desempeño y la productividad.
- **Datos para mejorar procesos**: Las métricas permiten identificar cuellos de botella o áreas de mejora.

## 5. Integraciones Potentes
Jira se integra fácilmente con otras herramientas populares como:
  - **Confluence**: Para documentación colaborativa.
  - **Bitbucket/GitHub**: Para seguimiento del código (En nuestro caso se intergraá con GitHub).
  - **Slack, Microsoft Teams**: Para comunicación.
  - **CI/CD Tools**: Integración con pipelines de desarrollo.

## 6. Escalabilidad
- Jira es ideal tanto para pequeños equipos como para grandes empresas. Ofrece opciones de configuración que escalan con el crecimiento del proyecto y la organización.

## 7. Ecosistema Atlassian y Marketplace
- Atlassian cuenta con un amplio **Marketplace** con complementos que añaden funcionalidades adicionales, desde automatización hasta herramientas específicas para DevOps, ITSM o marketing.

## 8. Soporte Multidispositivo
- Acceso desde web, aplicaciones móviles y notificaciones en tiempo real, lo que asegura que siempre estés al tanto de lo que ocurre.

---

## ¿Cuándo es especialmente buena opción?
- **Equipos de desarrollo de software**: Gracias a su enfoque en Agile y DevOps.
- **Proyectos complejos y colaborativos**: Ideal para proyectos con múltiples equipos interrelacionados.
- **Empresas que ya usan herramientas Atlassian**: La integración con Confluence, Bitbucket, etc., crea un ecosistema muy eficiente.

Si buscas una herramienta robusta y flexible que pueda adaptarse a diferentes proyectos y crecer con tu equipo, Jira es una gran opción.
---

# Planificación en Jira
En esta sección, se llevará a cabo la transferencia de la planificación inicial realizada en **ProjectLibre** al software especializado en la gestión de proyectos, **Jira**.

Una vez ha sido creado el proyecto es posible empezar a definir las diferentes **incidencias ("features")**, que ayudarán al desarrollo de dicho proyecto, y asignarlas a los **difernetes recursos ("los miembros del equipo")**

## Tipos de incidencia
Dentro de las incidencias podemos encontrar 4 tipos:
- **Tareas**: determinan las tareas que se llevan a cabo a lo largo del proyecto.
- **Error**: determinan fallos en la implementación de una subtarea/historia de usuario.
- **Historias de usuario**: determinan las diferentes historias de usuario que se han definido en ProjectLibre. Son los requisitos del proyecto
- **Épicas**: determinan las épicas en las que se agrupan las historias de usuario.
- **Subtareas o incidencias secundarias**: determinan las tareas en las que se descompnen cada una de las historias de usuario.

![imagen](https://github.com/user-attachments/assets/227d79d2-567b-4c92-bff9-7ef1858c61cb)

![imagen](https://github.com/user-attachments/assets/cea043d2-6333-4892-9848-4da94f86b0bd)

Para la estion de este proyecto se usarán las incidencias de **épica**, **historia de usuario** y **subtarea**.

---
Estas son las distintas épicas de este proyecto:
 - **EP1.Sistema de Autenticacion:** Se encargará de la función de registro de usuario así como del inicio y cierre de sesión. Los usuarios no podrán acceder al contenido de la pagina principal sin antes pasar por el registro/inicio de sesión. 
 - **EP2.Gestor de Perfiles:** Esta épica se encarga de todo lo relacionado con la creación y personalización de perfiles de cada usuario. Permitirá que los usuarios tengan disponibles varios perfiles desde los que visualizar el contenido, así como una ligera capacidad de personalización.
 - **EP3.Panel de Administrador:** El panel de administrador, será necesario para los proveedores de contenido, así como para los administradores de la web, permitirá añadir contenido y eliminarlo además de otras funciones como por ejemplo dar de baja usuarios que incumplan las normas.
 - **EP4.Motor de Búsqueda:** Esta épica consta de todas las funcionalidades relacionadas con la búsqueda de contenido, mediante varios tipos de filtros.
 - **EP5.Página Principal:** Es el objetivo final. Se encargará de agrupar todos los elementos previamente desarrollados y combinarlos para formar toda la interfaz con la que interactúe el usuario.

Con esto es posible empezar la planificación del proyecto a lo largo de los 4 Sprints que durará.
---
## Planificación de los sprints
Es importante destacar que al inicio de cada Sprint se llevarán a cabo varias reuniones de media hora cada una en las que se hablará acerca de lo que ser hará en ese sprint antes de empezar a desarrollar las historais de usuario, y acerca de lo que se ha hecho una vez ya se hayan desarrollado todas las historias de usuario. Estas on las denominadas **MGT**, también conocidas como **Metas de Gobierno de Tecnología de la Información (Management Goals for IT)**.

Al inicio de cada Sprint:
 - **Sprint grooming:** Revisar, clarificar y priorizar los elementos del backlog del proyecto, asegurando que el equipo esté alineado con los objetivos y listo para la planificación del próximo sprint. Durante esta reunión, se estima el esfuerzo necesario y se identifican dependencias para optimizar el flujo de trabajo.
 - **Sprint planning:** Durante esta sesión, se estima el esfuerzo requerido para cada tarea y se establece un plan de trabajo, asegurando que todos los miembros del equipo estén alineados y claros sobre sus responsabilidades.

Al final de cada Sprint:
 - **Sprint review:** Durante esta sesión, se evalúan los resultados obtenidos frente a los objetivos del sprint, se demuestran las funcionalidades desarrolladas y se discuten posibles ajustes al backlog en función de las nuevas informaciones y prioridades.
 - **Sprint retrospective:** En esta sesión, se identifican las prácticas que funcionaron bien, se analizan los desafíos enfrentados y se proponen mejoras para optimizar el trabajo en futuros sprints, fomentando un ambiente de aprendizaje continuo y colaboración.

Una vez explicado esto ya es posible definir cada una de las historias de usuario que se desarrollan en cada Sprint.

### Sprint 1 (21oct - 25oct)

![imagen](https://github.com/user-attachments/assets/8e475e7c-eb00-45ec-929d-29bddf9972ea)

- **HU1.Sistema de Registro (EP1):** Añade un usuario a la base de datos. El registro deberá estar conformado por un correo electrónico y una contraseña.
- **HU2.Iniciar Sesión (EP1):** El inicio de sesión se encargará de dejar acceder a los usuarios al contenido mediante la introducción de su correo y contraseña previamente registrados.
- **HU3.Cerrar Sesión (EP1):** El cierre de sesión permitirá a los usuarios salir de su cuenta, desconectándolos del sistema de manera segura y finalizando su acceso al contenido. Esta acción invalidará su sesión actual, asegurando que ningún acceso no autorizado pueda continuar utilizando la cuenta.

### Sprint 2 (28oct - 1nov)

![imagen](https://github.com/user-attachments/assets/50fdbba1-ea5e-4da8-84da-05ee6ce0a955)

- **HU4.Añadir Perfil (EP2):** La funcionalidad de crear perfil permitirá a los usuarios añadir varios perfiles dentro de una cuenta, cada uno con preferencias y configuraciones personalizadas, ofreciendo una experiencia individualizada para cada usuario de la cuenta.
- **HU5.Eliminar Perfil (EP2):** La funcionalidad de eliminar perfil permitirá a los usuarios borrar un perfil de su cuenta, eliminando su configuración y preferencias asociadas de manera permanente.
- **HU6.Añadir contenido (EP3):** Está funcionalidad permitirá a los adminstradores añadir contenido (series, películas, etc).
- **HU7.Eliminar Contendio (EP3):**  Permite a los administradores borrar contenido.

### Sprint 3 (4nov - 8nov)

![imagen](https://github.com/user-attachments/assets/e8962fa6-594a-42e1-b2b5-12795e92b973)

- **HU8.Creador de Listas de Contenido Personalizadas (EP5):** Esta funcionalidad será la base para el resto de funciones que necesiten crear listas. Se limita a la creación de listas con contenido seleccionado.
- **HU9.Gestionar Listas de Contenido Destacado (EP3):** Permitirá la creación de listas de contenido, las cuales serán mostradas en la página principal.
- **HU10.Generar Recomendaciones (EP5):** Esta función se encargará de crear listas de contenido personalizadas para cada usuario en función del contenido visto por el usuario.
- **HU14.Mostrar Contenido en la Página Principal (EP5):** La página principal mostrará una selección personalizada de contenido para cada perfil, con recomendaciones basadas en preferencias y visualizaciones previas. Los usuarios podrán explorar diferentes categorías, descubrir nuevos títulos, y acceder a contenido destacado, todo diseñado para ofrecer una experiencia de navegación fluida y personalizada.

### Sprint 4 (11nov - 15nov)

![imagen](https://github.com/user-attachments/assets/0154ad13-e3c0-4420-b7e2-ed9104d1de3a)

- **HU15.Reproductor Multimedia (EP5):** Se encargará de reproducir el contenido de la página, contara con opciones como la configuración de calidad, ajustar el volumen entre otros.
- **HU11.Búsqueda de Contenido por Nombre (EP4):** Permitirá buscar el contenido directamente por su nombre.
- **HU12.Dar de Baja Usuario (EP3):** Permite a los administradores borrar la cuenta de personas que incumplan las normas.
- **HU13.Modificar Perfil (EP2):** La funcionalidad de modificar perfil permitirá a los usuarios editar la información y preferencias de un perfil existente, ajustando configuraciones como el nombre, idioma o las recomendaciones personalizadas.
---

Al final se cuenta con un cronograma en el que se pueden observar las ditintas **épicas** y las **historias de usuario** que las componen así como su diración a lo largo del proyecto en los diferentes Sprints.

![imagen](https://github.com/user-attachments/assets/7cc069ba-c7c9-4542-b4b2-107e92d826d1)