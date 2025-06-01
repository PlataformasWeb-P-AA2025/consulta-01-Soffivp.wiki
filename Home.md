# Mongo DB
## Instalación y Configuración 

![Logo de GitHub](https://live.mrf.io/statics/i/ps/www.muylinux.com/wp-content/uploads/2019/01/mongodb.png?width=1200&enable=upscale)

<p>MongoDb es una herramienta que gestiona bases de datos no relacionales Nosql, en la que se almacena datos en documentos JSON.
Al ser una bade de datos no Sql se usa colecciones a modo de tablas en las que se guarda la informacion. Esta base de datos no permite de la misma forma generar consultas de los datos almacenados.</p>
## Instalación y Configuración 
<p>Antes de instalar MongoDB en una distribución Linux, es importante verificar que la versión del sistema operativo sea compatible. Entre las versiones admitidas se encuentran: 24.04, 22.04 y 20.04. La instalación la realizaremos desde el terminal de ubuntu, lo primero a que debemos hacer es importar la clave publica con el siguiente comando  </p>
- sudo apt-get install gnupg curl <br>
Seguido de esto creamos el archivo de la lista segun tu distribucion linux, en este caso la version 20.04<br>
-echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
Luego actualizamos los paquetes con el siquiente comando 
-sudo apt-get update
Seguido instalamos el servidor de MongoDb
-sudo apt-get install -y mongodb-org
