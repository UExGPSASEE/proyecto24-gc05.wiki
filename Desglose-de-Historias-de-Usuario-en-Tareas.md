# Desglose de Historias de Usuario en Tareas 

## ¿Por qué dividir en subtareas?
 
Previamente, se han desarrollado todas **las Historias de Usuario (HU)** previstas para su implementación y se ha asignado cada una al sprint correspondiente. El siguiente paso es dividir las **Historias de Usuario** en tareas específicas. Esta subdivisión permite asignar responsabilidades individuales a diferentes integrantes del equipo, asegurando que cada tarea tenga un encargado dedicado a completarla. Dividir una **HU** en tareas es esencial, ya que facilita la colaboración cuando una HU requiere la participación de varias personas, optimizando así la secuencia y la eficiencia del trabajo. 

De esta forma el desglose en tareas permite un trabajo de forma organizado y se **asegura de que cada participante contribuya al objetivo global** de la historia de usuario, aumentando así la productividad.

Este desglose en tareas se realiza al inicio de cada sprint como parte fundamental de las actividades de gestión. Este proceso incluye las sesiones de **Sprint Grooming** y **Sprint Planning**, en las cuales se definen las tareas específicas que se ejecutarán para cada **Historia de Usuario (HU)** y se asignan los responsables correspondientes. Estas actividades aseguran que el trabajo esté claramente planificado y organizado antes de comenzar el desarrollo.

## Trabajo paralelo
  Las subtareas de cada historia de usuario se realizarán de forma simultanea, salvo las tareas de **integración**, que necesitan de la lógica interna y de las interfaces creadas en las otras subtareas de dicha Historia de Usuario para poder llevarse a cabo.

## Sprint 1.

El objetivo principal de este sprint es implementar las funcionalidades básicas relacionadas con el sistema de autenticación, permitiendo a los usuarios registrarse, iniciar sesión y cerrar sesión de manera efectiva.

Poseemos las siguientes **Historias de Usuario**:

- **HU1.Sistema de Registro (EP1).** 

- **HU2.Iniciar Sesión (EP1).** 

- **HU3.Cerrar Sesión (EP1).** 

Tras el **Sprint Grooming** y **Sprint Planning** nos decantamos por la siguiente subdivisión:

- **HU1.Sistema de Registro:**
  - **T1.Creación de base de datos de usuarios (Pedro Moreno Calderón):** Configurar un sistema de base de datos para gestionar perfiles y detalles asociados. Implementar un esquema para almacenar información de identidad y preferencias.

  - **T2.Funcionalidad de registro (Alejandro Barrena Millán):** Desarrollar funcionalidad en el backend para almacenar nuevos registros, guardando en la base de datos usuarios, los datos del usuario.
  
  - **T3.Interfaz de registro (Raúl Martín-Romo Sánchez):** Diseñar en el frontend una interfaz intuitiva para el registro. Crear formulario visual para la captura de datos de usuario.
  
  - **T4.Integración (Pablo Natera Mucñoz):** Conectar el backend con la interfaz de registro para enviar y recibir datos de usuario. Asegurar la comunicación fluida entre ambos sistemas para el almacenamiento de nuevos registros.
  
- **HU2.Iniciar Sesión:** 
  - **T5.Funcionalidad de iniciar sesión (Alejandro Barrena Millán):** Crear lógica en el backend para validar el acceso de usuarios. Manejar credenciales (correo y contraseña) y gestionar autenticación segura.

  - **T6.Creación de la interfaz de inicio de sesión (Pedro Moreno Calderón):** Diseñar interfaz para ingresar credenciales de usuario. Configurar formulario con campos para usuario y contraseña.
  
  - **T7.Integración (Pedro Moreno Calderón):** Vincular la interfaz de inicio de sesión con el backend para autenticar usuarios. Asegurar el envío y recepción de datos de inicio de sesión.
  
- **HU3.Cerrar Sesión:**
  - **T8.Funcionalidad de cierre de sesión (Raúl Martín-Romo Sánchez):** Crear en el backend una función para desconectar al usuario y borrar su sesión activa.

  - **T9.Creación de la interfaz de cierre de sesión (Pablo Natera Muñoz):** Añadir un botón para cerrar sesión en la interfaz de usuario.

  - **T10.Integración (Pablo Natera Muñoz):** Integrar lógica con la interfaz


## Sprint 2.

El objetivo principal de este sprint es implementar las funcionalidades  relacionadas con la creación de perfiles dentro de cada cuenta así como las funcionalidades basicas del panel de administrador como lo son subir y eliminar contenido a la platadorma. 

Poseemos las siguientes **HU**:

- **HU4.Añadir Perfil (EP2).** 

- **HU5.Eliminar Perfil (EP2).** 

- **HU6.Añadir contenido (EP3).** 

- **HU7.Eliminar Contendio (EP3).**  

Tras el **Sprint Grooming** y **Sprint Planning** nos decantamos por la siguiente subdivisión:

- **HU4.Añadir Perfil:**
  - **T11.Crear formulario para añadir nuevo perfil (Pablo Natera Muñoz):** Formulario para añadir un nuevo perfil, donde el usuario ingresa un nombre y selecciona un avatar entre opciones predeterminadas. Incluye botones para confirmar o cancelar, con validación para evitar nombres duplicados o vacíos.

  - **T12.Creación de interfaz para elegir y añadir perfil (Raúl Martín-Romo Sánchez):** Diseño de una interfaz inicial con tarjetas de perfiles donde el usuario puede seleccionar o añadir uno nuevo. Al hacer clic en "+" para llegar al formulario de añadir perfil.

  - **T13.Crear lógica de añadir perfil (Raúl Martín-Romo Sánchez):** Crear todo el backend necesario para añadir los perfiles a la base de datos de usuarios.
  
  - **T14.Integración (Pablo Natera Muñoz):** Integración de la interfaz con el backend.
  
- **HU5.Eliminar Perfil:** 
  - **T15.Añadir botón para administrar la eliminación de perfiles (Pablo Natera Muñoz):** Añadir un botón en la página de elegir perfiles, que lleve a la página de administración de perfiles, desde donde se puedan borrar los perfiles.
  
  - **T16.Interfaz de administración de eliminación de perfiles(Raúl Martín-Romo Sánchez):** Interfaz de administración que muestra una lista de perfiles con opción de eliminación, permitiendo al usuario eliminar perfiles tras una confirmación. Incluye botones de "Eliminar" junto a cada perfil y un mensaje de confirmación para evitar eliminaciones accidentales.

  - **T17.Lógica de borrado de perfil (Raúl Martín-Romo Sánchez):** Backend para la funcionalidad de borrado de perfil.
  
  - **T18.Integración (Pablo Natera Muñoz):** Integrar la interfaz con el backend.
  
- **HU6.Añadir Contenido:**
  - **T19.Creación de interfaz de administrador (Alejandro Barrena Millán):** Crear el diseño de la interfaz del panel de administrador, al cual se irán añadiendo las distintas funciones del administrador.

  - **T20.Creación de la base de datos de contenido (Alejandro Barrena Millán):** Configurar un sistema de base de datos para gestionar el contenido y detalles asociados. 

  - **T21.Lógica de añadir contenido (Pedro Moreno Calderón):** Backend de la funcionalidad de añadir contendo.
  
  - **T22.Integración (Alejandro Barrena Millán):** Integrar el backend con la interfaz.
  
- **HU7.Eliminar Contenido:**
  - **T23.Implementar funcionalidad de eliminar contenido en la interfaz de administrador(Alejandro Barrena Millán):** Añadir botón de eliminar contenido en la interfaz del administrador.
  - **T24.Lógica de eliminación de contenido (Pedro Moreno Calderón):** Backend para la eliminaciñon de contenido.
  - **T25.Integración (Alejandro Barrena Millán):** Integración del backend con la interfaz.

## Sprint 3.

El objetivo principal de este sprint es implementar las funcionalidades que son necesarias para poder mostrar contenido en la página principal, así como la propia funcionalidad de mostrar contenido en la página principal.

Poseemos las siguientes **HU**:

- **HU8.Creador de Listas de Contenido Personalizadas (EP5).** 

- **HU9.Gestionar Listas de Contenido Destacado (EP3).** 

- **HU10.Generar Recomendaciones (EP5).**

- **HU14.Mostrar Contenido en la Página Principal (EP5).** 

Tras el **Sprint Grooming** y **Sprint Planning** nos decantamos por la siguiente subdivisión:

- **HU8. Creador de Listas de Contenido Personalizadas:**
  - **T26. Funcionalidad de Crear Listas (Raúl Martín-Romo Sánchez):** Se puede juntar el contenido en listas, en este caso se trata de la lista personalizada del usuario que lo añade manualmente.

  - **T27. Interfaz de "Mi lista" del usuario (Pablo Natera Muñoz):** Crear la interfaz de la lista de contenido que puede guardar el usuario. 

  - **T28. Integración (Pablo Natera Muñoz):** Integrar la creación de la lista con la interfaz.
  
- **HU9. Gestionar Listas de Contenido Destacado:** 
  - **T29. Añadir opción de crear lista de contenido (Raúl Martín-Romo Sánchez):** Añadir a la interfaz del gestor un botón para acceder a la interfaz de gestionar listas de contenido destacado.

  - **T30. Interfaz de gestión de listas de contenido destacado (Pablo Natera Muñoz):** Crear una interfaz para gestionar las listas de contenido (Crear listas, modificar listas y eliminar listas).
  
  - **T31. Funcionalidad de gestionar listas de contenido destacado (Alejandro Barrena Millán):** Implementar la lógica de las listas de contenido.
  
  - **T32. Integración (Pedro Moreno Calderón):** Integrar la interfaz con el backend de las listas de contenido destacado

- **HU10. Generar Recomendaciones:**
  - **T33. Análisis automatizado de contenido visualizado (Alejandro Barrena Millán):** Analizar el contenido visto y visitado por el usuario

  - **T34. Generar lista de recomendaciones (Pedro Moreno Calderón):** Tomar el contenido resultante del análisis previo y mostrarlo en la interfaz del usuario. 

- **HU14. Mostrar Contenido en la Página Principal:**
  - **T35. Interfaz página principal (Raúl Martín-Romo Sánchez):** Creación de la interfaz de la página principal donde se mostrarán todas las listas, se podrá acceder al inicio de sesión y a los perfiles.

  - **T36. Integración con listas de contenido destacado (Pedro Moreno Calderón):** Integrar todas las listas de contenido destacado.

  - **T37. Integración con listas de recomendaciones (Pablo Natera Muñoz):** Integrar las listas con contenido recomendado con la interfaz.

  - **T38. Integración con el gestor de autentificación (Alejandro Barrena Millán):** Integrar el gestor de autentificación de tal forma que se pueda acceder a él desde la pagina principal.


## Sprint 4.

El objetivo principal de este sprint es implementar el reproductor multimedia así como algunas funcionalidades extras que mejoran la experiencia del usuario.

Poseemos las siguientes **HU**:

- **HU15.Reproductor Multimedia (EP5).** 

- **HU11.Búsqueda de Contenido por Nombre (EP4).** 

- **HU12.Dar de Baja Usuario (EP3).**

- **HU13.Modificar Perfil (EP2).** 

Tras el **Sprint Grooming** y **Sprint Planning** nos decantamos por la siguiente subdivisión:

- **HU11. Búsqueda de Contenido por Nombre:**
  - **T39.Añadir barra de búsqueda (Pedro Moreno Calderón):** Añadir una barra de búsqueda en la cabecera de la web para poder buscar por el nombre del contenido.

  - **T40.Funcionalidad de búsqueda por nombre (Pablo Natera Muñoz):** Crear la funcionalidad de, dado un nombre, buscar el contenido que tenga ese nombre.

  - **T41.Integración (Pedro Moreno Calderón):** Integrar barra de búsqueda con la funcionalidad de buscar por nombre.
  
- **HU12. Dar de Baja Usuario:** 
  - **T42.Añadir botón en el panel de administrador (Pedro Moreno Calderón):** Añadir un botón en la interfaz del administrador para poder acender a la gestión de usuarios donde se pueden eliminar.

  - **T43.Interfaz de gestión de usuario (Pedro Moreno Calderón):** Crear interfaz donde se pueden ver todos los usuarios y se pueden eliminar.
  
  - **T44.Funcionalidad de baja de usuario (Pablo Natera Muñoz):** Crear la funcionalidad de eliminar a un usuario.

  - **T45.Integración (Pedro Moreno Calderón):** Integrar la funcionalidad de eliminar perfiles con la interfaz de la gestión.

- **HU13. Modificar Perfil:**
  - **T46.Interfaz de modificación de perfil (Raúl Martín-Romo Sánchez):** Añadir la opción de modificar perfil en la página de selección de perfiles y crear una interfaz para editar los campos del perfil.
  
  - **T47.Funcionalidad de modificación de perfil (Alejandro Barrena Millán):** Crear la funcionalidad para que se guarden en la base de datos los cambios hechos al perfil.
  
  - **T48.Integración (Raúl Martín-Romo Sánchez):** Integrar la interfaz de modificar perfil con su funcionalidad.

- **HU15. Reproductor Multimedia:**
  - **T49.Interfaz del reproductor (Raúl Martín-Romo Sánchez):** Crear interfaz de reproducción (Botón de pausa, barra de reproducción, volumen y ajustes de calidad).

  - **T50.Funcionalidad de reproducir contenido (Alejandro Barrena Millán):** Crear la funcionalidad de reproducir el contenido abriendo el fichero de video al elegir la opción de empezar a reproducir el contenido.

  - **T51.Funcionalidad de los controles (Alejandro Barrena Millán):** Crear funcionalidad de los botones de pausar y continuar, subir y bajar volumen, cambiar calidad de video y adelantar y atrasar el video con la barra de reproducción.
  
  - **T52.Integración (Raúl Martín-Romo Sánchez):** Integrar la interfaz de video con todas las funcionalidades.

