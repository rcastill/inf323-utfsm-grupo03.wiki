** Issue #30: Configuración Django con S3 **

- Se siguio el tutorial que se presenta en la siguiente pagina: https://www.caktusgroup.com/blog/2014/11/10/Using-Amazon-S3-to-store-your-Django-sites-static-and-media-files/ 

- Las contraseñas de AWS se guardaron en un archivo aparte, llamado local_settings.py, el cual se mantuvo fuera del repositorio. El archivo contiene las cuatro variables necesarias para acceder al bucket (AWS_S3_ACCESS_KEY_ID, AWS_S3_SECRET_ACCESS_KEY, AWS_STORAGE_BUCKET_NAME, AWS_S3_REGION_NAME), ademas del SECRET_KEY suministrado por django.

- A pesar de no tener media files en la pagina de Django, aun así se opto por hacer la distinción entre static y media, ya que no entorpecía el almacenamiento de los archivos estáticos, genera un mayor orden (al almacenar los Static files dentro de su propia carpeta, y no dejarlos en el espacio principal del bucket), y hace que la pagina sea mas escalable, si es que en el futuro se deseara agregar media files a esta.