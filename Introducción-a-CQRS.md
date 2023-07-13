![image](https://github.com/sjperalta/cqrs-microservices-curse/assets/122115892/316c3727-df9a-4438-95f2-b03e5b3348d3)


## CQRS Command Query Responsibility Segregation.
Es un patrón arquitectónico de software que separa la responsabilidad de manejar las operaciones de lectura y escritura en una aplicación.

Tradicionalmente, en una arquitectura típica de aplicaciones, se utilizan el mismo conjunto de objetos y modelos para manejar tanto las operaciones de lectura como las de escritura. Sin embargo, a medida que la complejidad de la aplicación aumenta, se vuelve desafiante manejar eficientemente ambos tipos de operaciones utilizando un único modelo.

CQRS aborda este desafío al introducir una clara separación entre las operaciones de lectura (consultas) y las operaciones de escritura (comandos). Sugiere que los modelos de lectura y escritura deben ser distintos y optimizados para sus propósitos específicos. Esta separación permite diseñar, escalar y optimizar cada modelo de manera independiente, lo que conduce a una mejora en el rendimiento y la flexibilidad.

Aquí están los conceptos clave de CQRS:

1. Comando: Representa la intención de realizar una operación de escritura o actualización en el sistema. Los comandos se utilizan para modificar el estado de la aplicación.

2. Consulta: Representa una solicitud para recuperar datos del sistema. Las consultas se utilizan para obtener información del modelo de lectura sin modificar su estado.

3. Controlador de Comandos: Es responsable de ejecutar los comandos y actualizar el modelo de escritura en consecuencia. Realiza validaciones, aplica reglas de negocio y actualiza el estado del modelo de escritura.

4. Controlador de Consultas: Es responsable de manejar las consultas y recuperar datos del modelo de lectura. Realiza consultas al modelo de lectura y devuelve la información solicitada al solicitante.

5. Modelo de Escritura: Representa la parte de la aplicación que maneja las operaciones de escritura. Se centra en capturar y aplicar la lógica de negocio asociada con la modificación del estado de la aplicación.

6. Modelo de Lectura: Representa la parte de la aplicación que maneja las operaciones de lectura. Se centra en almacenar y optimizar los datos para consultas y entrega de información a los clientes.

Al separar las preocupaciones de lectura y escritura, CQRS permite el desarrollo de sistemas escalables y de alto rendimiento. Permite escalar, optimizar y elegir almacenamientos de datos de manera independiente para los modelos de lectura y escritura. Sin embargo, también introduce una complejidad adicional, ya que los desarrolladores deben gestionar la sincronización entre los dos modelos para garantizar la consistencia de los datos.

Es importante tener en cuenta que CQRS no es una solución universal y debe aplicarse de manera prudente en función de la complejidad y los requisitos específicos de una aplicación. A menudo se utiliza en combinación con el enfoque de Event Sourcing y arquitecturas basadas en eventos para mejorar aún más los beneficios de la separación de operaciones de lectura y escritura.

## Ejemplo:
¡Por supuesto! Aquí tienes el ejemplo traducido de cómo implementar CQRS en una aplicación .NET Core utilizando la biblioteca MediatR:

Primero, debes instalar el paquete NuGet de MediatR en tu proyecto .NET Core:

```
dotnet add package MediatR
```

Consideremos un ejemplo de una aplicación de gestión de tareas simple. Nos enfocaremos en la funcionalidad de creación de tareas.

1. Define los comandos:

```csharp
using MediatR;

public class CreateTaskCommand : IRequest<int>
{
    public string Title { get; set; }
    public string Description { get; set; }
}
```

2. Implementa el controlador de comandos:

```csharp
using MediatR;
using System.Threading;
using System.Threading.Tasks;

public class CreateTaskCommandHandler : IRequestHandler<CreateTaskCommand, int>
{
    public async Task<int> Handle(CreateTaskCommand command, CancellationToken cancellationToken)
    {
        // Realiza la lógica de negocio, persistencia de datos, etc.
        var taskId = ...; // Genera un ID de tarea único o recupéralo de una base de datos

        // Devuelve el ID de la tarea creada
        return taskId;
    }
}
```

3. Configura la tubería de MediatR en el método `ConfigureServices` de la clase `Startup` de tu aplicación:

```csharp
using MediatR;
using Microsoft.Extensions.DependencyInjection;

public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // Agrega MediatR
        services.AddMediatR(typeof(Startup).Assembly);

        // Agrega otras dependencias, servicios y configuraciones
        // ...
    }
}
```

4. Utiliza MediatR para enviar el comando desde tu controlador o servicio:

```csharp
using MediatR;
using Microsoft.AspNetCore.Mvc;
using System.Threading.Tasks;

public class TaskController : Controller
{
    private readonly IMediator _mediator;

    public TaskController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpPost("/tasks")]
    public async Task<IActionResult> CreateTask([FromBody] CreateTaskCommand command)
    {
        var taskId = await _mediator.Send(command);

        // Maneja la respuesta, devuelve el código de estado HTTP apropiado, etc.
        return Ok(taskId);
    }
}
```

En este ejemplo, cuando se envía un `CreateTaskCommand` utilizando MediatR, este será manejado por el `CreateTaskCommandHandler`, donde puedes implementar la lógica de negocio necesaria y la persistencia de datos para crear una nueva tarea. El controlador devuelve el ID de la tarea creada, que puede ser utilizado en el controlador o procesado posteriormente según sea necesario.

Al utilizar MediatR y seguir el patrón CQRS, se separa la operación de escritura (comando) de la operación de lectura (consulta) y se logra un código modular y fácil de mantener. Esto permite una mejor escalabilidad, capacidad de prueba y separación de responsabilidades dentro de tu aplicación.
