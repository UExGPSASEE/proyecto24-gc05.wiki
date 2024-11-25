# Flujo de trabajo
## Ramas
Dentro del repositorio de GitHub contamos con varias ramas:
1. **Main:** Rama principal del flujo de trabajo. Al final del flujo en esta rama solo debe de estar el prouecto finalizado.

2. **Develop:** Subrama de **main** en la que se van haciendo commit/push de cada **historia de usuario** finalizada antes de pasar a la siguiente usando **merge**

3. **Historias de usuario:** Cada hisotira de usuario se corresponde a una rama distinta (todas subrramas de **develop**) y en ella se implementarán las subtareas de esa **HU**.

## Proceso seguido
Para cada sprint, una vez se ha lelvado a cabo la reunión de **Sprint grooming** y **Sprint planning** en las que se han definido las subtareas y se han asignado a los recuersos (desarrolladores) es posible empezar la implementación.

Antes de nada cada desarrollador debera tener en su equipo clonado el repositorio para poder trabajar con el respositorio local y subir los cambios al repositorio remoto.

Es importante destacar que cada tarea solo sera asignada a un úico desarrollador pero un desarrollador puede tener varias tareas asignadas de forma que al final solo habrá un commit por subtarea. En caso de que el desarrollador haya hecho varios commits a lo largo del desarrollo de la subtarea deberá usar **squash** para unir esos commits antes de hacer push al repositorio remoto

### Gitflow
Todo parte de la rama **main** de la que se crea la rama **develop**.

A partir de la **develop** se crean el resto de ramas que corresponen a cada una de las **historias de usuario**.

Empezando por la primera **HU** se implementarán todas sus subtareas y, una vez ya esten todas las subtareas finalizadas, funcionales y subidas al repositorio remoto, se usara **merge** para pasar todo a **develop**.

Es importante que **merge** se haga con el parametro **--no-ff (non fast forward)**. De esta manera cada fusión se traduce en un commit de fusión específico que refleja de manera precisa la unión de las distintas ramas.

Para continuar con la siguiente **HU** el proceso sera usar de nuevo **merge** para pasar todo a la rama de la siguiente **HU**. Cada desarrollador deberá actializar su repositorio local para tener los cambios implementados y situarse en la nueva rama.

Se repite el proceso realizado con la primera **HU** hasta implementar todas y finalmente se tendra todo el proyecto implementado y funcinal en la rama **develop**.

El ultimo pasó del flujo será usar **merge** para pasar todo a la rama **main**.

![imagen](https://github.com/user-attachments/assets/38a7cb68-d1df-410c-8237-da93a0ff4c19)

![imagen](https://github.com/user-attachments/assets/4dcdb1ec-2457-495f-8f96-ba3f36d465bb)

![imagen](https://github.com/user-attachments/assets/1abc8bec-469e-4e15-b733-02dbfb29dcf1)

## Integración con Jira
Todo este flijo de trabajo en el repsositorio de GitHub es posible intergrarlo con Jira para poder tener ahi tmb la gestion de los commits

![imagen](https://github.com/user-attachments/assets/53a3fe1f-a6b7-4110-a782-59734bff2236)

Para empezar vemos que es posible crear las ramas y ver los commits desde los detalles de la tarea en Jira.

![imagen](https://github.com/user-attachments/assets/7b6422b3-c360-41f1-adc9-346b9a7d0318)

![imagen](https://github.com/user-attachments/assets/50222d51-d62b-4404-8f96-bfba4e65b97c)

También nos muestra el comando necesario para hacer un nuevo commit o simplemente el ID de la tarea (gracias a este ID se asocia los commits en el repositorio con las tareas de Jira).

![imagen](https://github.com/user-attachments/assets/a1f5719e-33e5-495d-aef8-8d2d7723758a)

# Integración continua
Además de las metodologías mencionadas, también se ha implementado la práctica de Integración Continua. Esta técnica automatiza el proceso de integrar los cambios en el código realizados por los diferentes contribuidores de un proyecto de software. La complejidad de esta automatización puede variar según las características del proyecto y se puede llevar a cabo utilizando diversas herramientas y enfoques. Uno de sus objetivos principales es garantizar que el nuevo código sea válido antes de fusionarlo con el proyecto principal.

## GitHub Actions
Para implementar la integración continua en el proyecto, se ha utilizado GitHub Actions, la herramienta nativa de la plataforma GitHub donde se aloja el repositorio. GitHub Actions permite ejecutar automáticamente ciertas acciones en respuesta a actualizaciones y commits realizados en el código, aprovechando su integración directa con el entorno de GitHub.

En este caso se configurará el archivo **"compile.yml"** para que, cada vez que se haga un commit a la ramma **develop**, se compile el proyecto para que comprobar que no da errores.