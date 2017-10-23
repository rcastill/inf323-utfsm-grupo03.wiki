**Lab 2**

**Issue #11: Instalación de PHP-FPM**

- En este caso utilizaremos TCP para la conexion, ya que nos ahorramos configuracion, ya que nginx ya esta corriendo en TCP.
- En este caso, como no utilizamos socket, no definimos usuario ni grupo, pero de haber utilizado socket, tendriamos que definir al usuario y al grupo como nginx, puesto que este es el usuario en donde esta corriendo nginx.
- Ahora explicaremos las variables pedidas:

    - pm.max_children: El numero máximo de procesos hijos a ser creados (ya sea de inmediato, si el gestionador de procesos se coloca en modo estático, o el máximo posible que se pueden crear, de ser puesto en dinámico), luego, este valor nos dirá el numero de peticiones que podrán llegar a ser resueltas al mismo tiempo. La mejor forma de estimarlo seria midiendo el trafico que recibe nuestro servidor, a modo de intentar dar con un valor promedio, el cual sea capaz de servir a la mayor cantidad de usuarios posibles en el menor tiempo, mientras que al mismo tiempo no sature el servidor.
    - pm.start_servers: Numero de procesos hijo que se crearan al iniciar el servicio (por lo tanto, solo se utiliza en modo dinámico). Para calcularlo tendríamos que considerar el mínimo promedio de usuarios que utilizan el servicio en cada momento, ademas de considerar un grupo extra de servidores que se deberán quedar ociosos, esperando para servir a los usuarios en cuanto lleguen.
    - pm.min_spare_servers: La cantidad mínima de procesos que pueden encontrarse en estado ocioso (se utiliza solo en modo dinámico, y es necesario en este modo). Se considera al momento de calcular la cantidad de servidores en start up.
    - pm.max_spare_servers: La cantidad máxima de procesos que pueden encontrarse en estado ocioso (se utiliza solo en modo dinámico, y es necesario en este modo). Para calcularlo tenemos que considerar las capacidades de nuestro propio servidor, ademas del trafico promedio que este recibe, ya que podemos ahorrar muchos recursos eliminando procesos ociosos de mas.
    - pm.mas_requests: El numero de peticiones que cada proceso hijo debería ejecutar antes de reaparecer. Se utiliza para lidiar con problemas de memory leak que algunas librerías de terceros presentan. Por defecto su valor es 0, que significa infinitas peticiones. Su valor, de ser necesario usarlo, se debería medir de forma experimental, mediante ensayo y error, a modo de dar con un valor optimo que permita una buena cantidad de peticiones en cada proceso, pero que al mismo tiempo evite los errores ya mencionados.

- EL slow log es como un log de errores, pero que detecta los scripts lentos que están corriendo en nuestro server, los cuales ralentizan al mismo, y que no pueden ser detectados por un error log, ya que no están generando un error, pero hacen que todo funcione mas lento. El caso en que se tienen que utilizar es precisamente ese: cuando nuestro servidor se empieza a comportar extrañamente lento, a modo de encontrar el script que lo está causando.

**Issue #12: Configuración de serverblock de nginx**

- Una vez que se instalo php-fpm, se configuro el archivo /etc/php.ini, en donde hay que asegurarse de que:

```
cgi.fix_pathinfo = 0
```
- Luego, se configura el archivo www.conf, el cual se encuentre en la ruta /etc/php-fpm.d/www.conf. Aqui, hay que asegurarnos de que:

```
user = grupo03 ;nginx
group = grupo03 ;nginx
listen = 127.0.0.1:9000
listen.owner = nobody
listen.group = nobody
```
- Se crea el directorio que contendrá a la pagina de opencart, en la ruta /srv/www/opencart/, ademas de generar un archivo index.php para el mismo. No hay que olvidar darlo los permisos correspondientes en este paso.

- Creamos una nueva plantilla en /etc/nginx/sites-available/ para la configuración de la pagina opencart (opencart.conf), y lo editamos a modo de que quede de la siguiente forma:

```
server {
    listen 80;
    server_name grupo03.mosorio.me;

    root /srv/www/opencart;
    index index.php;

    location / {
        try_files $uri $uri/ =404;
    }
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /srv/www/opencart;
    }

    location ~ \.php$ {
        #root          html;
        #try_files $uri =404;
        #fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        include        fastcgi_params;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```
- Por ultimo, reiniciamos nginx, mediante:

```
$ systemctl restart nginx
```

**Issue #13: Instalación de Percona Server**

- La contraseña para el usuario root quedo como **grupo03DB!**.
- El usuario creado se llama **'OpenCartUser'@'localhost'**, y su contraseña es **OpenCart.1234**. Este se creo mediante la siguiente invocación:

```
'OpenCartUser'@'localhost' IDENTIFIED BY 'OpenCart.1234';
```

- Se creo la base de datos **OpenCartDB**, mediante la siguiente linea dentro de MySql:

```
CREATE DATABASE OpenCartDB;
```

- Se la entrego todos los privilegios a OpenCartUser sobre la base de datos OpenCartDB, mediante lo siguiente:

```
GRANT ALL PRIVILEGES ON OpenCartDB.* TO 'OpenCartUser'@'localhost';
```

**Issue 12: Configuración de serverblock de nginx**
- Habiendo instalado `php-fpm` hay que configurar `nginx` para usarlo como procesador; para esto se debe hacer configurar el serverblock del sitio en cuestión bajo `/etc/nginx/sites-enabled/`. `nginx` ya viene con la mayor parte de la configuración comentada, por lo que hay que des/comentar lo siguiente:

```conf
    #
    location ~ \.php$ {
	fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  index.php;
        include        fastcgi_params;
	fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    #
    location ~ /\.ht {
        deny  all;
    }
```

- Cabe destacar que tuvimos un problema que indicaba `no input file specified` al intentar ingresar a la página. Luego de investigar, se trataba de un problema de permisos. El proceso `php-fpm` estaba corriendo bajo el usuario `nginx` (por defecto), sin embargo, nuestra instancia de `nginx` estaba corriendo bajo el usuario `grupo03`, por lo que debimos cambiar el usuario:grupo `nginx:nginx` a `grupo03:grupo03` en las configuraciones del `pool` de `php-fpm` bajo `/etc/php-fpm.d/www.conf` en las keys `user` y `group` respectivamente.
- Lo anterior fue logrado gracias a [https://stackoverflow.com/questions/24325695/nginx-and-php-fpm-socket-owner](https://stackoverflow.com/questions/24325695/nginx-and-php-fpm-socket-owner)

**Issue #14: Instalación de Opencart**
- Se siguieron las instrucciones del README, pero se usaron permisos 0750.
- Hubo problemas al tratar de seguir la instalación. El log encontrado en `/var/log/nginx/error.log` sugería que era un problema de permisos ya que `php-fpm` intentaba ejecutar `fopen` fallando con `permission denied`, sin embargo los permisos estaban bien configurados, por lo que se ejecutó un análisis sobre `selinux` (`sealert -a /var/log/audit/audit.log`) y se siguió una solución que era común para la mayoría de los problemas ejecutando `setsebool -P httpd_unified`. Problemas similares fueron tomados como referencia de: [https://stackoverflow.com/questions/3882244/php-fopen-permission-denied](https://stackoverflow.com/questions/3882244/php-fopen-permission-denied) y [https://unix.stackexchange.com/questions/337704/selinux-is-preventing-nginx-from-writing-via-php-fpm](https://unix.stackexchange.com/questions/337704/selinux-is-preventing-nginx-from-writing-via-php-fpm)
- Para el plugin mysql de php (requerido por opencart) se optó por `php-mysqlnd` bajo el siguiente argumento [https://serverfault.com/questions/400434/php-mysqlnd-or-php-mysql](https://serverfault.com/questions/400434/php-mysqlnd-or-php-mysql). Además esta parte (la de instalación de plugins de php, resultó con conflictos en `yum` ya que estamos usando `php 5.6` de un repositorio externo; la solución fue especificar el nombre del paquete del repositorio externo (prefijado con `php56u`).
- Siguiendo las recomendaciones del README, no se utilizó el usuario `root` de la base de datos, en cambio, se creó el usuario `opencart` con contraseña `G03c4rt0p3n!` junto a la DB `opencart`.

**Issue #15: Automatización**

- Una vez instalado ansible (mediante yum install ansible, ya que los repositorios EPEL fueron instalados cuando instalamos php-fpm), debemos modificar el archivo de hosts de cada maquina, el cual se encuentra en /etc/ansible/hosts. Para cada maquina, como ansible correrá de forma interna en cada una, se define un único grupo llamado _[Grupo_03]_, y dentro de este definimos un único servidor, de la forma:

```
localhost ansible_connection=local
```
- Al especificar local le estamos diciendo a ansible que se conecte con el localhost, osea, con la maquina en donde esta instalado.

- Ahora, para cada acción que se requiere automatizar se creo un archivo YAML distinto, los cuales se guardaron dentro de la carpeta /etc/ansible. Hay que destacar el hecho de que, para los que interactuan con la configuración de los serverblocks, se decidió automatizar la configuración de la plantilla general que se utiliza para configurarlos, puesto que todos los problemas que tuvimos con los mismos, preferimos nos arriesgarnos a romper las configuraciones al utilizar la automatización.

- Los archivos concretos son los siguientes (de nuevo, todos se encuentran en la carpeta /etc/ansible):

    - _nginx_install.yml_: El encargado de instalar nginx.
    - php-fpm_install.yml: El encargado de instalar php-fpm.
    - serverblock.yml: El encargado de realizar las configuraciones iniciales del serverblock.
    - TLS.yml: El encargado de descargar y configurar los certificados.

**Issue #16: Nueva Máquina**
- La mayoría de las configuraciones fueron realizadas en #15 con la automatización mediante `ansible`.
- Se permite la interacción entre máquinas por el puerto `3306/tcp` agregando el servicio `mysql` a las zonas `work` de ambas máquinas que están asociadas a la interfaz privada de cada una.

**Issue #17: Reparando la configuración anterior**
- `worker_processes`: 

Syntax:	worker_processes number | auto;
Default:	worker_processes 1;

El valor óptimo es el número de cpu's (es un buen comienzo). Auto intenta auto detectar esa cantidad (configuración usada).

- `worker_connections`: Cantidad máxima de conexiones simultáneas que 1 `worker` puede tener.
- `server_tokens`:

Syntax:	server_tokens on | off | build | string;
Default: server_tokens on;

Se cambia la configuración a `off`, para garantizar mayor seguridad (no indicar versión de `nginx` en el header).

- `listen`: se configura para aceptar `ssl`
- Se configura `access_log` y `error_log` en `server block` para que sean diferenciados en `/var/log/nginx/opencart.{error,access}.log`. Sin embargo, se mantiene la configuración por defecto en `/etc/nginx/nginx.conf` y por ende se tienen logs replicados (el último es del servidor en general).

**Issue #18: TLS**

- Se guardaron los certificados _fullchain.pem_ y _privkey.pem_ dentro de una nuevo carpeta tls, la cual se encuentra en _/etc/tls/_. Se utilizo fullchain ya que es el certificado mas usado por los software de servidores, y privkey ya que el generador de SSL lo pedia explicitamente.

- Para nuestro caso, no fue necesario utilizar todo lo que el generador SSL pedia, pero lo que si hicimos fue indicar en nuestro opencart.conf que escuchara al puerto 443 ssl http2, que redirigiera toda peticion al serverblock hacia https (agregando la linea return 301 https://$host$request_uri al puerto 80, donde normalmente escucha nuestro serverblock), y agregamos los siguientes certificados:

```
ssl_certificate /etc/tls/fullchain.pem;
ssl_certificate_key /etc/tls/privkey.pem;
```
- ssl_stapling: Revisa los registros OCSP de la url en ssl_certificate y los almacena en el cache. En otras palabras, se asegura que los certificados no hayan sido revocados recientemente, y guarda esta verificación en memoria cache, a modo de agilizar la negociación con los que deseen conectarse a nuestra pagina.

- ssl_protocols: Habilita el protocolo especifico, en nuestro caso usamos TLSv1.2, el cual funciona solo cuando OpenSSl tiene versión 1.0.1 o mayor.

- Los beneficios de HTTP/2 son:
    
    - Multiplexing: HTTP/2 es capaz de enviar y recibir datos de forma simultanea a través de un solo stream de datos, lo cual reduce considerablemente los tiempos de comunicación.
    - Priorizacion: HTTP/2 cuenta con mecanismos de priorización, los cuales deciden que respuestas colocar en la pila en cada posicion, lo cual incrementa enormemente el desempeño, sobre todo porque se complementan muy bien con el multiplexing, y que nos permite optimizar de mejor manera que paquetes enviamos a través del único canal que tenemos disponible.