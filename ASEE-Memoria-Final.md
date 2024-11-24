# Memoria del Proyecto

## Propuesta Inicial

La propuesta inicial de nuestro proyecto se centró en desarrollar una plataforma de streaming que permitiera a los usuarios gestionar y visualizar contenidos multimedia, tales como series y películas. A continuación, se detallan los principales componentes y funcionalidades que se propusieron en la fase inicial del proyecto:

### Objetivos Principales

1. **Gestión de Usuarios y Perfiles**:
   - Permitir a los usuarios registrarse y crear cuentas.
   - Implementar la funcionalidad para que los usuarios puedan crear y gestionar múltiples perfiles dentro de una misma cuenta.
   - Facilitar la edición de perfiles, incluyendo la selección de avatares y la actualización de información personal.

2. **Gestión de Contenidos**:
   - Proveer una interfaz para que los administradores puedan agregar, actualizar y eliminar contenidos, incluyendo series, películas, personajes y géneros.
   - Implementar la funcionalidad de búsqueda y filtrado de contenidos para mejorar la experiencia del usuario.

3. **Recomendaciones Personalizadas**:
   - Desarrollar un sistema de recomendaciones basado en el historial de visualizaciones y los favoritos de los usuarios.
   - Mostrar tendencias y contenidos populares en la plataforma.

4. **Historial de Visualizaciones y Favoritos**:
   - Permitir a los usuarios ver su historial de visualizaciones y continuar viendo contenidos desde donde lo dejaron.
   - Implementar la funcionalidad para que los usuarios puedan agregar y eliminar contenidos de su lista de favoritos.

5. **Interfaz de Usuario Intuitiva**:
   - Diseñar una interfaz de usuario atractiva y fácil de usar, con un diseño responsivo que se adapte a diferentes dispositivos.
   - Incluir funcionalidades de navegación intuitiva, como menús desplegables y botones de acción claros.

### Funcionalidades Propuestas

## **Requisitos Funcionales**

1. **Sistema de registro y autenticación de usuarios**  
   Los usuarios deben poder registrarse con una dirección de correo electrónico válida y establecer una contraseña segura. Deben poder iniciar sesión y cerrar sesión desde cualquier dispositivo compatible.

2. **Gestión de perfiles múltiples**  
   Cada cuenta debe permitir la creación de varios perfiles de usuario. Estos perfiles serán personalizables y podrán ajustarse para diferentes públicos, como perfiles infantiles con restricciones de contenido.

3. **Navegación por el catálogo de contenido**  
   Los usuarios deben poder explorar la biblioteca de contenido de películas, series y documentales mediante filtros como género, popularidad, y recomendaciones personalizadas.

4. **Recomendaciones personalizadas**  
   La plataforma debe ofrecer recomendaciones basadas en el historial de visualización, las preferencias de género y las listas de favoritos de cada perfil de usuario.

5. **Reproducción de contenido en streaming**  
   Los usuarios deben poder reproducir videos en alta calidad desde la aplicación sin interrupciones, con opciones para elegir la resolución y adaptarse a las condiciones de la red.

6. **Creación y gestión de listas de favoritos**  
   Los usuarios podrán crear listas de favoritos para guardar contenido que desean ver más tarde o volver a ver en cualquier momento.

7. **Panel de administración para proveedores de contenido**  
   Los proveedores de contenido deben tener acceso a un panel donde puedan añadir, actualizar y eliminar contenido de la plataforma. También deben poder gestionar licencias y permisos.
   
8. **Panel de administración para administradores de la aplicación**  
    Los administradores de la aplicación tendrán acceso a un panel que contará con funcionalidades como consultar estadísticas del contenido o dar de baja algún usuario.



### Tecnologías Utilizadas

- **Frontend**:
  - HTML, CSS y JavaScript para el desarrollo de la interfaz de usuario.
  - Frameworks y librerías como Bootstrap para el diseño responsivo.

- **Backend**:
  - Flask como framework principal para el desarrollo del servidor y la API.
  - SQLite para la gestión de la base de datos.

- **Integración y Despliegue**:
  - Uso de Blueprints en Flask para organizar las rutas de la aplicación.
  - Implementación de patrones de diseño como MVC, Singleton y Factory para asegurar un código modular y mantenible.

La propuesta inicial sentó las bases para el desarrollo de una plataforma de streaming completa y funcional, enfocada en ofrecer una experiencia de usuario óptima y en cumplir con todas las historias de usuario definidas en la asignatura de GPS.


## Patrones de Arquitectura

En el desarrollo de nuestra aplicación, hemos utilizado varios patrones de arquitectura para asegurar un diseño robusto, escalable y mantenible. A continuación, se describen los principales patrones utilizados:



### Patrón MVC (Modelo-Vista-Controlador)

El patrón MVC se ha implementado para separar las responsabilidades de la aplicación en tres componentes principales:

- **Modelo**: Representa la lógica de negocio y los datos de la aplicación. En nuestro proyecto, los modelos están definidos en los archivos `models.py` de cada módulo.
- **Vista**: Maneja la presentación de la información al usuario. Las vistas están implementadas en las plantillas HTML ubicadas en el directorio `templates`.
- **Controlador**: Gestiona la interacción del usuario, trabaja con el modelo y selecciona la vista adecuada para renderizar la respuesta. Los controladores están definidos en los archivos `routes.py` de cada módulo.

## **Podemos observar mejor la relación entre los requisitos mediante los siguientes diagramas de clases y casos de usos**
**Diagrama de clases**

![DiagramaDeClases](https://github.com/user-attachments/assets/78bfe08b-bd58-4c76-8f5d-903c9e37ea5b)

**Casos de uso**

![CasosDeUso](https://github.com/user-attachments/assets/35848feb-ee6b-44ad-8018-ec26fb506dda)

### Patrón REST

Para la comunicación entre el cliente y el servidor, hemos utilizado el patrón REST, que se basa en el uso de HTTP y permite una interacción sencilla y eficiente con los recursos de la aplicación. Los endpoints de la API están documentados en los archivos YAML y Markdown, como `usuarios.yaml` y `Guia de POSTS.md`.

### Patrón Blueprint en Flask

En la aplicación web desarrollada con Flask, hemos utilizado el patrón Blueprint para organizar las rutas de la aplicación en módulos separados. Esto facilita la gestión y escalabilidad del proyecto. Cada módulo tiene su propio Blueprint, como `favoritos_bp`, `tendencias_bp` y `visualizaciones_bp`.

### Patrón Singleton

Para la gestión de la base de datos, hemos implementado el patrón Singleton, asegurando que solo exista una instancia de la conexión a la base de datos durante el ciclo de vida de la aplicación. Esto se maneja en el archivo `database.py` de cada módulo.

### Patrón Factory

El patrón Factory se ha utilizado para la creación de objetos complejos, como las instancias de los modelos. Esto permite encapsular la lógica de creación y facilita la extensión y mantenimiento del código.

### Patrón Decorador

En algunas rutas de la aplicación, hemos utilizado el patrón Decorador para añadir funcionalidades adicionales, como la autenticación y autorización de usuarios. Esto se implementa mediante decoradores en las funciones de las rutas.

Estos patrones de arquitectura han sido fundamentales para el desarrollo de una aplicación modular, mantenible y escalable, cumpliendo con los requisitos y expectativas del proyecto.


## Reflexiones

El desarrollo de este proyecto ha sido una experiencia enriquecedora y desafiante. A lo largo del proceso, hemos aprendido y aplicado diversas tecnologías y patrones de diseño que han contribuido a la creación de una aplicación robusta y escalable. A continuación, se presentan algunas reflexiones sobre el proyecto:

### Aprendizajes Clave

- **Trabajo en Equipo**: La colaboración y comunicación efectiva entre los miembros del equipo han sido esenciales para el éxito del proyecto. Hemos aprendido a dividir tareas, gestionar el tiempo y resolver conflictos de manera constructiva.
- **Patrones de Diseño**: La implementación de patrones de diseño como MVC, Singleton, Factory y Decorador ha mejorado significativamente la estructura y mantenibilidad del código. Estos patrones nos han permitido desarrollar una aplicación modular y fácil de escalar.
- **Desarrollo Ágil**: La adopción de metodologías ágiles nos ha permitido iterar rápidamente, recibir retroalimentación constante y adaptarnos a los cambios de requisitos de manera eficiente. Las reuniones diarias y las revisiones periódicas han sido fundamentales para mantener el proyecto en curso.

### Retos Enfrentados

- **Integración de Módulos**: Uno de los mayores desafíos fue la integración de los diferentes módulos de la aplicación. Asegurar que todos los componentes funcionaran correctamente juntos requirió una planificación cuidadosa y pruebas exhaustivas.
- **Gestión de la Base de Datos**: La implementación del patrón Singleton para la gestión de la base de datos presentó algunos retos iniciales, especialmente en términos de manejo de conexiones concurrentes. Sin embargo, logramos superarlos mediante la optimización del código y el uso de transacciones.
- **Optimización del Rendimiento**: A medida que la aplicación creció en complejidad, la optimización del rendimiento se convirtió en una prioridad. Implementamos técnicas de caching y optimización de consultas para mejorar la velocidad de respuesta y la eficiencia general del sistema.

### Futuras Mejoras

- **Escalabilidad**: Aunque la aplicación es escalable en su estado actual, hay margen para mejorar aún más. La implementación de microservicios y la adopción de tecnologías de contenedores como Docker podrían facilitar el despliegue y la escalabilidad horizontal.
- **Experiencia de Usuario**: Continuar mejorando la interfaz de usuario y la experiencia general del usuario es una prioridad. Realizar pruebas de usabilidad y recopilar feedback de los usuarios nos permitirá identificar áreas de mejora y hacer ajustes necesarios.
- **Seguridad**: La seguridad siempre es una preocupación crítica. Planeamos realizar auditorías de seguridad periódicas y mejorar las medidas de protección de datos para garantizar la seguridad y privacidad de la información de los usuarios.

En resumen, este proyecto ha sido una oportunidad valiosa para aplicar conocimientos teóricos en un entorno práctico, enfrentar desafíos reales y desarrollar habilidades técnicas y de gestión de proyectos. Estamos orgullosos del resultado final y entusiasmados por las posibilidades de mejora y expansión en el futuro.