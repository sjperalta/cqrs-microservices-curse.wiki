## Introducción
RabbitMQ es un sistema de mensajería de código abierto ampliamente utilizado que implementa el protocolo Advanced Message Queuing Protocol (AMQP). Actúa como intermediario entre los productores de mensajes y los consumidores, permitiendo una comunicación asíncrona y basada en eventos entre aplicaciones distribuidas.

![image](https://github.com/sjperalta/cqrs-microservices-curse/assets/122115892/763665ce-879f-4a87-95d3-e4a58f365ea9)

Aquí tienes algunos conceptos clave relacionados con RabbitMQ:

1. Colas (Queues): Las colas son los componentes fundamentales de RabbitMQ. Sirven como puntos de almacenamiento temporal para los mensajes enviados por los productores hasta que los consumidores los reciben y procesan. RabbitMQ almacena los mensajes en colas y los entrega en orden a los consumidores registrados.

2. Productores (Producers): Los productores son las aplicaciones o componentes que envían mensajes a RabbitMQ para su procesamiento posterior. Estos productores publican mensajes en colas específicas utilizando una conexión a RabbitMQ y especificando el nombre de la cola de destino.

3. Consumidores (Consumers): Los consumidores son las aplicaciones o componentes que reciben y procesan los mensajes de RabbitMQ. Se conectan a las colas de RabbitMQ y recuperan los mensajes para su procesamiento. Los consumidores pueden estar suscritos a una o varias colas y recibir mensajes en función de ciertos criterios, como el orden de llegada o la prioridad.

4. Intercambio (Exchange): Los intercambios son componentes de RabbitMQ que reciben mensajes de los productores y los enrutan a las colas correspondientes. Los intercambios determinan la lógica de enrutamiento de mensajes según las reglas y los patrones definidos. RabbitMQ admite varios tipos de intercambios, como intercambio directo, de tema, de encabezado y de fanout.

5. Patrones de enrutamiento: Los patrones de enrutamiento permiten dirigir los mensajes a colas específicas utilizando criterios como claves de enrutamiento, encabezados o patrones de coincidencia. Los diferentes tipos de intercambios en RabbitMQ proporcionan mecanismos flexibles para enrutar mensajes según los patrones definidos.

6. Broker de mensajes: RabbitMQ actúa como un intermediario o "broker" de mensajes entre los productores y los consumidores. Proporciona la infraestructura para garantizar la entrega confiable de mensajes, incluso en situaciones de alta carga o fallas temporales en las aplicaciones.

RabbitMQ ofrece ventajas como la escalabilidad, la fiabilidad y la flexibilidad en los entornos de aplicaciones distribuidas. Puede utilizarse en una amplia gama de casos de uso, como integración de sistemas, procesamiento de eventos, colas de tareas, sistemas de mensajería en tiempo real y mucho más.

## Ejemplo

1. Instala el paquete NuGet del cliente de RabbitMQ en tu proyecto .NET Core:

```
dotnet add package RabbitMQ.Client
```

2. Define una clase de evento:

```csharp
using System;

public class OrderCreatedEvent
{
    public Guid OrderId { get; set; }
    public string CustomerName { get; set; }
    public DateTime OrderDate { get; set; }
    // Agrega cualquier otra propiedad relevante
}
```

3. Configura una conexión a RabbitMQ y publica eventos:

```csharp
using System;
using System.Text;
using RabbitMQ.Client;

public class EventPublisher
{
    private readonly string _exchangeName = "eventos";
    private readonly IConnection _connection;

    public EventPublisher()
    {
        var factory = new ConnectionFactory
        {
            HostName = "localhost", // Reemplaza con los detalles de tu servidor RabbitMQ
            Port = 5672,
            UserName = "guest",
            Password = "guest"
        };

        _connection = factory.CreateConnection();
    }

    public void PublicarEvento(OrderCreatedEvent evento)
    {
        using (var channel = _connection.CreateModel())
        {
            channel.ExchangeDeclare(_exchangeName, ExchangeType.Fanout);

            var mensaje = Encoding.UTF8.GetBytes(JsonConvert.SerializeObject(evento));

            channel.BasicPublish(exchange: _exchangeName, routingKey: "", body: mensaje);
        }
    }
}
```

4. Configura un consumidor de RabbitMQ para manejar los eventos:

```csharp
using System;
using System.Text;
using RabbitMQ.Client;
using RabbitMQ.Client.Events;

public class EventConsumer
{
    private readonly string _exchangeName = "eventos";
    private readonly IConnection _connection;

    public EventConsumer()
    {
        var factory = new ConnectionFactory
        {
            HostName = "localhost", // Reemplaza con los detalles de tu servidor RabbitMQ
            Port = 5672,
            UserName = "guest",
            Password = "guest"
        };

        _connection = factory.CreateConnection();
    }

    public void IniciarEscucha()
    {
        using (var channel = _connection.CreateModel())
        {
            channel.ExchangeDeclare(_exchangeName, ExchangeType.Fanout);
            var nombreCola = channel.QueueDeclare().QueueName;

            channel.QueueBind(queue: nombreCola, exchange: _exchangeName, routingKey: "");

            var consumidor = new EventingBasicConsumer(channel);
            consumidor.Received += (model, ea) =>
            {
                var cuerpo = ea.Body.ToArray();
                var mensaje = Encoding.UTF8.GetString(cuerpo);
                var evento = JsonConvert.DeserializeObject<OrderCreatedEvent>(mensaje);

                // Maneja el evento recibido
                Console.WriteLine($"Evento recibido: OrderId={evento.OrderId}, CustomerName={evento.CustomerName}");
            };

            channel.BasicConsume(queue: nombreCola, autoAck: true, consumer: consumidor);

            Console.WriteLine("Escuchando eventos. Presiona cualquier tecla para salir.");
            Console.ReadKey();
        }
    }
}
```

En este ejemplo, `EventPublisher` es responsable de publicar eventos en el exchange de RabbitMQ, y `EventConsumer` escucha los eventos del exchange y los maneja a medida que se reciben.

Nota: Este es un ejemplo simplificado y, en un escenario real, deberías manejar el control de errores, los acuses de recibo y otras consideraciones según los requisitos de tu aplicación.

Recuerda reemplazar los detalles del servidor RabbitMQ (nombre del host, puerto, nombre de usuario y contraseña) con la configuración real de tu instancia de RabbitMQ.

Asegúrate de manejar la serialización/deserialización de los objetos de evento de manera adecuada. En el ejemplo anterior, se utiliza `JsonConvert` de la biblioteca Newtonsoft.Json para simplificar.

Puedes instanciar las clases `EventPublisher` y `EventConsumer` y utilizarlas para publicar y consumir eventos dentro de tu aplicación según sea necesario.