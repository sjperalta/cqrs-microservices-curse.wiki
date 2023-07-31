## Introducción

El API Gateway (Puerta de Enlace de API) es un componente central en una arquitectura de microservicios. Tiene varios propósitos y funcionalidades clave:

![image](https://github.com/sjperalta/cqrs-microservices-curse/assets/122115892/59778a41-7bed-4d91-ba49-fc76723fa180)

1. Simplificación y abstracción de la comunicación: El API Gateway actúa como un punto de entrada único para las solicitudes de los clientes hacia los microservicios subyacentes. Simplifica la comunicación entre los clientes y los microservicios al proporcionar una interfaz única y coherente.

2. Enrutamiento y agregación de solicitudes: El API Gateway enruta las solicitudes entrantes a los microservicios adecuados en función de las reglas de enrutamiento configuradas. Puede realizar enrutamiento basado en URL, encabezados, parámetros u otros criterios. También puede combinar o agregar datos de diferentes microservicios en una sola respuesta para evitar la necesidad de múltiples llamadas al cliente.

3. Seguridad y autenticación: El API Gateway proporciona una capa de seguridad para proteger los microservicios subyacentes. Puede manejar la autenticación y autorización de los clientes, validar tokens de acceso, verificar permisos y cifrar la comunicación entre los clientes y los microservicios.

4. Transformación de datos y versionado de API: El API Gateway puede realizar transformaciones en las solicitudes y respuestas, como modificar los formatos de datos, cambiar estructuras JSON o XML, o agregar metadatos adicionales. También puede ayudar a manejar diferentes versiones de API para garantizar la compatibilidad y facilitar la evolución de los microservicios sin afectar a los clientes existentes.

5. Caché y almacenamiento en caché: El API Gateway puede implementar estrategias de almacenamiento en caché para mejorar el rendimiento y reducir la carga en los microservicios subyacentes. Puede almacenar en caché respuestas para solicitudes frecuentes y proporcionar respuestas rápidas a los clientes sin la necesidad de llamar a los microservicios en cada solicitud.

6. Monitoreo y análisis: El API Gateway puede recopilar métricas, registros y datos de tráfico para monitorear y analizar el rendimiento, la utilización y el comportamiento de los microservicios. Esto proporciona información valiosa para la resolución de problemas, la optimización de la infraestructura y la toma de decisiones basada en datos.

En resumen, el API Gateway es una capa de abstracción y control que simplifica la comunicación, mejora la seguridad, optimiza el rendimiento y brinda mayor flexibilidad en una arquitectura de microservicios. Ayuda a construir sistemas más escalables, seguros y eficientes al ofrecer una interfaz única y gestionar aspectos clave como enrutamiento, seguridad y transformación de datos.

## Ejemplo

1. Crea un nuevo proyecto de API Gateway en .NET Core utilizando el siguiente comando:

```bash
dotnet new webapi -n MiApiGateway
```

2. Instala el paquete NuGet de Ocelot en tu proyecto de .NET Core:

```bash
cd MiApiGateway
dotnet add package Ocelot
```

3. Configura el API Gateway en el archivo `ocelot.json`:

```json
{
  "Ocelot": {
    "Routes": [
      {
        "DownstreamPathTemplate": "/api/transactions",
        "DownstreamScheme": "https",
        "DownstreamHostAndPorts": [
          {
            "Host": "localhost",
            "Port": 8080
          }
        ],
        "UpstreamPathTemplate": "/transactions",
        "UpstreamHttpMethod": [ "Get", "Post", "Put", "Delete" ]
      },
      {
        "DownstreamPathTemplate": "/api/transactions/{id}",
        "DownstreamScheme": "https",
        "DownstreamHostAndPorts": [
          {
            "Host": "localhost",
            "Port": 8080
          }
        ],
        "UpstreamPathTemplate": "/transactions/{id}",
        "UpstreamHttpMethod": [ "Get"]
      },
      {
        "DownstreamPathTemplate": "/api/customers",
        "DownstreamScheme": "https",
        "DownstreamHostAndPorts": [
          {
            "Host": "localhost",
            "Port": 5002
          }
        ],
        "UpstreamPathTemplate": "/customers",
        "UpstreamHttpMethod": [ "Get", "Post", "Put", "Delete" ]
      }
    ],
    "GlobalConfiguration": {
      "BaseUrl": "https://localhost:8080"
    }
  }
}
```

4. Configura el API Gateway en el archivo `Startup.cs`:

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Ocelot.DependencyInjection;
using Ocelot.Middleware;

public class Startup
{
    public IConfiguration Configuration { get; }

    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddControllers();

        services.AddOcelot(Configuration);
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        app.UseRouting();

        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllers();
        });

        app.UseOcelot().Wait();
    }
}
```

5. Inicia el API Gateway:

```bash
dotnet run
```

En este ejemplo, el API Gateway está configurado para enrutar las solicitudes a los microservicios CustomerService y LoanService basándose en las rutas definidas. El API Gateway escucha en el puerto 5000 y enruta las solicitudes a los microservicios correspondientes.

Puedes agregar rutas adicionales y configurar diferentes servicios de destino según sea necesario en el archivo `ocelot.json`.

Recuerda reemplazar los hosts de destino (`localhost` y los números de puerto) por las URL o direcciones IP reales de tus microservicios.

Ocelot ofrece diversas características como enrutamiento, equilibrio de carga, descubrimiento de servicios, autenticación, autorización y más, lo que te permite construir un API Gateway robusto para tu arquitectura de microservicios.

Nota: Este es un ejemplo básico y, en un entorno de producción, deberías considerar aspectos como seguridad, tolerancia a fallos, almacenamiento en caché y otros según tus requisitos.