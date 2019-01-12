# Decide-Locaste-Postproc
## grupo 2
## ID de opera: 112
## Miembros del grupo:
* [Bonilla González, Ángel](https://github.com/angbongon): 5
* [Caro Bozzino, Jose Luís](https://github.com/joscarboz): 
* [Fernández Palacios, Alejandro](https://github.com/alexfdez17):
* [Giraldez Liébana, Rafael](https://github.com/rafgirlie):
## Enlaces de interés:
* [Repositorio de código](https://github.com/EGC-Decide/locaste)
* [Rama postprocesado](https://github.com/EGC-Decide/locaste/tree/postpro)
* [Herramienta de integración continúa](https://travis-ci.org/EGC-Decide/locaste)
* [Sistema desplegado](https://locaste-decide.herokuapp.com/)
* [Enlace a opera](http://opera.eii.us.es/egc/public/trabajo/ver/id/112)
## Secciones
1. Resumen
2. Introducción y contexto
3. Planificación del proyecto
4. Entorno de desarrollo
5. Gestión de incidencias
6. Gestión de la depuración
7. Gestión del código fuente
8. Gestión de liberaciones, despliegue y entregas
9. Mapa de herramientas
10. Ejercicio de propuesta de cambio
11. Conclusiones y trabajo futuro

***
## 1. Resumen
El subsistema de _postprocesado_ ha sido el encargado de realizar todo lo relacionado con el escrutinio de votos y su posterior análisis para la generación de estadísticas de información relevante. El principal problema a resolver del subsistema ha sido la implementación del uso de escaños y su correspondiente distribución haciendo uso de diferentes sistemas electorales (d'Hondt, Sainte-Laguë, etc), dando así una visión general de diferentes resultados para una misma votación, que pensamos desde _postprocesado_ ayuda a una repartición de escaños más justa. 
## 2. Introducción y contexto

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

## Entorno de desarrollo
En _postproc_ nos inclinamos a utilizar el entorno de desarrollo Atom gracias a su integración 