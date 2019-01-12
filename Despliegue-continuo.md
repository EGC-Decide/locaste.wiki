Este es el proceso de automatización del despliegue de aplicaciones una vez la _build_ de una plataforma de integración continúa ha sido activada de forma exitosa.

El proceso es realmente simple y permite la posibilidad de añadir aplicaciones independientes para cada rama.

### Pasos:

1. Siguiendo el tutorial en [EGC-wiki](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_(Heroku)) crea un _Heroku Procfile_ junto con la nueva aplicación.

2. Añade la información necesaria en el archivo _.travis.xml_, esta información está relacionada con la creación de un nuevo _job_, el cual será ejecutado una vez los tests de _Python 3.5_ y _3.6_ hayan sido pasados. Este _job_ tiene el deber de identificar la plataforma para desplegar, el nombre de la aplicación y la _clave de API_ (junto con cierta información menor, como evitar los tests, pues estos deben ser satisfactorios para poder lanzar el _job_ y ya fueron ejecutados, por lo que repetir el proceso es innecesario y supone mayor lentitud).

    2.1. Para generar la _clave de API_ puedes hacer uso del comando provisto por _travis cli_, que obtiene la _clave de API_ de _Heroku_ y la añade al archivo _.travis.xml_ (hay que ser cuidadoso pues se necesita modificar _.travis.xml_ después de haber usado el comando, la _clave de API_ estará disponible dentro):

    ```
    travis encrypt $(heroku auth:token) --add deploy.api_key
    ```

3. Lo siguiente es añadir los cambios necesarios a _decide/decide/settings.py_ que son descritos en [EGC-wiki](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_(Heroku)).

4. Finally, we can do a change and commit/push the changes to the master branch so you can check that your changes are actually deployed after a successful build.

4. Finalmente, se puede realizar un cambio y hacer _push_ de estos a la rama _master_ para así poder comprobar que los cambios son realmente desplegados después de una _build_ satisfactoria.

5. Si se necesita crear un _superuser_ (admin), se puede utilizar el siguiente comando en terminal (habiendo iniciado sesión con la cuenta de _locaste_):

    ```
    heroku run  -a locaste-decide "sh -c 'cd decide && python manage.py createsuperuser'"
    ```

6. En caso de tener algún problema siempre se puede consultar [locaste-decide deploy](https://dashboard.heroku.com/apps/locaste-decide/deploy/github) y **forzar un despliegue manual de la rama deseada, esto permite un proceso fácil y rápido para crear nuevas aplicaciones con diferentes ramas.**