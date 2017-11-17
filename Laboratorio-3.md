**Issue #20: Optimización Base de Datos (Master)**

* Se contesto a todas las preguntas realizadas por el wizard de la manera mas cercana posible a la realidad de nuestro sistema.
* A pesar de que el wizard recomendó no utilizar server_id = 1, el hecho de que solo tenemos dos servidores hace que no tengo mayor impacto, pero de agregar mas slaves al sistema se debería entrar a reconsiderar esta decisión.
* Se dejo a **max_connections** = 100, ya que el valor por defecto entregado por el wizard (500) parecía demasiado para nuestro caso.
* El valor de **innodb-buffer-pool-size** se tomo considerando el tamaño máximo de la memoria en la maquina (1 GB), y sabiendo la importancia del mismo y la necesidad de que sea grande, pero sin dejar de lado el hecho de que no es lo único corriendo en el sistema, se opto por asignarle 624M, siguiendo la recomendación del wizard, como una cantidad razonable de memoria a ser utilizada por la BD, pero dejando un cierto margen para otros procesos.
* El valor de **innodb_log_file_size** fue tomado directamente de la sugerencia del wizard, el cual lo seteo en 64M, el cual es superior al valor por defecto de los logfile (48M), ya que a mayor tamaño de estos archivos mejor desempeño tendrá la base de datos para operaciones de carga del buffer.
* El valor **innodb_file_per_table** fue seteado en 1, a modo de tener mayor seguridad en el sistema, al almacenar la tabla (datos e indices) en un archivo fuera de la BD misma, con lo cual facilitamos la creación de backups y le ahorramos memoria al la BD.
* Se dejo a innodb_flush_log_at_trx_commit en 1 debido a que, el perder transacciones en un crash es mucho mas critico que ganar en desempeño, lo cual ya estamos logrando mediante otros settings. Nuestra mayor prioridad es siempre seguridad de los datos que velocidad en las transacciones, al menos para este tipo de servicio.
* Para innodb_flush_method, se uso 0_DIRECT principalmente por que estaba disponible en el sistema, y no encontramos una desventaja directa en usarlo.
* Se dejo el valor por defecto en innodb_log_buffer_size, ya que, como la instancia de MySql ya había sido iniciado, no iba a tener impacto en nuestras tablas.
* Se desactivo lo relacionado con el query cache (query_cache_size=0 y query_cache_type=0), ya que se espera que los datos cambien constantemente en el tiempo, por lo que almacenar las queries en memoria terminaría siendo un desperdicio de la misma, y solo traería mas problemas para el sistema.
* Para el tema del logging se opto por dejar el clasico log-error, a modo de detectar y debuggear la base de datos de ser necesario, ademas de habilitar y definir la localización de un slow-query-log, a modo de detectar e intentar optimizar aquellas queries que estén tardando una cantidad excesiva de tiempo.

**Issue #21: Optimización Base de Datos (Slave)**

Todas las configuraciones detalladas en el Issue #20 se mantienen para este caso.

Adicionalmente, respecto a configuraciones de seguridad:

- `max-allowed-packet: 16MB`, establece un tamaño máximo por paquete.
- `max-connect-errors: 1000000`, máxima cantidad de conexiones seguidas que hayan sido interrumpidas.
- `skip-name-resolve`, indica que los *hosts* deben ser indicados con IPs.
- `sysdata-is-now`: normalizar la función date para que se comporte deterministamente como si fuera `now`.

Finalmente, como se trata de un servidor *slave* hay configuraciones específicas para promover sólo lectura:

- `read-only = 1`
- `skip-slave-start = 1`, hay que iniciar el slave manualmente.
- `log-slave-updates = 1`, habilitar el logging en el *slave*.
- `relay-log = /var/lib/mysql/relay-bin`, similar al *bin-log* (registra updates en el slave)
- `slave-net-timeout = 60`, 1 minuto de timeout master -> slave.
- `sync-* = 1`, sincronizar distintos atributos del servidor master en el slave (info, relay-log, relay-log-info)

**Issue #22: Replicación**

* Se siguio al pie de la letra la documentacion dada.
* El primer problema encontrado fue que, al enviar la copia de la DB hecha con innobackupex al Slave, el servicio de MySql no iniciaba, lo cual se debia a una falta de permisos por parte del Slave para acceder a los datos de la misma. Estos se resolvio entregando permisos de forma recursiva, y otorgando los permisos pedidos por SELinux, lo cual se hizo con:

```
chown -R mysql:mysql /var/lib/mysql
restorecon -Rv /var/lib/mysql
```

* Tuvimos algunas dificultades menores para conectarnos desde el Slave al master, las cuales se debían a que estábamos usando la ip publica de este, en lugar de su ip privada.
* El segundo gran problema que nos encontramos fue la inexistencia del archivo xtrabackup_binlog_info desde el lado del Slave, lo cual se debía a que no estábamos habilitando la configuración **log_bin** en el lado del Master. Una vez habilitada tuvimos que re hacer la configuración del Slave, replicarlo como tal desde el usuario root, y ahí funciono sin mayor problema.