** Issue #30: Configuración Django con S3 **

- Se siguio el tutorial que se presenta en la siguiente pagina: https://www.caktusgroup.com/blog/2014/11/10/Using-Amazon-S3-to-store-your-Django-sites-static-and-media-files/ 

- Las contraseñas de AWS se guardaron en un archivo aparte, llamado local_settings.py, el cual se mantuvo fuera del repositorio. El archivo contiene las cuatro variables necesarias para acceder al bucket (AWS_S3_ACCESS_KEY_ID, AWS_S3_SECRET_ACCESS_KEY, AWS_STORAGE_BUCKET_NAME, AWS_S3_REGION_NAME), ademas del SECRET_KEY suministrado por django.

- A pesar de no tener media files en la pagina de Django, aun así se opto por hacer la distinción entre static y media, ya que no entorpecía el almacenamiento de los archivos estáticos, genera un mayor orden (al almacenar los Static files dentro de su propia carpeta, y no dejarlos en el espacio principal del bucket), y hace que la pagina sea mas escalable, si es que en el futuro se deseara agregar media files a esta.

**Issue #31: Django máquina secundario**
- Se instala docker y docker compose en la máquina secundaria
- Se inicializa y habilita el daemon de docker
- Se clona el repositorio en la máquina secundaria
- Se elimina el componente db de docker-compose.yml
- Se modifica el HOST de la DB en la máquina secundaria al de la máquina principal
- Se abre el puerto 5432 (postgres) en la interfaz privada
- Se inicializa contenedor en máquina secundaria
- Se crea usuario administrador en aplicación de django cuyas credenciales están en el archivo especificado en la máquina principal

**Issue #32: Balanceo de carga**

<u>Métodos de balanceo</u>
- *Round robin*: utiliza el conocido método round robin (elegir cíclicamente a las opciones)
- *Least connections*: siempre se elige máquina con menos conexiones
- *IP Hash*: cada source es dirigido a una máquina en particular dado el hash generado por su IP (hash funciona de manera similiar, pero no con la IP; puede ser un token distinto pasado por el cliente)

///

- Se utiliza *IP Hash* ya que se considera la persistencia de sesiones
- Se da mayor tolerancia al servidor principal mediante las configuraciones `max_fails` y `fail_timeout` ya que es el que tendrá más tráfico de los 2.
- `slow_start` no es configurado ya que no es compatible con el método *IP Hash*