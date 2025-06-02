# Mongo DB
## Instalación y Configuración 

![Logo de GitHub](https://i.blogs.es/ce4ab0/mongodb-logo/1366_2000.jpg)

<p>MongoDb es una herramienta que gestiona bases de datos no relacionales Nosql, en la que se almacena datos en documentos JSON.
Al ser una bade de datos no Sql se usa colecciones a modo de tablas en las que se guarda la informacion. Esta base de datos no permite de la misma forma generar consultas de los datos almacenados.</p>

### Instalación y Configuración 

<p>Antes de instalar MongoDB en una distribución Linux, es importante verificar que la versión del sistema operativo sea compatible. Entre las versiones admitidas se encuentran: 24.04, 22.04 y 20.04.</p>
1. La instalación la realizaremos desde el terminal de ubuntu, lo primero a que debemos hacer es importar la clave publica con el siguiente comando <br>

***

>  sudo apt-get install gnupg curl<br>

2. Seguido de esto creamos el archivo de la lista segun tu distribucion linux, en este caso la version 20.04<br>


***

>  echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list<br>

3. Luego actualizamos los paquetes con el siquiente comando <br>
![im1](https://github.com/PlataformasWeb-P-AA2025/consulta-01-Soffivp/blob/main/imagen/1.png)

***

>  sudo apt-get update<br>

4. Una vez instalado MongoDB estamos listos para instalar su servidor, con el siguiente código se puede instalar la ultima version disponile.<br>



***

>  sudo apt-get install -y mongodb-org<br>
![im1](https://github.com/PlataformasWeb-P-AA2025/consulta-01-Soffivp/blob/main/imagen/3.png)

## Iniciar MongoDB
Para iniciar el servicio de Mongo usamos el siguiente código  <br>


***

>  sudo systemctl start mongod<br>

Para saber si esta corriendo y verificar que todos este funcionando correctamente  <br>


***

>  sudo systemctl status mongod<br>

<p>Una vez iniciado el servicio estamos listos para crear la primera Base de datos, asi que abrimos  mongosh a traves de la lia de comandos> </p>

***

>  mongosh<br>
![im1](https://github.com/PlataformasWeb-P-AA2025/consulta-01-Soffivp/blob/main/imagen/3.png)









