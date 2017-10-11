**Lab 2**

**Issue #11: Instalación de PHP-FPM**

- En este caso utilizaremos TCP para la conexion, ya que nos ahorramos configuracion, ya que nginx ya esta corriendo en TCP.
- En este caso, como no utilizamos socket, no definimos usuario ni grupo, pero de haber utilizado socket, tendriamos que definir al usuario y al grupo como nginx, puesto que este es el usuario en donde esta corriendo nginx.