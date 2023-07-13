Certainly! I can provide you with a simplified example of a microservice application using .NET Core, CQRS, and the tables you mentioned. Please note that this example focuses on demonstrating the integration of CQRS into a microservice architecture, and it may not include all the necessary error handling or validations for a production-ready application. Here's the basic structure:

1. Customer Microservice:

   - Create a new .NET Core solution and project for the Customer microservice:
     ```
     dotnet new sln -n MySolution
     dotnet new webapi -n CustomerService
     dotnet sln add CustomerService
     ```

   - Install the required NuGet packages:
     ```
     cd CustomerService
     dotnet add package MediatR
     dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection
     ```

   - Define the Customer domain model and commands:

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

   - Implement the Customer command handler:

     ```csharp
     // Handlers/CreateCustomerCommandHandler.cs
     public class CreateCustomerCommandHandler : IRequestHandler<CreateCustomerCommand, int>
     {
         public async Task<int> Handle(CreateCustomerCommand command, CancellationToken cancellationToken)
         {
             // Implement your logic to create a customer in the database
             var customerId = ...;

             return customerId;
         }
     }
     ```

   - Create the necessary controllers and configure the MediatR in the `Startup.cs` file.

2. Account Microservice and Transaction Microservice:

   Follow a similar approach as the Customer microservice to create separate projects for the Account microservice and Transaction microservice. Define the domain models, commands, and handlers for each microservice based on their respective tables.

3. Loan Microservice:

   - Create a new project for the Loan microservice following the previous steps.

   - Define the Loan domain model and commands:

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

   - Implement the Loan command handler:

     ```csharp
     // Handlers/CreateLoanCommandHandler.cs
     public class CreateLoanCommandHandler : IRequestHandler<CreateLoanCommand, int>
     {
         public async Task<int> Handle(CreateLoanCommand command, CancellationToken cancellationToken)
         {
             // Implement your logic to create a loan in the database
             var loanId = ...;

             return loanId;
         }
     }
     ```

   - Create the necessary controllers and configure the MediatR in the `Startup.cs` file.

4. Loan Schedule Microservice:

   - Create a new project for the Loan Schedule microservice following the previous steps.

   - Define the Loan Schedule domain model and commands:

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

   - Implement the Loan Schedule command handler:

     ```csharp
     // Handlers/CreateLoanScheduleCommandHandler.cs
     public class CreateLoanScheduleCommandHandler : IRequestHandler<CreateLoanScheduleCommand, int>
     {
         public async Task<int> Handle(CreateLoanScheduleCommand command, CancellationToken cancellationToken)
         {
             // Implement your logic to create a loan schedule in the database
             var loanScheduleId = ...;

             return loanScheduleId;
         }
     }
     ```

   - Create the necessary controllers and configure the MediatR in the `Startup.cs` file.

5. Implement the necessary repositories and data access logic for each microservice.

6. Configure communication between microservices:

   To enable communication between microservices, you can use techniques such as HTTP APIs, message queues, or gRPC, depending on your requirements. Implement communication mechanisms to allow interaction between the microservices when necessary.

Please note that this is a simplified example and may not cover all aspects of a complete microservice application. Additionally, you will need to implement database access, handle data validation, and configure any necessary infrastructure components like message queues or service discovery based on your specific needs.