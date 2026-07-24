# Imagen base oficial de Nginx (versión ligera "alpine")
FROM nginx:alpine

# Copiamos nuestro index.html al directorio donde Nginx sirve archivos por defecto
COPY html/ /usr/share/nginx/html/

# Puerto en el que Nginx escucha dentro del contenedor
EXPOSE 80
