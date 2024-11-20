
# **Requisitos del Proyecto - StreamEx**

En esta sección, definimos los requisitos funcionales y no funcionales del proyecto **StreamEx**, los cuales describen lo que la plataforma debe lograr y cómo debe comportarse. Estos requisitos están alineados con las necesidades del público objetivo, actores involucrados y las características del producto.

## **Requisitos Funcionales**

1. **Sistema de registro y autenticación de usuarios**  
   Los usuarios deben poder registrarse con una dirección de correo electrónico válida y establecer una contraseña segura. Deben poder iniciar sesión y cerrar sesión desde cualquier dispositivo compatible.

2. **Gestión de perfiles múltiples**  
   Cada cuenta debe permitir la creación de varios perfiles de usuario. Estos perfiles serán personalizables y podrán ajustarse para diferentes públicos, como perfiles infantiles con restricciones de contenido.

3. **Visibilidad de Perfiles de Usuarios**  
   Los usuarios podrán visitar los perfiles de otros usuarios en la aplicación. Al acceder a otro perfil, podrán ver su lista de películas favoritas y el historial de contenido visualizado. Esta funcionalidad facilitará el descubrimiento de nuevas películas y la posibilidad de compartir comentarios y valoraciones sobre el contenido.

4. **Navegación por el catálogo de contenido**  
   Los usuarios deben poder explorar la biblioteca de contenido de películas, series y documentales mediante filtros como género, popularidad, y recomendaciones personalizadas.

5. **Recomendaciones personalizadas**  
   La plataforma debe ofrecer recomendaciones basadas en el historial de visualización, las preferencias de género y las listas de favoritos de cada perfil de usuario.

6. **Reproducción de contenido en streaming**  
   Los usuarios deben poder reproducir videos en alta calidad desde la aplicación sin interrupciones, con opciones para elegir la resolución y adaptarse a las condiciones de la red.

7. **Creación y gestión de listas de favoritos**  
   Los usuarios podrán crear listas de favoritos para guardar contenido que desean ver más tarde o volver a ver en cualquier momento.

8. **Compartir contenido con amigos**  
   Se permitirá compartir enlaces de películas o series a través de redes sociales o aplicaciones de mensajería externas.

9. **Panel de administración para proveedores de contenido**  
   Los proveedores de contenido deben tener acceso a un panel donde puedan añadir, actualizar y eliminar contenido de la plataforma. También deben poder gestionar licencias y permisos.
   
10. **Panel de administración para administradores de la aplicación**  
    Los administradores de la aplicación tendran acceso a un panel que contara con funcionalidades como consultar estadisticas del contenido o dar de baja algun usario.

11. **Modo de Visualización Compartida**  
    Permite ver contenido de forma simultanea con otros usarios.
    
## **Requisitos No Funcionales**

1. **Escalabilidad**  
   La plataforma debe ser escalable, soportando un número creciente de usuarios simultáneamente sin afectar la calidad del servicio.

2. **Seguridad y protección de datos**  
   Se debe garantizar la protección de los datos personales de los usuarios, cumpliendo con las normativas vigentes de privacidad (como el GDPR). El contenido también debe estar protegido contra la piratería.

3. **Disponibilidad y tiempo de respuesta**  
   El sistema debe estar disponible al menos el 99.9% del tiempo, y el tiempo de respuesta del servidor debe ser óptimo para asegurar una experiencia fluida de usuario.

4. **Compatibilidad multiplataforma**  
   StreamEx debe ser accesible desde diferentes tipos de dispositivos, incluidos ordenadores de sobremesa, portátiles, tablets y smartphones.

5. **Interfaz de usuario intuitiva y accesible**  
   La plataforma debe ser fácil de usar para todos los grupos de edad, con una navegación clara y accesible que siga las mejores prácticas de usabilidad y diseño web.


## **Desglose por granularidad**


| RF  | Nombre  | Desglose  |
|-----------|-----------|-----------|
| RF1    | Sistema de registro y autenticación de usuarios 🔐    | - Iniciar Sesión  <br> - Cerrar Sesión  <br> - Registrarse     |
| RF2  | Gestión de perfiles múltiples 👤    | - Crear Perfil  <br> - Modificar Perfil  <br> - Eliminar Perfil     |
| RF3    | Navegación por el catálogo de contenido 📚    | - Búsqueda de contenido por nombre  <br> - Búsqueda de contenido por filtros  <br> - Mostrar contenido en la página principal     |
| RF4    | Recomendaciones personalizadas 🤖   | - Generar recomendaciones  |
| RF5    | Reproducción de contenido en streaming 🎥    | - Reproductor multimedia  <br> - Inicio y pausa <br> - Velocidad de reproducción  |
| RF6    | Creación y gestión de listas de favoritos ❤️    | - Creador de listas de contenido <br> - Gestión de listas personalizadas    |
| RF7    | Compartir contenido con amigos 🤝    | - Botón de compartir <br> - Envío de recomendaciones por redes sociales    |
| RF8    | Panel de administración para proveedores de contenido 🛠️    | - Añadir contenido <br> - Eliminar contenido <br> - Consultar estadísticas de contenido     |
| RF9    |Panel de administración para administradores de la aplicación 🛠️    | - Consultar estadísticas de contenido <br> -Dar de baja usuario <br> -Crear listas de contenido destacado    |
| RF10    |Visibilidad de Perfiles de Usuarios 👥    | - Acceso a Perfiles de Usuarios <br> -Visualización de Películas Favoritas <br> -Historial de Visualización <br> -Valoraciones y Comentarios  |
| RF11    |Modo de Visualización Compartida 👥    | - Reproduccion simultanea entre usuarios. |


# **Requisitos granulados**


1. **Iniciar Sesión** 🔑  
   - El usuario debe proporcionar credenciales válidas (correo electrónico y contraseña).  
   - Debe existir un sistema de verificación que autentique al usuario y le permita acceder a su cuenta.  
   - Se podría agregar una opción de recuperación de contraseña en caso de que el usuario la haya olvidado.  

2. **Cerrar Sesión** 🚪  
   - El usuario debe poder salir de su cuenta de manera segura.  
   - La sesión debe invalidarse para evitar accesos no autorizados desde el mismo dispositivo u otros.  

3. **Registrarse** 📝  
   - Los usuarios deben poder crear una nueva cuenta proporcionando información básica (nombre, correo, contraseña).  
   - Debe incluir validaciones para asegurar que el correo es único y la contraseña cumpla con requisitos mínimos de seguridad.  

4. **Crear Perfil** 👤  
   - Una vez registrado, el usuario debe poder crear múltiples perfiles dentro de su cuenta.  
   - Cada perfil puede tener preferencias personalizadas como nombre, idioma y preferencias de contenido.  

5. **Modificar Perfil** ✏️  
   - Los usuarios deben poder editar información de sus perfiles, como nombre, imagen de perfil, idioma y configuraciones de contenido.  
   - Los cambios deben reflejarse inmediatamente al actualizar el perfil.  

6. **Eliminar Perfil** 🗑️  
   - El usuario debe poder eliminar un perfil sin afectar los otros perfiles de su cuenta.  
   - Antes de eliminar, se debe pedir una confirmación para evitar borrados accidentales.  

7. **Búsqueda de contenido por nombre** 🔍  
   - Los usuarios deben poder buscar contenido directamente mediante un campo de texto ingresando el nombre de la película o serie.  
   - El sistema debe ofrecer resultados en tiempo real a medida que el usuario escribe.  

8. **Búsqueda de contenido por filtros** 🎛️  
   - Los usuarios deben tener la opción de filtrar contenido por diferentes categorías, como género, año de lanzamiento, calificación, etc.  
   - El sistema debe permitir combinar múltiples filtros para hacer la búsqueda más precisa.  

9. **Mostrar contenido en la página principal** 🏠  
   - La aplicación debe mostrar recomendaciones personalizadas para cada perfil en la pantalla de inicio.  
   - La aplicación debe generar listas de contenido en la pantalla de inicio.  
   - Estas recomendaciones deben basarse en el historial de visualización y preferencias del usuario.  

10. **Generar recomendaciones** 🤖  
    - La aplicación debe utilizar algoritmos de recomendación para sugerir contenido basado en el historial de reproducción y las preferencias del usuario.  
    - El algoritmo puede tener en cuenta patrones de comportamiento, géneros vistos con frecuencia y tendencias actuales de otros usuarios.  

11. **Reproductor multimedia** 🎥  
    - La aplicación debe contar con un reproductor que permita la visualización de contenido en streaming.  
    - El reproductor debe tener controles básicos como reproducir, pausar, avanzar/retroceder, ajustar volumen, y seleccionar calidad de video.  
    - También debe soportar subtítulos y múltiples pistas de audio si están disponibles.  

12. **Creador de listas de contenido** 📋  
    - Los usuarios deben poder crear y organizar listas personalizadas de contenido, como "Favoritos" o "Ver más tarde".  
    - Las listas deben poder editarse en cualquier momento, añadiendo o eliminando contenido según la preferencia del usuario.  

13. **Botón de compartir** 📤  
    - La aplicación debe incluir un botón para compartir contenido con amigos o en redes sociales.  
    - Los usuarios deben poder generar enlaces de contenido que otros puedan abrir directamente desde la plataforma.  

14. **Añadir contenido** ➕  
    - Los usuarios deben tener la opción de añadir contenido a sus listas o marcadores personales.  
    - Esta acción debe ser rápida y sencilla, y el contenido debe reflejarse inmediatamente en las listas seleccionadas.  

15. **Eliminar contenido** ❌  
    - El usuario debe poder eliminar contenido de sus listas o historial de visualización.  
    - Antes de eliminar, debe aparecer una confirmación para evitar la eliminación accidental de contenido.  

16. **Consultar estadísticas de contenido** 📊  
    - Se debe poder visualizar distintas estadísticas del contenido, como, por ejemplo, el número de personas que han visto una serie o que la han añadido a su lista de "Ver más tarde".  
    - Los proveedores de contenido tendrán acceso solo a las estadísticas de su contenido propio, mientras que los administradores tendrán acceso a las estadísticas de todo el contenido de la aplicación.  

17. **Dar de baja usuario** 🚫  
    - Se debe poder visualizar una lista de los usuarios que están suscritos a la plataforma, incluyendo una barra para buscar entre todos los suscritos, y junto a cada uno un botón para dar baja al usuario de la plataforma.  
    - Los propios usuarios en su menú podrán también darse de baja de la plataforma.  

18. **Crear listas de contenido destacado** 🌟  
    - Los administradores de la plataforma deben tener la opción de crear listas de contenido que serán recomendadas a todos los usuarios, donde puedan organizar y así publicitar películas o series.  

19. **Acceso a Perfiles de Usuarios** 🔍  
    - Los usuarios deben poder buscar y acceder a los perfiles de otros usuarios a través de un sistema de búsqueda.  

20. **Visualización de Películas Favoritas** 🎬  
    - Al acceder a un perfil, se debe mostrar una lista de películas favoritas del usuario.  
    - La lista debe incluir carátulas de las películas y títulos.  

21. **Historial de Visualización** 📅  
    - Se debe mostrar un historial del contenido que el usuario ha visto recientemente, ordenado por fecha de visualización.  

22. **Valoraciones y Comentarios** ⭐  
    - Se debe permitir que los usuarios vean las valoraciones que otros han dado a las películas junto a comentarios adicionales.  

23. **Reproducción simultánea entre usuarios** 🎥👥  
    - Los usuarios podrán ver el mismo contenido de forma simultánea, permitiendo la visualización en tiempo real de películas o series junto a amigos o familiares, independientemente de su ubicación.



## **Relaciones entre requisitos**

---

1. **Iniciar sesión o Registrarse** ➡️ **Cerrar sesión**:  
   Cerrar sesión depende de que el usuario haya iniciado sesión o se haya registrado, ya que no se podría implementar sin un usuario activo en la sesión.

2. **Iniciar sesión o Registrarse** ➡️ **Dar de baja usuario**:  
   Dar de baja un usuario requiere que el usuario esté registrado. Sin el registro, no se podría dar de baja a nadie.

3. **Iniciar sesión o Registrarse** ➡️ **Añadir perfil**:  
   Para añadir un perfil, es necesario que el usuario haya iniciado sesión, ya que solo un usuario autenticado puede crear un perfil.

4. **Añadir perfil** ➡️ **Modificar Perfil y eliminar perfil**:  
   Eliminar un perfil depende de que el usuario haya creado un perfil, ya que debe de existir uno para poder modificar o eliminar su propio perfil.

5. **Añadir contenido** ➡️ **Mostrar contenido en la página principal**:  
   Mostrar contenido depende de haber añadido contenido previamente, ya que sin contenido no hay nada que mostrar en la página principal.

6. **Mostrar contenido en la página principal** ➡️ **Reproductor multimedia**:  
   El reproductor multimedia depende de la capacidad de mostrar contenido, ya que no tendría sentido tener un reproductor sin contenido visible para reproducir.

7. **Iniciar sesión o Registrarse** ➡️ **Añadir contenido**:  
   Para añadir contenido, el usuario necesita haber iniciado sesión, asegurando que solo usuarios autorizados puedan subir o gestionar contenido.

8. **Añadir contenido** ➡️ **Eliminar contenido**:  
   Eliminar contenido depende de que se haya añadido contenido previamente, ya que sin contenido no hay nada que eliminar.

9. **Mostrar contenido en la página principal** ➡️ **Búsqueda de contenido por nombre**:  
   La búsqueda de contenido por nombre depende de la capacidad de mostrar contenido, ya que usará la misma interfaz y una similar funcionalidad el menú de busqueda que la página de inicio.

10. **Mostrar contenido en la página principal** ➡️ **Creador de listas de contenido**:  
    Crear listas de contenido requiere la capacidad de mostrar contenido, ya que el contenido visible es lo que se va a organizar en listas.

11. **Mostrar contenido en la página principal** ➡️ **Búsqueda de contenido por filtros**:  
    Similar a la búsqueda por nombre, la búsqueda por filtros depende de la capacidad de mostrar contenido para que haya algo que filtrar.

12. **Reproductor multimedia** ➡️ **Consultar estadísticas de contenido**:  
    Consultar estadísticas depende del reproductor multimedia, ya que las estadísticas están vinculadas al uso y visualización de contenido que ha sido reproducido.

13. **Mostrar contenido en la página principal** ➡️ **Crear listas de contenido destacado**:  
    Crear listas de contenido destacado requiere la capacidad de mostrar contenido en la página principal para destacar ciertos elementos sobre otros.

14. **Mostrar contenido en la página principal** ➡️ **Generar recomendaciones**:  
    Las recomendaciones dependen del contenido mostrado en la página principal, ya que las recomendaciones se basan en ese contenido visible.



## **Podemos observar mejor la relación entre los requisitos mediante los siguientes diagramas de clases y casos de usos**
**Diagrama de clases**

![DiagramaDeClases](https://github.com/user-attachments/assets/78bfe08b-bd58-4c76-8f5d-903c9e37ea5b)

**Casos de uso**

![CasosDeUso](https://github.com/user-attachments/assets/35848feb-ee6b-44ad-8018-ec26fb506dda)

## **Podemos observar mejor la relación entre los requisitos mediante los siguientes [diagramas de clases]((https://github.com/user-attachments/assets/78bfe08b-bd58-4c76-8f5d-903c9e37ea5b)) y [casos de usos]((https://github.com/user-attachments/assets/35848feb-ee6b-44ad-8018-ec26fb506dda)).**

# **Priorización y estimación de los requisitos**

## **Criterios de prioridad**
1. **Valor de negocio**: Importancia del requisito para los usuarios o el negocio.
2. **Dependencias**: Relación con otros requisitos.
3. **Impacto en la experiencia del usuario**: Visibilidad y relevancia del requisito.
4. **Complejidad técnica**: Esfuerzo requerido para su implementación.

### **Prioridades (MoSCoW):**
- **Must**: Requisitos críticos para el funcionamiento del sistema.
- **Should**: Importantes, pero no imprescindibles para el lanzamiento inicial.
- **Could**: Aportan valor, pero se pueden postergar.
- **Won't**: No se implementarán ahora, pero pueden ser considerados en el futuro.

---

## **Priorización y estimación de los requisitos**

### 1. **Sistema de registro y autenticación de usuarios**
   - **Prioridad**: Must
     - Registro y autenticación son fundamentales para el acceso a la plataforma. Debe implementarse antes que cualquier funcionalidad dependiente, como la gestión de perfiles o la reproducción de contenido.

### 2. **Gestión de perfiles múltiples**
   - **Prioridad**: Must
     - Es crucial permitir la personalización para distintos usuarios en una cuenta. Es especialmente importante para perfiles con restricciones (ej. perfiles infantiles).

### 3. **Navegación por el catálogo de contenido**
   - **Prioridad**: Must
     - Navegar por el catálogo es la principal forma de encontrar contenido. La funcionalidad debe ser robusta, con filtros y categorías que mejoren la experiencia del usuario.

### 4. **Recomendaciones personalizadas**
   - **Prioridad**: Should
     - Aunque aporta mucho valor a la experiencia, no es crítico para la funcionalidad inicial. Este módulo depende del historial de visualización y la personalización por perfil, por lo que puede ser una segunda fase.

### 5. **Reproducción de contenido en streaming**
   - **Prioridad**: Must
     - Este es el corazón de la plataforma, pero también es técnicamente desafiante. Requiere garantizar una alta calidad de video y adaptabilidad a las condiciones de red, lo que lo hace un módulo de alta complejidad.

### 6. **Creación y gestión de listas de favoritos**
   - **Prioridad**: Could
     - Aunque aporta valor, no es esencial para el funcionamiento inicial de la plataforma. Se puede añadir después del lanzamiento de las funciones básicas.

### 7. **Compartir contenido con amigos**
   - **Prioridad**: Could
     - Es una función que aumenta la viralidad y el engagement, pero no es esencial para el lanzamiento. Puede ser implementada después de las funciones críticas.

### 8. **Panel de administración para proveedores de contenido**
   - **Prioridad**: Should
     - Este panel es importante para la gestión del contenido, pero puede ser postergado si se cuenta con contenido inicial pre-cargado. El esfuerzo es considerable debido a la gestión de licencias y actualizaciones.

## Resumen de los requisitos granulados:
| Requisito                                    | Prioridad | Esfuerzo (horas) |
|----------------------------------------------|-----------|-------------------|
| Iniciar Sesión 🔑                             | Must      | 8                 |
| Cerrar Sesión 🚪                              | Must      | 6                 |
| Registrarse 📝                              | Must      | 10,5                 |
| Crear Perfil 👤                               | Must      | 8                 |
| Modificar Perfil ✏️                           | Should    | 4                 |
| Eliminar Perfil 🗑️                            | Must      | 4                 |
| Búsqueda de contenido por nombre 🔍           | Must      | 5                 |
| Búsqueda de contenido por filtros 🎛️          | Should    | 7                 |
| Mostrar contenido en la página principal 🏠   | Must      | 11                 |
| Generar recomendaciones 🤖                    | Could     | 6                 |
| Reproductor multimedia 🎥                     | Must      | 10                |
| Creador de listas de contenido 📋             | Should    | 5                 |
| Botón de compartir 🔗                         | Could     | 5                 |
| Añadir contenido ➕                           | Must      | 8                 |
| Eliminar contenido ➖                         | Must      | 4                 |
| Consultar estadísticas de contenido 📊        | Could     | 6                 |
| Dar de baja usuario 🚫                        | Could     | 4                 |
| Crear listas de contenido destacado 🌟        | Could     | 2                 |
| Acceso a Perfiles de Usuarios 🔍              | Could    | 8                 |
| Visualización de Películas Favoritas 🎬       | Could    | 6                 |
| Historial de Visualización 📅                 | Could    | 4                 |
| Valoraciones y Comentarios ⭐                  | Could    | 3                 |
| Reproducción simultánea entre usuarios 🎥👥    | Could    | 11                |




---
   
## Estrategia de implementación:

### Primera fase (MVP - Producto mínimo viable):
- **Must**: Registro y autenticación, gestión de perfiles, navegación por catálogo y reproductor multimedia.
  - Estas funciones básicas son necesarias para que el sistema funcione y los usuarios puedan interactuar con el contenido.

### Segunda fase (Mejora y optimización):
- **Should**: Recomendaciones personalizadas, panel de administración.
  - Mejoran la experiencia del usuario y permiten a los proveedores gestionar contenido. Se puede implementar después del lanzamiento inicial.

### Tercera fase (Funciones adicionales):
- **Could**: Creación de listas de favoritos y compartir contenido.
  - Aportan valor adicional y engagement, pero no son necesarias para el lanzamiento inicial.

