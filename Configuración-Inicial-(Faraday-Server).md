# Intro

Faraday Server esta destinado a gestionar las Bases de Datos de CouchDB permitiendo en un entorno centralizado consolidar la información, ejecutar tareas periódicas de backup y elaboración de reportes.

# Requisitos

`# cd faraday`<br>
`/faraday# cat requirements_server.txt`

distribute==0.7.3<br>
python-docx==0.7.6<br>
six==1.9.0<br>
matplotlib==1.4.2<br>

# Configuración inicial

Para iniciar el Setup inicial es necesario correr el ejecutable **./setup_server.sh**

`/faraday# ./setup_server.sh`

![](https://raw.github.com/wiki/tartamar/faraday/images/faraday_setup_libraries.png)

`[+] Install required libraries? [y/N]`

* Instala las librerías necesarias para ejecutar la aplicación. Estas se encuentran definidas en el archivo requirements_server.txt

`[+] Add admin user 'faraday' to couchdb [y/N]`

* Crea el usuario administrador de couchdb para el uso de la aplicación.

`[+] Install backup crontab? [y/N]`

* Instala un proceso batch para ejecutar de manera periodica tareas de backup de las bases de datos.

`[+] Install Report Generation crontab? [y/N]`

* Instala un proceso batch para la ejecucion y elaboracion de reportes en forma automatizada.

`[+] Faraday server it's full configured`


# Restaurar el usuario administrador de Couchdb

Es posible restaurar los usuarios de la base de datos utilizando el siguiente script:

`/faraday# ./reset_admin_couchdb.sh`

**IMPORTANTE: El proceso eliminara los usuarios existentes**