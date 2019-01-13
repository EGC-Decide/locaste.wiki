# Decide-Locaste-Postproc
## grupo 2
## ID de opera: 112
## Miembros del grupo:
* [Bonilla González, Ángel](https://github.com/angbongon): 5
* [Caro Bozzino, Jose Luís](https://github.com/joscarboz): 4
* [Fernández Palacios, Alejandro](https://github.com/alexfdez17): 5
* [Giraldez Liébana, Rafael](https://github.com/rafgirlie): 2
## Enlaces de interés:
* [Repositorio de código](https://github.com/EGC-Decide/locaste)
* [Rama postprocesado](https://github.com/EGC-Decide/locaste/tree/postpro)
* [Herramienta de integración continúa](https://travis-ci.org/EGC-Decide/locaste)
* [Sistema desplegado](https://locaste-decide.herokuapp.com/)
* [Enlace a opera](http://opera.eii.us.es/egc/public/trabajo/ver/id/112)
## Secciones
1. [Resumen](#1-resumen)
2. [Introducción y contexto](#2-introducción-y-contexto)
3. [Descripción del sistema](#3-descripción-del-sistema)
4. [Planificación del proyecto](#4-planificación-del-proyecto)
5. [Entorno de desarrollo](#5-entorno-de-desarrollo)
6. [Gestión de incidencias](#6-gestión-de-incidencias)
7. [Gestión de la depuración](#7-gestión-de-la-depuración)
8. [Gestión del código fuente](#8-gestión-del-código-fuente)
9. [Gestión de la integración continua](#9-gestión-de-la-integración-continua)
10. [Mapa de herramientas](#10-mapa-de-herramientas)
11. [Gestión de liberaciones, despliegue y entregas](#11-gestión-de-liberaciones-despliegue-y-entregas)
12. [Ejercicio de propuesta de cambio](#12-ejercicio-y-propuesta-de-cambio)
13. [Conclusiones y trabajo futuro](#13-conclusiones-y-trabajo-futuro)
14. [Enlaces de interés](#14-enlaces-de-interés)

***
## 1. Resumen
El subsistema de _postprocesado_ ha sido el encargado de realizar todo lo relacionado con el escrutinio de votos y su posterior análisis para la generación de estadísticas de información relevante. El principal problema a resolver del subsistema ha sido la implementación del uso de escaños y su correspondiente distribución haciendo uso de diferentes sistemas electorales (d'Hondt, Sainte-Laguë, etc), dando así una visión general de diferentes resultados para una misma votación, que pensamos desde _postprocesado_ ayuda a una repartición de escaños más justa. 
## 2. Introducción y contexto
Nuestro equipo eligió trabajar en este subsistema por estar centrado en la parte algorítmica que es la de más interés dentro de los integrantes. Además, _postprocesado_ es uno de los módulos donde hay menor número de mejoras de base, por no decir ninguna, lo que da grandes posibilidades para el desarrollo realizado por el equipo. Siendo esto así, las mejoras que se pueden realizar en el subsistema no suelen suponer un problema pues para muchas de ellas ya existen los modelos matemáticos, lo única complejidad reside en la implementación, que en muchos casos resulta trivial.

Por otro lado, _postprocesado_ tiene la ventaja de poder integrarse bien con muchos otros subsistemas a pesar de tener una fuerte dependencia con _votación_ como se expondrá en la siguiente sección. 

## 3. Descripción del sistema
Este subsistema es, dentro del sistema general de _Decide-Locaste_, el último eslabón, no con ello de menor importancia, pues toda la funcionalidad de la aplicación acaba en este. A pesar de esto, _postprocesado_ tiene una fuerte relación con los subsistemas de _votación_ y _visualización_, lo cual es obvio dado que en el se trata la información de los votos y tipos de votación que posteriormente son utilizados para visualización. Existiendo esta doble dependencia la realidad es que la mayor parte de la coordinación ha sido realizada con _votación_, pues este subsistema es el que posee un proceso que hace la llamada API a _postprocesado_.

Dentro del subsistema encontramos diferentes componentes, pero los de mayor importancia para este y donde se han realizado los cambios son _views.py_ y _tests.py_. En el primero es donde se implementan los diferentes tipos de algoritmos que tomarán la información de las votaciones para llevar a cabo su procesado, mientras que en el segundo se realizarán las pruebas necesarias para comprobar que dichos algoritmos funcionan de forma correcta.

En _Django_ los archivos _views.py_ son aquellos que están destinado al procesamiento de los datos y toda la lógica de negocio, son en sí los **controladores** de la aplicación. Se comunican con los archivos _models.py_ los cuales están destinados a servir de interfaz entre la base de datos y la aplicación (implementan los requisitos de información) haciendo uso de lo que es conocido como ORM (Object Relational Mapping). Igualmente, _views.py_ se comunica con los archivos _template.py_ que sirven de interfaz entre la aplicación y el usuario, es decir, son las vistas que permiten interactuar con la aplicación. Aquí se muestra una imagen conceptual del funcionamiento básico de _Django_:

![Concepto Django](https://djangobook.com/wp-content/uploads/MTV-Pattern.png)
###### **Figura 1** descripción pictórica del patrón Model-Template-View

Como se ha mencionado anteriormente _postprocesado_ está fuertemente relacionado con _voting_ esto es así porque a nivel funcional este genera una tabla en base de datos llamada `Voting` la cual posee una columna con  el nombre de _postproc_, que persiste la información en formato _JSON_. Para poder hacer esto _voting_ hace uso del archivo _models.py_ creando una clase de nombre `Voting`, que se muestra a continuación:

    class Voting(models.Model):
        name = models.CharField(max_length=200)
        desc = models.TextField(blank=True, null=True)
        question = models.ForeignKey(Question, related_name='voting', on_delete=models.CASCADE)

        start_date = models.DateTimeField(blank=True, null=True)
        end_date = models.DateTimeField(blank=True, null=True)
        gender = models.TextField(blank=True, null=True, choices=GENRES_CHOICES)
        min_age = models.IntegerField(blank=True, null=True)
        max_age = models.IntegerField(blank=True, null=True)

        pub_key = models.OneToOneField(Key, related_name='voting', blank=True, null=True, on_delete=models.SET_NULL)
        auths = models.ManyToManyField(Auth, related_name='votings')

        custom_url = models.CharField(max_length=100, blank=True)
        public_voting = models.BooleanField(default=False)

        tally = JSONField(blank=True, null=True)
        postproc = JSONField(blank=True, null=True)

Como se puede ver dicha clase tiene como atributo final `postproc` que es calculado haciendo uso de la función `do_postproc` para la misma clase:

    def do_postproc(self, census):
        tally = self.tally
        options = self.question.options.all()

        opts = []
        for opt in options:
            if isinstance(tally, list):
                votes = tally.count(opt.number)
            else:
                votes = 0
            opts.append({
                'option': opt.option,
                'number': opt.number,
                'votes': votes
            })

        data = {'type': 'IDENTITY', 'options': opts, 'census': census}
        directory = "voting/tallies/"
        if not os.path.exists(directory):
            os.makedirs(directory)
        file_name = 'tally_voting'+str(self.id)
        with open(directory+file_name+'.json', 'w') as outfile:
            json.dump(data, outfile)

        postp = mods.post('postproc', json=data)

        self.postproc = postp
        self.save()

        return directory+file_name+'.json'

Si observamos podemos ver como se hace una petición HTTP **POST** a postproc, haciendo uso de las llamadas API que pasan por el archivo _mods.py_ encontrado en la carpeta _base_. Dicha petición es procesada por el archivo _views.py_ de _postproc_ gracias al método `post` que recibirá un archivo _JSON_ con el siguiente formato:

    data = {
            'type': 'IDENTITY',
            'census': 23,
            'options': [
                { 'option': 'Option 1', 'number': 1, 'votes': 5 },
                { 'option': 'Option 2', 'number': 2, 'votes': 0 },
                { 'option': 'Option 3', 'number': 3, 'votes': 3 },
                { 'option': 'Option 4', 'number': 4, 'votes': 2 },
                { 'option': 'Option 5', 'number': 5, 'votes': 5 },
                { 'option': 'Option 6', 'number': 6, 'votes': 1 },
            ]
        }

Una vez el archivo ha llegado a _postproc_ sólo es necesaria la implementación de funciones encargadas de llevar a cabo la lógica de negocio, que serán llamadas por `post` para que esta devuelva una respuesta HTTP, la cual será utilizada por _visualización_ con el archivo _templates.py_ para producir un vista donde se muestren los datos de forma más amena al usuario.

## 4. Planificación del proyecto
Principalmente todos los integrantes del equipo de desarrollo han tenido que realizar las mismas tareas, a excepción de las relacionadas con las mejoras. Por otro lado el coordinador (Ángel Bonilla González) tuvo tareas centradas en la organización del equipo y la coordinación con el resto de subsistemas.

Las tareas de desarrollo se dividieron entre los distintos integrantes atendiendo a las diferentes mejoras integradas. Una mejora asignada supone una tarea que conlleva:
* El desarrollo de la mejora.
* Su _testeo_.
* La subida a la rama principal del subsistema.
* Realizar los cambios necesarios en caso de que la herramienta de integración continua produciera una _build_ con errores.

Así tenemos para el primer _milestone_ las tareas:
* Instalar el entorno de desarrollo Atom. Asignada a **todos**. Duración estimada 30 minutos.
* Clonar el repositorio de código de _Decide-Locaste_. Asignada a **todos**. Duración estimada 3 minutos.
* Desplegar el sistema en local. Asignada a **todos**. Duración estimada 20 minutos.

Para el segundo _milestone_ las tareas fueron:
* Implementar la aplicación de paridad a resultados. Asignada a **Ángel Bonilla González**. Duración estimada 2 horas.
* Implementar la ley d'Hondt. Asignada a **Ángel Bonilla González**. Duración estimada 4 horas.
* Implementar el método de Sainte-Laguë puro. Asignada a **Jose Luis Caro Bozzino**. Duración estimada 4 horas.
* Implementar la obtención de los porcentajes de voto. Asignada a **Rafael Giraldez Liébana**. Duración estimada 1 hora.
* Implementar el método del Resto Mayor. Asignada a **Alejandro Fernández Palacios**. Duración estimada 4 horas.
* Implementar la obtención de los porcentajes de participación. Asignada a **Ángel Bonilla González**. Duración estimada 2 horas.

Finalmente, para el tercer _milestone_ las tareas fueron:
* Implementar el método del Resto Mayor con los cocientes Hare, Droop, e Imperiali. Asignada a **Alejandro Fernández Palacios**. Duración estimada 3 horas.
* Implementar la versión modificada del método de Sainte-Laguë. Asignada a **Jose Luis Caro Bozzino**. Duración estimada 30 minutos.
* Implementar el conteo Borda. Asignada a **Ángel Bonilla González**. Duración estimada 4 horas.

## 5. Entorno de desarrollo
En _postproc_ nos inclinamos a utilizar el entorno de desarrollo _Atom_ en su versión 1.33.1, gracias a su integración directa con _Git_ y _GitHub_, que permite abstraer el uso de comandos en consola. Además, se trata de un entorno ligero pero potente gracias al uso de _plugins_, que permite añadir nuevas funcionalidades según las necesidades. Otro punto a favor de _Atom_ es estar disponible para sistemas _Windows_, _Linux_ y _MacOS_, lo que es perfecto para nuestro equipo de desarrollo, en el que existe esta heterogeneidad de sistemas operativos, para ser precisos _Windows 10_, _Manjaro Linux Illyria 18.0.2_ y _MacOS 10.14.2 Mojave_.

### 5.1 Atom
Para realizar su instalación en _Windows_ o _MacOS_ simplemente debemos acceder al siguiente enlace [Atom](https://atom.io/) y descargar el entorno. Si por el contrario queremos instalar en _Linux_, desde la web permiten la descarga del entorno en formato _.deb_, para distribuciones basadas en _Debian_, o _.rpm_ para distribuciones basadas en _RedHat_ o _SUSE_. Si estamos utilizando una distribución basada en _Arch Linux_ podemos utilizar el repositorio de paquetes _AUR_ y descargar desde terminal con el siguiente comando: `$ yaourt -S atom-editor`.

### 5.2 Python
Dado que usamos _Django_, un framework basado en _Python_ es necesaria la instalación de este. En _postproc_ hemos utilizado su versión 3.7.1 y 3.6, y para la persistencia de los datos se ha utilizado la base de datos _PostgreSQL_ con versión 11.1 y 10.6. 

Para instalar _Python_ en _Windows_ simplemente debemos acceder al siguiente enlace de descarga oficial [Python](https://www.python.org/downloads/) e instalar el paquete. Si por otro lado queremos instalar en _MacOS_ debemos realizar los siguientes comandos en terminal:

1. `$ xcode-select --install` primero descargamos el paquete [Apple’s Xcode](https://itunes.apple.com/us/app/xcode/id497799835) para poder utilizar el administrador de paquetes _Homebrew_.
2. `$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` con este comando instalamos _Homebrew_.
3. `$ brew install python3` y finalmente instalamos _Python_.

Por otro lado si deseamos instalar en distribuciones Linux, es posible que _Python_ venga preinstalado, si no fuera así puedes descargar desde terminal. Para distribuciones basadas en _Ubuntu_ puedes utilizar los siguientes comandos:

1. `$ sudo apt-get install software-properties-common`

2. `$ sudo add-apt-repository ppa:deadsnakes/ppa`

3. `$ sudo apt-get update`

4. `$ sudo apt-get install python3.6`

Para distribuciones basadas en _Arch Linux_ podemos utilizar el administrador de paquetes _pacman_ e instalar con el comando: `$ sudo pacman -S python`.

### 5.3 PostgreSQL
Para la instalación de _PostgreSQL_ en _Windows_, al igual que en los casos anteriores, descargamos el paquete de instalación desde la web oficial de descarga: [PostgreSQL: Windows](https://www.postgresql.org/download/windows/). Si deseamos instalar en _MacOS_ utilizamos el siguiente enlace de descarga: [PostgreSQL: macOS](https://www.postgresql.org/download/macosx/). Finalmente, para realizar la instalación en _Linux_ podemos utilizar este enlace [PostgreSQL: Linux](https://www.postgresql.org/download/linux/) si estamos utilizando alguna distribución basada en: _RedHat_, _Debian_, _Ubuntu_, _SUSE_ y _OpenSUSE_. Si estamos utilizando una distribución basada en _Arch Linux_ podemos proceder mediante el siguiente comando en terminal: `$ sudo pacman -S postgresql`.

### 5.4 Dependencias
Adicionalmente se usan las siguientes dependencias:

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

Para instalar el proyecto debemos utilizar _Git_ para clonar el repositorio [EGC-Decide-Locaste](https://github.com/EGC-Decide/locaste.git) si estamos en terminal esto se realiza con el comando:`$ git clone https://github.com/EGC-Decide/locaste.git` Luego deberemos instalar las dependencias, crear un usuario administrador de la base de datos, crear la propia base de datos, realizar las migraciones y crear un superusuario. Para ello ejecutamos estos comando en terminal:

1. `$ pip install -r ruta/de/proyecto/requirements.txt`, para instalar las dependencias.
2. `$ sudo su - postgresql`, para cambiar al usuario postgresql.
Una vez en el usuario postgresql:
3. `$ psql -c "create user decide with password 'decide'"` creamos el usuario administrador de la base de datos.
4. `$ psql -c "create database decide owner decide"` creamos la base de datos.
Una vez hecho esto podemos salir del usuario postgres usando `Ctrl+C`, y podemos cambiar a la carpeta _decide_ dentro de la carpeta del proyecto, donde se encuentra el archivo _manage.py_, utilizaremos este con los siguientes comandos:
5. `$ python ./manage.py migrate` para realizar las migraciones, es decir, la creación de tablas en base de datos.
6. `$ python ./manage.py createsuperuser` para crear una usuario administrador de _Django_.

Si deseamos desplegar la aplicación en local podemos ejecutar: `$ python ./manage.py runserver`. Una vez hecho esto accediendo a localhost:8000/admin podrás acceder al cliente de administración de _Django_.

## 6. Gestión de las incidencias
Se puede consultar en la página [Gestión de las incidencias](https://github.com/EGC-Decide/locaste/wiki/Gesti%C3%B3n-de-las-incidencias) en esta misma wiki.

## 7. Gestión de la depuración
Cuando se encuentra un fallo , el procedimiento a seguir será el siguiente:

Se abrirá una incidencia que tendrá que tener la etiqueta "bug", siguiendo el formato establecido en la Gestión de incidencias para permitir una buena reproducción y análisis del bug. El formato es:

### Pasos que reproducen el problema:
1. _x_
1. _y_
1. _z_  
   .  
   .  
   .

_Salida esperada. Salida real:_

_Versiones y sistema operativo que se usa:_

_Información adicional:_

El fallo se encontrará a través de la ejecución de los tests del subsistema correspondiente en local, usando

`$ ./manage.py test postproc.tests`

o bien a través de la herramienta de gestión de integración, Travis, que detecte algún error al generar la _build_

Una vez detectado el error, se procederá a su corrección en una rama independiente heredada de la rama principal del subsistema, en este caso _postpro_ y una vez corregido se pasará a la rama principal del subsistema donde quedará la incidencia como _In review_ para que el coordinador de subsistema lo revise. Una vez comprobado que todo está correctamente el coordinador de subsistema hace merge a la rama de desarrollo _dev_ en local, en la que comprueba antes de subir la build que también en _dev_ está todo correcto.

Como ejemplo del proceso a seguir se expone un caso real dado durante el desarrollo mientras tenía lugar una integración entre voting y postprocesado:

Al hacer el merge de voting a dev, se detectaron errores en los tests de voting ya que integraba la parte de postprocesado pero no estaba contemplando cambios realizados en la misma: [Merge de _voting_ a _dev_](https://github.com/EGC-Decide/locaste/commit/7cd421b10d5ec7b7cf638bedde2672b8eb02e090)

El coordinador de subsistema de postprocesado ha hecho merge de _dev_ a _postpro_ para corregir los errores correspodientes: [Merge de _dev_ a _postpro_](https://github.com/EGC-Decide/locaste/commit/bcbd3a002fa2a5de1e96016508c37dc43f30b104)

Una vez corregido los errores que incumben a la parte de postprocesado se ha hecho el commit con los cambios pertinentes: [Commit de _fix_ del coordinador de postprocesado](https://github.com/EGC-Decide/locaste/commit/382c5807e49d31253396533792a1a2a329f85ca9)


## 8. Gestión del código fuente
La forma de realizar la gestión del código ha sido siguiendo el esquema _gitflow_ en el que por cada incremento (aunque por cualquier tipo de incidencia también se aplica) se crea una nueva rama con la única función de desarrollar la mejora y una vez esta sea finalizada se procede a hacer _merge_ con la rama principal del subsistema (en este caso rama **postpro**). Como se puede intuir cada subsistema tendrá su propia rama principal, a la que se deberán subir los cambios de las mejoras, una vez ahí se puede realizar _merge_ a la rama de desarrollo con nombre **dev**, es aquí donde todos los cambios de todos los subsistemas se integran y se comprueba que dicha integración está libre de errores. Una vez la rama **dev** tenga un código correcto se procede a hacer _pull request_ a la rama **master** siempre que los coordinadores de los diferentes subsistemas estén de acuerdo.

Los commits deben llevarse a cabo siempre que haya un incremento o cambio considerable en el código, además estos siguen un formato genérico para todos los subsistemas. Dicho formato puede consultarse aquí [Acerca de los commits](https://github.com/EGC-Decide/locaste/wiki/Acerca-de-los-commits)

## 9. Gestión de la integración continua 
Se puede consultar en la página [Integración continua](https://github.com/EGC-Decide/locaste/wiki/Integraci%C3%B3n-Continua) en esta misma wiki.

## 10. Mapa de herramientas
![mapa de herramientas 1](https://user-images.githubusercontent.com/44408491/51089181-4d748e80-1769-11e9-8a79-853ee96d4929.png)
###### **Figura 2** mapa de herramientas
Las herramientas utilizadas para la gestión de la configuración del sistema han sido: _Git_, _GitHub_, _Travis CI_ y _Heroku_. _Git_ nos permite comunicarnos con el repositorio remoto de _Decide-Locaste_ para poder descargar el código (clone), modificarlo de forma local y enviar estos cambios al repositorio (push), al igual que descargar las modificaciones realizadas por otros al repositorio. _GitHub_ es la plataforma que aloja el repositorio remoto y se encarga de todo lo relacionado con permisos, es decir, quién puede realizar modificaciones al código del repositorio, ya sea por medio de operaciones push realizadas por _Git_ o por _pull request_, operación que es realizada con _GitHub_.

El repositorio de _GitHub_ posee un archivo de configuración _.travis.xml_ que permite el uso de la herramienta de integración continua _Travis CI_, esta herramienta se encarga de automatizar la integración de los cambios realizados en lo que es conocido como _build_. El resultado de dichas _builds_ informa de si la integración ha sido realizada de forma satisfactoria. 

Finalmente, el repositorio posee otro archivo configuración _Procfile_ destinado al despliegue continuo mediante la herramienta _Heroku_. La función de _Heroku_ no es más que desplegar la aplicación en un servidor. Gracias a uno de los _jobs_ definidos en _.travis.xml_ (se puede consultar en [Despliegue continuo](https://github.com/EGC-Decide/locaste/wiki/Despliegue-continuo)) la herramienta _Travis CI_ da la posibilidad de cuando se genere una _build_ satisfactoria en la rama **master** por medio de _pull request_, (consultar la sección Gestión del código fuente) se comience el despliegue de la aplicación en _Heroku_.

## 11. Gestión de liberaciones, despliegue y entregas
### 11.1 Liberaciones
Se ha acordado entres todos los coordinadores de subsistema que se realizará una única liberación el día 13/01/2019, cuyo proceso seguirá el mismo que el de despliegue solo que se utilizará un formato de etiquetado para versionar la aplicación. Dicho formato se puede consultar aquí [Control de versiones](https://github.com/EGC-Decide/locaste/wiki/Control-de-versiones). Al igual que el control de versiones la licencia escogida también ha sido elegida por consenso entre los coordinadores, esta se puede consultar aquí [AGPL 3.0](https://github.com/EGC-Decide/locaste/blob/master/LICENSE)
### 11.2 Despliegue
La gestión del despliegue se puede consultar en el siguiente enlace [Despliegue continuo](https://github.com/EGC-Decide/locaste/wiki/Despliegue-continuo) en esta misma wiki.
### 11.3 Entregas
Al igual que la liberación se realiza una única entrega para la que debe estar el sistema liberado de antemano y este documento de proyecto publicado en el repositorio antes de la fecha límite de la entrega .

## 12. Ejercicio y propuesta de cambio
En este apartado se va a exponer el proceso seguido para llevar a cabo uno de los cambios propuestos, concretamente para este ejemplo la implementación del teorema del Resto Mayor.
Lo primero será abrir una incidencia siguiendo el formato definido anteriormente. De esta manera se abre la siguiente incidencia:

Implementation of the Major Rest method.

Start Date: 17/12/2018

Description: This is the first implementation of the Major Rest method used in the post production stage. There are three variants of this method and this one uses the basic one, using Hare quotient.

Asigneees: alexfdez17

Labels: enhancement, neutral, postproc

Projects: Done in Locaste Group


Automáticamente se guardará como To Do y se moverá a WIP(Work in progress) al empezar a trabajar sobre ella.
Una vez con el repositorio clonado y partiendo de la rama postpro, usada como rama principal para el apartado de post-procesado, se procederá a crear una nueva rama mediante el uso de la terminal ejecutando el comando:

`$ git checkout -b majorrest`

Usando Atom como IDE, definida como herramienta anteriormente, se harán los cambios correspondientes en el código para la implementación del teorema del Resto Mayor como herramienta de post-procesado de votos, modificando los archivos views.py y tests.py en locaste/decide/postproc.

Para la comprobación en local de que lo implementado se ha hecho correctamente se procede a ejecutar el archivo tests.py a través de la sentencia en terminal:

`$ ./manage.py test postproc.tests`

Antes de ejecutar tal sentencia, debemos crear una base de datos alternativa en la que se hacen tales pruebas mediante postgres:

`$ sudo su - postgres`

`[sudo] password for alexfdez17:`

`[postgres@pc ~]$ psql -c "alter user decide createdb"`

Una vez asegurado el correcto funcionamiento se procederá a subir los cambios a la rama creada para el posterior merge a postpro, para ello se seguirán las normas establecidas en la gestión del codigo definida anteriormente y las siguientes sentencias en terminal:

`$ git add *`

`$ git commit -m "Postproc[Dev]: implementation of the Major Rest method"`

`$ git push --set-upstream origin majorrest`

Una vez el contenido esté en la rama se mueve el estado de la incidencia a In review, y una vez el revisor, que en este caso consiste en el conjunto del grupo, da el visto bueno a los cambios realizados se hace merge a la rama principal "postpro" siguiendo las sentencias:

`$ git checkout postpro`

`$ git pull`

`$ git merge majorrest`

Una vez terminado el proceso, se cierra la incidencia que automáticamente pasará a estado Done.

## 13. Conclusiones y trabajo futuro
Para concluir mencionar que el subsistema de _postprocesado_ es un sistema muy dependiente lo que permite que la mayoría de sus mejoras sea hagan realizando una integración con otros subsistemas, lo cual a ojos de la asignatura es ideal, junto con esto, por lo general implementar mejoras en este subsistema y hacer _testing_ de estas resulta bastante fácil, haciendo de _postprocesado_ un subsistema liviano con el que aprender los contenidos impartidos.

Algunas mejoras futuras que proponemos desde el equipo de desarrollo o que no han podido ser realizadas son: aplicar paridad a los resultados (género, edad, procedencia,...), obtener estadísticas de participación por edades, por género, etc.

## 14. Enlaces de interés
* [Django documentation](https://docs.djangoproject.com/en/2.1/)
* [Gitflow Workflow](https://es.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* [Método Sainte_Laguë](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB)
* [Sistema d'Hondt](https://es.wikipedia.org/wiki/Sistema_d%27Hondt)