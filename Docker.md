Manual para el uso de Docker en los diferentes ámbitos del sistema. El uso de este es voluntario, pero facilita siempre las tareas relacionadas con la infraestructura.

# Desarrollo
En este caso se utiliza docker para hacer el despliegue de la base de datos, sin necesidad instalar Postgres en la máquina ni realizar ninguna configuración adicional.
Para ello desde la consola, nos dirigimos al directorio donde se encuentra la carpeta de Docker de desarrollo (/docker/desarrollo)

E introducimos el siguiente comando:

`docker-compose up -d`

(El parametro -d se utiliza para que el despliegue no se quede vinculado a la consola donde se ejecuta el comando)
Una vez se complete la base de datos estará desplegada y se podrá acceder a ella desde el puerto 5432, tal como esta configurado en el sistema.

En caso de querer parar la base de datos se utiliza el comando:

`docker-compose down`


# Preproducción
Antes de realizar el despliegue completo en producción, o para comprobar como funcionarían los cambios en el sistema final, debe desplegarse en preproducción, para poder comprobar que todo el despliegue se realiza de forma correcta y todo funciona tal cual esperado, sin afectar en caso de error al sistema desplegado. Para ello se ha preparado una configuración de Docker separada.
Primero, para enviar todos los cambios realizados en el proyecto, debe compilarse el mediante:

`docker build -f docker/Dockerfile . --tag alexgue/decide-locaste-web`

Esto compilará la imagen de docker, ahora debemos subirla al repositorio mediante:

`docker push alexgue/decide-locaste-web`

Una vez realizado esto la imagen se subirá a DockerHub y podrá ser descargada desde cualquier servidor. (Esto es lo que realizara nuestro docker-compose)



# Producción