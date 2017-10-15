**Lab 2**

**Issue #11: Instalación de PHP-FPM**

- En este caso utilizaremos TCP para la conexion, ya que nos ahorramos configuracion, ya que nginx ya esta corriendo en TCP.
- En este caso, como no utilizamos socket, no definimos usuario ni grupo, pero de haber utilizado socket, tendriamos que definir al usuario y al grupo como nginx, puesto que este es el usuario en donde esta corriendo nginx.
TO DO

**Issue #13: Instalación de Percona Server**

- La contraseña para el usuario root quedo como **Grupo.03**.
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