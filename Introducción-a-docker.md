
Recursos:
[Imagenes .NET Core](https://hub.docker.com/_/microsoft-dotnet-sdk?ref=blog.christian-schou.dk)
Ejemplo de un archivo Dockerfile para uno de los microservicios (Microservicio de Clientes) en la aplicación:

```dockerfile
# Etapa de construcción
FROM mcr.microsoft.com/dotnet/sdk:5.0 AS build
WORKDIR /app

# Copiar csproj y restaurar dependencias
COPY CustomerService.csproj .
RUN dotnet restore

# Copiar el resto del código fuente y construir la aplicación
COPY . .
RUN dotnet build -c Release --no-restore

## Correr Docker compose


# Publicar la aplicación
RUN dotnet publish -c Release -o out --no-restore

# Etapa de ejecución
FROM mcr.microsoft.com/dotnet/aspnet:5.0 AS runtime
WORKDIR /app
COPY --from=build /app/out .
EXPOSE 80
ENTRYPOINT ["dotnet", "CustomerService.dll"]
```

Para utilizar este Dockerfile, sigue estos pasos:

1. Crea un nuevo archivo llamado `Dockerfile` (sin ninguna extensión de archivo) en el directorio raíz del proyecto del Microservicio de Clientes.

2. Copia el contenido del Dockerfile mencionado anteriormente y pégalo en el archivo `Dockerfile`.

3. Construye la imagen de Docker usando el siguiente comando:
   ```
   docker build -t customer-service .
   ```

   Esto construirá la imagen de Docker y la etiquetará con el nombre "customer-service" (puedes cambiar el nombre si lo deseas).

4. Ejecuta el contenedor de Docker usando el siguiente comando:
   ```
   docker run -d -p 80:80 customer-service
   ```
5. Ejecutar la herramienta docker compose
``` docker-compose build ```
``` docker-compose up```

6. Pasar Parametros
``` docker-compose run api batch```


   Esto iniciará un contenedor basado en la imagen que construiste y mapeará el puerto 80 del contenedor al puerto 80 de tu máquina local.

Ahora, tu Microservicio de Clientes se ejecutará dentro de un contenedor de Docker. Puedes repetir el mismo proceso para otros microservicios creando archivos Dockerfile separados para cada microservicio y construyendo imágenes de Docker por separado.