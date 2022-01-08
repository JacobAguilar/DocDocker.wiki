Welcome to the DocDocker wiki!

# Utilizando docker
Se incluye lista de acciones disponibles solo para docker.

### Ver imagenes docker
`docker images`

###  Build de una imagen con archivo **dockerfile** en la ubicacion actual.
`docker build -t loop .`
tener en cuenta que **loop** es la imagen que se va a crear al hacer el build.

### build con dockerfile especificado
`docker build -t prodapp -f build/production.Dockerfile .` 
-f para hacer el find del archivo

###  Run de imagen
`docker run -d --name looper loop`
**looper** es el nombre del contenedor que se creará y **loop** el nombre de la imagen.
-d es **detached** y es para correr en backgroud.

###  Detener un contenedor usando stop
stop envia una señal de **SIGTERM** para terminar el proceso principal del contenedor
`docker stop looper`
**looper** es el nombre del contenedor

### Ver contenedores activos
`docker ps`

### Ver conenedores activos e inactivos
`docker ps -a`

### Ver ultimo conenedores ejecutado
`docker ps -l`

### Acceder al bash de un contenedor en ejecucion
`docker exec -it looper bash`

### Ver los procesos de un contenedor en ejecucion
`docker exec looper ps -ef `

### Eliminar un contenedor
Elimina si el esta inactivo. **app** es el nombre del contenedor
`docker rm app` .
Forzar la eliminacion si el contenedor esta activo usar
`docker rm -f app`

***

# Utilizando docker-compose
