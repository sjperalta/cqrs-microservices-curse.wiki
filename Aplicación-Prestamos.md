A nivel general la aplicacion constara de 3 microservicios.

1. Microservicio de Clientes:

   - Crea una nueva solución y proyecto de .NET Core para el microservicio de Clientes:
     ```
     dotnet new sln -n MiSolucion
     dotnet new webapi -n ServicioClientes
     dotnet sln add ServicioClientes
     ```

   - Instala los paquetes NuGet necesarios:
     ```
     cd ServicioClientes
     dotnet add package MediatR
     dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection
     ```

   - Define el modelo de dominio y los comandos de Cliente:

     ```csharp
     // Models/Customer.cs
     public class Customer
     {
         public int CustomerId { get; set; }
         public string CustomerName { get; set; }
         public DateTime CreatedAt { get; set; }
         public int CustomerType { get; set; }
     }

     // Commands/CreateCustomerCommand.cs
     public class CreateCustomerCommand : IRequest<int>
     {
         public string CustomerName { get; set; }
         public int CustomerType { get; set; }
     }
     ```

   - Implementa el controlador de comandos de Cliente:

     ```csharp
     // Handlers/CreateCustomerCommandHandler.cs
     public class CreateCustomerCommandHandler : IRequestHandler<CreateCustomerCommand, int>
     {
         public async Task<int> Handle(CreateCustomerCommand command, CancellationToken cancellationToken)
         {
             // Implementa tu lógica para crear un cliente en la base de datos
             var customerId = ...;

             return customerId;
         }
     }
     ```

   - Crea los controladores necesarios y configura MediatR en el archivo `Startup.cs`.

2. Microservicio de Cuentas y Microservicio de Transacciones:

   Sigue un enfoque similar al microservicio de Clientes para crear proyectos separados para el microservicio de Cuentas y el microservicio de Transacciones. Define los modelos de dominio, comandos y controladores para cada microservicio en función de sus respectivas tablas.

3. Microservicio de Préstamos:

   - Crea un nuevo proyecto para el microservicio de Préstamos siguiendo los pasos anteriores.

   - Define el modelo de dominio y los comandos de Préstamo:

     ```csharp
     // Models/Loan.cs
     public class Loan
     {
         public int LoanId { get; set; }
         public int AccountId { get; set; }
         public DateTime CreatedAt { get; set; }
         public float Amount { get; set; }
         public int Duration { get; set; }
         public float Rate { get; set; }
     }

     // Commands/CreateLoanCommand.cs
     public class CreateLoanCommand : IRequest<int>
     {
         public int AccountId { get; set; }
         public float Amount { get; set; }
         public int Duration { get; set; }
         public float Rate { get; set; }
     }
     ```

   - Implementa el controlador de comandos de Préstamo:

     ```csharp
     // Handlers/CreateLoanCommandHandler.cs
     public class CreateLoanCommandHandler : IRequestHandler<CreateLoanCommand, int>
     {
         public async Task<int> Handle(CreateLoanCommand command, CancellationToken cancellationToken)
         {
             // Implementa tu lógica para crear un préstamo en la base de datos
             var loanId = ...;

             return loanId;
         }
     }
     ```

   - Crea los controladores necesarios y configura MediatR en el archivo `Startup.cs`.

4. Microservicio de Programa de Pagos de Préstamos:

   - Crea un nuevo proyecto para el microservicio de Programa de Pagos de Préstamos siguiendo los pasos anteriores.

   - Define el modelo de dominio y los comandos de Programa de Pagos de Préstamos:

     ```csharp
     // Models/LoanSchedule.cs
     public class LoanSchedule
     {
         public int LoanScheduleId { get; set; }
         public int LoanId { get; set; }
         public int Period { get; set; }
         public float Capital { get; set; }
         public float Interest { get; set; }
         public float Insurance { get; set; }
         public float Total { get; set; }
         public float Balance { get; set; }
     }

     // Commands/CreateLoanScheduleCommand.cs
     public class CreateLoanScheduleCommand : IRequest<int>
     {
         public int LoanId { get; set; }
         public int Period { get; set; }
         public float Capital { get; set; }
         public float Interest { get; set; }
         public float Insurance { get; set; }
         public float Total { get; set; }
         public float Balance { get; set; }
     }
     ```

   - Implementa el controlador de comandos de Programa de Pagos de Préstamos:

     ```csharp
     // Handlers/CreateLoanScheduleCommandHandler.cs
     public class CreateLoanScheduleCommandHandler : IRequestHandler<CreateLoanScheduleCommand, int>
     {
         public async Task<int> Handle(CreateLoanScheduleCommand command, CancellationToken cancellationToken)
         {
             // Implementa tu lógica para crear un programa de pagos de préstamos en la base de datos
             var loanScheduleId = ...;

             return loanScheduleId;
         }
     }
     ```

   - Crea los controladores necesarios y configura MediatR en el archivo `Startup.cs`.

5. Implementa los repositorios necesarios y la lógica de acceso a datos para cada microservicio.

6. Configura la comunicación entre microservicios:

   Para habilitar la comunicación entre microservicios, puedes utilizar técnicas como APIs HTTP, colas de mensajes o gRPC, según tus requisitos. Implementa mecanismos de comunicación que permitan la interacción entre los microservicios cuando sea necesario.

Ten en cuenta que este es un ejemplo simplificado y puede que no cubra todos los aspectos de una aplicación de microservicios completa. Además, deberás implementar el acceso a la base de datos, manejar la validación de datos y configurar los componentes de infraestructura necesarios, como colas de mensajes o descubrimiento de servicios, según tus necesidades específicas.


Ejemplo aplicación completa. [Bank App](https://github.com/sjperalta/bank-loan-app)