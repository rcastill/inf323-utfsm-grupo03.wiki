**Issue 25: Levantar jenkins utilizando Docker**
- Se corre el siguiente comando para iniciar el container `docker run -d -u root --name jenkins -p 8080:8080 -p 50000:50000 --env JAVA_OPTS="-Djava.util.logging.config.file=/var/jenkins_home/log.properties" -v /root/jenkins:/var/jenkins_home jenkins:1.651.1-alpine`
- Se intenta abrir el puerto 8080 en la interfaz pública sin éxito. Existe un firewall sobre el cual no se tiene control.
- La solución es hace un `proxy_pass` con nginx. Se crea el archivo `/etc/nginx/conf.d/jenkins.conf` con el siguiente contenido:
```
server {
        server_name jenkins.grupo03.mosorio.me;
        location / {
                proxy_pass http://127.0.0.1:8080;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
        }
}
```
- Al intentar acceder a [jenkins](http://jenkins.grupo03.mosorio.me) el servidor tira error 502. Se verifica que el error es causado por `selinux`.
- Se corre `sealert -a /var/log/audit/audit.log` indicando que la solución es habilitar la opción `httpd_can_network_connect`: `setsebool -P httpd_can_network_connect 1`
- Se instalan los plugins de docker y git
- [PENDIENTE] Se necesita hacer un expose de la API de docker para usar la Docker URL en la configuración (se pondría `tcp://127.0.0.1:port`, donde `port` es el puerto en donde se expone la API) - Se configura el plugin de docker siguiendo el 3er paso de la [guía](https://www.katacoda.com/courses/jenkins/build-docker-images)

**Issue #26: Construir imagen Django**

* Se creo una pagina en DockerHub, la cual se enlazo con este repositorio. El usuario de dicha pagina es: **grupo03sds**
* Además, se realizo un enlace con jenkins, nuevamente enlazandolo a este repositorio, especificamente, con la carpeta grupo03_site, en donde se aloja la imagen de Django.
* Cabe destacar que dicha imagen se fue expandiendo para crear la app.
* Hay que configurar el `Docker plugin` de jenkins. Esto significa 2 tareas principales:
 - Abrir un puerto para utilizar la API de docker por tcp: Se modifica el servicio de dockerd utilizando `systemctl edit docker` y se ingresa el siguiente contenido

```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H tcp://172.17.0.1:2375 -H unix://var/run/docker.sock
```

**Nota:** la interfaz 172.17.0.1 es la red interna que comparten los containers.

*El primer `ExecStart` es necesario para sobre escribir la configuración anterior*

 - Fijar el puerto al que la imagen de Docker expondrá el puerto 22 (ssh) desde Jenkins.
 - Abrir puertos 2375 (API docker) y el que haya sido fijado en el paso anterior en el firewall

**Issue #27: Levantar la aplicación de django**

* Se tomo la app que se creo para realizar la imagen en el punto anterior y se empezo a expandir, siguiendo el tutorial que se nos dio en la documentacion, puesto que no teniamos conocimientos previos en Django.
* El docker-compose.yml entregado en la documentacion presentaba problemas para lanzarlo, por lo que se opto por usar el siguiente formato para el Dockerfile y para el docker-compose.yml:

* * https://docs.docker.com/compose/django/

Un problema que se encontró utilizando docker-compose, es que la funcionalidad `depends-on` sólo garantiza secuencialidad, pero [no que la inicialización del servicio haya sido completada](https://stackoverflow.com/questions/30063907/using-docker-compose-how-to-execute-multiple-commands), por lo que se opta por utilizar el conocido script [wait-for-it.sh](https://github.com/vishnubob/wait-for-it) para esperar a que el servicio de postgres esté arriba antes de hacer la migración en la aplicación de Django. Esto se puede ver reflejado en el archivo `docker-compose.yml`.

**Issue #28: Realizar proxy_pass a Jenkins**
* La realización del `proxy_pass` a Jenkins fue explicada en la documentación del **Issue 25**. El proceso es análogo para el `proxy_pass` de Django:

```
# /etc/nginx/conf.d/django.conf
server {
        server_name django.grupo03.mosorio.me;
        location / {
                proxy_pass http://127.0.0.1:8000;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
        }
}
```