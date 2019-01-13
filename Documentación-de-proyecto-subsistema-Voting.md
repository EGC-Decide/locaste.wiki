# Decide-Locaste-Votación
## Grupo 2
## ID de opera: 116
## Miembros del grupo:
* [Blanco Ferreira, Juan Miguel](https://github.com/JuanmiBF): 5
* [Diment Rodríguez, Daniel](https://github.com/dandimrod): 5 
* [Guerrero Díaz, Alejandro](https://github.com/AlexGue): 5 
* [Jiménez Navarro, Manuel Jesús](https://github.com/MrMJ06): 5
* [López López, Luis Javier](https://github.com/lujalolo): 5 
## Resumen:
El grupo se encargó de la gestión y ampliación del subsistema Voting. El sistema encontrado era muy simple y con un funcionamiento muy básico por lo que se decidió realizar varios incrementos para mejorar su funcionalidad.
Las mejoras planteadas fueron principalmente implantar nuevos sistemas de votación que dieran más diversidad a la hora de realizar una votación, completando e incrementando su funcionalidad.
Como conclusión hemos conseguido una mejora que amplia su funcionalidad y ayuda a ajustarse a más contextos.
## Introducción y contexto:
El subsistema de voting es el encargado de administrar la parte relacionada con la creación de los votos, sus preguntas y sus respuestas además de su administración.

## Descripción del sistema:
El subsistema Voting se encarga como se mencionó anteriormente de la administración de los votos, preguntas y respuestas. El sistema está fuertemente relacionado con prácticamente todos los subsistemas ya que partes importantes como la creación y el recuento de votos pasan por nuestro subsistema. A continuación describiremos la interacción con los distintos subsistemas:
Censo: Proporcionamos información sobre si las personas pueden añadirse a la votación o deben se añadidas por un miembro del staff.
Postproc: Recoge la información que le enviamos mediante un JSON a la hora de hacer el recuento de votos.
Cabina: Representa las votaciones y sus distintos tipos de preguntas haciendo posible la votación.
Los demás subsistemas no está tan fuertemente relacionados y por lo tanto no se describirán.

## Planificación del proyecto
La planificación del proyecto se puede ver en el siguiente [enlace].(https://docs.google.com/spreadsheets/d/1MWMM2EqIjhd5gsd8VKbwBpIWSCz6ep1EsbnZGb6KW1E/edit#gid=987280574)

## Entorno de desarrollo
El IDE usado ha sido PyCharm 2018.2.3 Professional edition.
El sistema operativo es Windows 10.
La versión de python usada es la 3.6.
PostgreSQL 9.4 o 10.6 o desplegado en Docker.
Adicionalmente se usan las distintas dependencias:
* Django==2.0
* pycryptodome==3.6.6
* djangorestframework==3.7.7
* django-cors-headers==2.1.0
* requests==2.18.4
* django-filter==1.1.0
* psycopg2==2.7.4
* django-rest-swagger==2.2.0
* django-rest-auth==0.9.3
* django-allauth==0.38.0
* selenium==3.141.0

Para instalar el sistema será necesario clonar el proyecto mediante el enlace https://github.com/EGC-Decide/locaste.git. Posteriormente se deberán instalar todas las dependencias necesarias con el comando `pip install -r path/to/project/requirements.txt`.
Una vez instaladas las dependencias se deberá crear el usuario y la base de datos con el comando :
`psql -U postgres -c "create user decide with password 'decide'" `
`psql -c "create database decide owner decide" `
Posteriormente crearemos las tablas y crearemos un superusuario:
`python ./manage.py migrate`
`python ./manage.py createsuperuser`
El última comando te pedirá los datos de usuario y contraseña para crear el superusuario.
Por útimo solo necesitará ejecutar el siguiente comando para ejecutar el proyecto:
`python ./manage.py runserver`
Solo necesitas entrar en localhost:8000 y podrás logearte.

# Gestión de las incidencias
Se puede consultar en el siguiente [enlace](https://github.com/EGC-Decide/locaste/wiki/Gesti%C3%B3n-de-las-incidencias)

# Gestión de depuración
A la hora de depurar el código se ha seguido el siguiente proceso:
1. Se observa la incidencia estudiando la configuración del sistema y si es realmente un mal funcionamiento o una incidencia.
2. Se intenta reproducir el problema.
3. Si el problema se ha producido se realiza una nueva rama y se pasa la issue a WIP.
4. Se estudia la traza del problema en caso de que haya.
5. Se depura desde en la función que lanzó la excepción.
6. Se busca una solución al problema.
7. Se implementa y se prueba.
8. Se sigue el proceso de subida a la rama principal.
9. Se cierra la incidencia.

Ejemplo: [#13 CORS problem](https://github.com/EGC-Decide/locaste/issues/13)

## Gestión del código fuente
Para la gestión del código fuente se seguirá el esquema de gitflow el cual describiremos los aspectos principales a continuación:
Se realizará una rama por issue.
Cada subsistema tendrá una rama principal en la que se integrarán sus cambios.
Existirá una rama de desarrollo (dev) y master.
En la rama de desarrollo se integrarán los cambios de todos los subsistemas.
La rama master contendrá el código siempre sin errores.
Las integraciones con la rama master se harán a través de pull request que aceptará algún coordinador de cada subsistema.
El proceso de subida será featbranch -> subsystembranch -> dev ->(Pull request) -> master.

Los commits se realizarán cada vez que haya un incremento considerable de alguna función en el código y seguirán el esquema descrito [aquí](https://github.com/EGC-Decide/locaste/wiki/Acerca-de-los-commits).

## Gestión de la construcción e integración continua
Esta información puede consultarse [aquí](https://github.com/EGC-Decide/locaste/wiki/Despliegue-continuo)

## Gestión de liberaciones, despliegue y entregas
El nombrado de las versiones seguirá el esquema descrito [aquí](https://github.com/EGC-Decide/locaste/wiki/Control-de-versiones).
La licencia escogida se puede consultar en el siguiente [enlace](https://github.com/EGC-Decide/locaste/blob/master/LICENSE)
Se realizará una liberación única el día 13/01/2019, a su vez se realizará una entrega única lanzada el 13/01/2019.

## Mapa de herramientas
![Mapa de herramientas](https://i.imgur.com/k6SyMqe.png)

En el mapa se pueden ver las distintas herramientas de gestión de la configuración. El repositorio git referencia a una incidencia abierta en el gestor de incidencias. El repositorio también se relaciona con Travis, al enviarle el código del commit para que ejecute los tests automatizados. Travis también se relaciona con Heroku, ya que al pasar los tests se el sistema se despliega automáticamente. También se incluye una relación sobre un posible despliegue en Docker desde el repositorio de código, pero dado que no se ha usado esta herramienta, la línea tiene un estilo punteado.

## Ejercicio de propuesta de cambio
El proceso de propuesta de cambio seguirá el siguiente proceso:
1. Un usuario realiza una issue en estado TODO proponiendo un cambio en el sistema asignandoselo a algún desarrollador opcionalmente. Esta incidencia es etiquetada como `enhancement`, se le etiqueta con el subsistema al cual pertenece y con una prioridad.
2. Un desarrollador estudia la issue y verifica si realmente es adecuada.
3. Si la incidencia es adecuada la issue se pasa al estado WIP.
4. El desarrollador implementa el cambio propuesto y una vez terminado se pasa al estado de REVIEW.
5. El mismo desarrollador un otro diferente preferiblemente comprueba dicho cambio y cierra la issue pasándola al estado DONE.


## Conclusiones y trabajo futuro
En cuanto a las mejoras futuras se puede realizar varias:
Mejorar la interfaz de usuario.
Integrar un repositorio de binarios.
Votación de imágenes.
Dashboard con estadísticas sobra las votaciones.
Añadir más restricciones a las votaciones(País, zona, codigo postal ...).

## Enlaces de interés:
* [repositorio de código](https://github.com/EGC-Decide/locaste) 
* [sistema desplegado](http://locaste-decide.herokuapp.com/) 
* [Heroku](https://www.heroku.com/) 
* [Gitflow](https://es.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) 
* [Travis CI](https://travis-ci.org/) 