<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's a <strong>simple and complete explanation</strong> of <strong>Azure Event Hub</strong>, including <strong>what it does</strong>, <strong>examples of ingestion</strong>, <strong>outgest/consumers</strong>, and <strong>C# code snippets</strong> using <strong>Azure Function</strong>.</p>
<hr>
<h2>📘 What is Azure Event Hub?</h2>
<p><strong>Azure Event Hub</strong> is a <strong>big data streaming platform and event ingestion service</strong>.</p>
<ul>
<li>
<p>Think of it as a <strong>"high-throughput pipeline"</strong> that takes in millions of <strong>real-time events</strong> per second from multiple sources and stores them <strong>temporarily</strong> for processing.</p>
</li>
</ul>
<hr>
<h2>📥 Ingestion (Senders)</h2>
<p>"<strong>Ingestion</strong>" means pushing data/events to Event Hub.</p>
<p><strong>Typical senders:</strong></p>
<ul>
<li>
<p>Applications (web/mobile/IoT)</p>
</li>
<li>
<p>Microservices</p>
</li>
<li>
<p>Azure IoT Hub</p>
</li>
<li>
<p>Kafka producers</p>
</li>
<li>
<p>Event-generating hardware (like sensors)</p>
</li>
</ul>
<p><strong>Real-world examples:</strong></p>
<ul>
<li>
<p>IoT sensors sending temperature data</p>
</li>
<li>
<p>Apps logging user activities in real-time</p>
</li>
<li>
<p>Stock trading systems pushing live trade events</p>
</li>
<li>
<p>Vehicles streaming GPS coordinates every few seconds</p>
</li>
</ul>
<hr>
<h2>📤 Outgest (Receivers / Consumers)</h2>
<p>"<strong>Outgest</strong>" means <strong>reading or processing</strong> events.</p>
<p><strong>Typical consumers:</strong></p>
<ul>
<li>
<p><strong>Azure Functions</strong> (serverless processor)</p>
</li>
<li>
<p><strong>Azure Stream Analytics</strong></p>
</li>
<li>
<p><strong>Apache Spark / Databricks</strong></p>
</li>
<li>
<p><strong>Custom .NET/Java/Python processors</strong></p>
</li>
</ul>
<hr>
<h2>🔁 Difference Between Event Hub and Service Bus?</h2>

Feature | Event Hub | Service Bus
-- | -- | --
Use Case | Real-time data streaming | Enterprise messaging
Message retention | Time-based (1–7 days) | Queue-based until consumed
Consumer model | Partitioned / parallel readers | Point-to-point / pub-sub
Ideal for | Telemetry, logs, sensors, etc. | Order-sensitive business processes


<hr>
<h2>🧠 Key Concepts</h2>
<ul>
<li>
<p><strong>Event Hub Namespace</strong>: Container for hubs.</p>
</li>
<li>
<p><strong>Event Hub</strong>: The stream (like a topic).</p>
</li>
<li>
<p><strong>Partition</strong>: Logical stream split for parallel processing.</p>
</li>
<li>
<p><strong>Consumer Group</strong>: Allows <strong>multiple independent apps</strong> to read the same data.</p>
</li>
</ul>
<hr>
<h2>🚀 Sample Code: Send to Event Hub (C# Console)</h2>
<pre><code class="language-csharp">using Azure.Messaging.EventHubs;
using Azure.Messaging.EventHubs.Producer;

string connectionString = "&lt;EVENT_HUBS_NAMESPACE_CONNECTION_STRING&gt;";
string eventHubName = "&lt;EVENT_HUB_NAME&gt;";

await using var producerClient = new EventHubProducerClient(connectionString, eventHubName);

// Create a batch
using EventDataBatch eventBatch = await producerClient.CreateBatchAsync();

eventBatch.TryAdd(new EventData("Event 1"));
eventBatch.TryAdd(new EventData("Event 2"));
eventBatch.TryAdd(new EventData("Event 3"));

await producerClient.SendAsync(eventBatch);

Console.WriteLine("Events sent!");
</code></pre>
<hr>
<h2>⚡ Azure Function: Trigger on Event Hub</h2>
<h3>🔹 <code inline="">function.json</code></h3>
<pre><code class="language-json">{
  "bindings": [
    {
      "type": "eventHubTrigger",
      "name": "events",
      "direction": "in",
      "eventHubName": "myeventhub",
      "connection": "EventHubConnection",
      "cardinality": "many",
      "consumerGroup": "$Default"
    }
  ]
}
</code></pre>
<h3>🔹 C# Function Code</h3>
<pre><code class="language-csharp">using Microsoft.Azure.WebJobs;
using Microsoft.Extensions.Logging;
using System.Text;
using Azure.Messaging.EventHubs;

public static class EventHubListener
{
    [FunctionName("EventHubListener")]
    public static void Run([EventHubTrigger("myeventhub", Connection = "EventHubConnection", ConsumerGroup = "$Default")] EventData[] events, ILogger log)
    {
        foreach (var eventData in events)
        {
            string body = Encoding.UTF8.GetString(eventData.EventBody.ToArray());
            log.LogInformation($"Received event: {body}");
        }
    }
}
</code></pre>
<hr>
<h2>🛠 Tips for Using Azure Event Hub</h2>
<ul>
<li>
<p><strong>Use batching</strong> to reduce cost and improve throughput.</p>
</li>
<li>
<p>Use <strong>consumer groups</strong> when you have <strong>multiple downstream processors</strong> (like Azure Functions + Stream Analytics).</p>
</li>
<li>
<p>Use <strong>Azure Monitor</strong> to track Event Hub performance.</p>
</li>
<li>
<p>Keep messages <strong>small (~1 KB each)</strong> for optimal performance.</p>
</li>
</ul>
<hr>
<h2>📚 Resources</h2>
<ul>
<li>
<p><a href="https://learn.microsoft.com/en-us/azure/event-hubs/">Azure Event Hubs Documentation</a></p>
</li>
<li>
<p><a href="https://www.nuget.org/packages/Azure.Messaging.EventHubs">Event Hubs .NET SDK</a></p>
</li>
<li>
<p><a href="https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs">Event Hub Triggers in Azure Functions</a></p>
</li>
</ul>
<hr>
<p>Would you like this converted into a GitHub Markdown page too?</p></body></html><!--EndFragment-->
</body>
</html>Here's a **simple and complete explanation** of **Azure Event Hub**, including **what it does**, **examples of ingestion**, **outgest/consumers**, and **C# code snippets** using **Azure Function**.

---

## 📘 What is Azure Event Hub?

**Azure Event Hub** is a **big data streaming platform and event ingestion service**.

* Think of it as a **"high-throughput pipeline"** that takes in millions of **real-time events** per second from multiple sources and stores them **temporarily** for processing.

---

## 📥 Ingestion (Senders)

"**Ingestion**" means pushing data/events to Event Hub.

**Typical senders:**

* Applications (web/mobile/IoT)
* Microservices
* Azure IoT Hub
* Kafka producers
* Event-generating hardware (like sensors)

**Real-world examples:**

* IoT sensors sending temperature data
* Apps logging user activities in real-time
* Stock trading systems pushing live trade events
* Vehicles streaming GPS coordinates every few seconds

---

## 📤 Outgest (Receivers / Consumers)

"**Outgest**" means **reading or processing** events.

**Typical consumers:**

* **Azure Functions** (serverless processor)
* **Azure Stream Analytics**
* **Apache Spark / Databricks**
* **Custom .NET/Java/Python processors**

---

## 🔁 Difference Between Event Hub and Service Bus?

| Feature           | Event Hub                      | Service Bus                        |
| ----------------- | ------------------------------ | ---------------------------------- |
| Use Case          | Real-time **data streaming**   | **Enterprise messaging**           |
| Message retention | Time-based (1–7 days)          | Queue-based until consumed         |
| Consumer model    | Partitioned / parallel readers | Point-to-point / pub-sub           |
| Ideal for         | Telemetry, logs, sensors, etc. | Order-sensitive business processes |

---

## 🧠 Key Concepts

* **Event Hub Namespace**: Container for hubs.
* **Event Hub**: The stream (like a topic).
* **Partition**: Logical stream split for parallel processing.
* **Consumer Group**: Allows **multiple independent apps** to read the same data.

---

## 🚀 Sample Code: Send to Event Hub (C# Console)

```csharp
using Azure.Messaging.EventHubs;
using Azure.Messaging.EventHubs.Producer;

string connectionString = "<EVENT_HUBS_NAMESPACE_CONNECTION_STRING>";
string eventHubName = "<EVENT_HUB_NAME>";

await using var producerClient = new EventHubProducerClient(connectionString, eventHubName);

// Create a batch
using EventDataBatch eventBatch = await producerClient.CreateBatchAsync();

eventBatch.TryAdd(new EventData("Event 1"));
eventBatch.TryAdd(new EventData("Event 2"));
eventBatch.TryAdd(new EventData("Event 3"));

await producerClient.SendAsync(eventBatch);

Console.WriteLine("Events sent!");
```

---

## ⚡ Azure Function: Trigger on Event Hub

### 🔹 `function.json`

```json
{
  "bindings": [
    {
      "type": "eventHubTrigger",
      "name": "events",
      "direction": "in",
      "eventHubName": "myeventhub",
      "connection": "EventHubConnection",
      "cardinality": "many",
      "consumerGroup": "$Default"
    }
  ]
}
```

### 🔹 C# Function Code

```csharp
using Microsoft.Azure.WebJobs;
using Microsoft.Extensions.Logging;
using System.Text;
using Azure.Messaging.EventHubs;

public static class EventHubListener
{
    [FunctionName("EventHubListener")]
    public static void Run([EventHubTrigger("myeventhub", Connection = "EventHubConnection", ConsumerGroup = "$Default")] EventData[] events, ILogger log)
    {
        foreach (var eventData in events)
        {
            string body = Encoding.UTF8.GetString(eventData.EventBody.ToArray());
            log.LogInformation($"Received event: {body}");
        }
    }
}
```

---

## 🛠 Tips for Using Azure Event Hub

* **Use batching** to reduce cost and improve throughput.
* Use **consumer groups** when you have **multiple downstream processors** (like Azure Functions + Stream Analytics).
* Use **Azure Monitor** to track Event Hub performance.
* Keep messages **small (\~1 KB each)** for optimal performance.

---

## 📚 Resources

* [[Azure Event Hubs Documentation](https://learn.microsoft.com/en-us/azure/event-hubs/)](https://learn.microsoft.com/en-us/azure/event-hubs/)
* [[Event Hubs .NET SDK](https://www.nuget.org/packages/Azure.Messaging.EventHubs)](https://www.nuget.org/packages/Azure.Messaging.EventHubs)
* [[Event Hub Triggers in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs)

---

Here is your **Azure Event Hub documentation** in proper **Markdown format**, ready to save as `azure-event-hub.md` in your GitHub Pages repo:

---

````markdown
# 📘 Azure Event Hub Documentation

Azure Event Hub is a **big data streaming platform and event ingestion service**. It enables real-time event streaming with high throughput and low latency.

---

## ✅ What Does Azure Event Hub Do?

- Accepts **millions of events per second** from devices, apps, or services.
- Stores events temporarily and makes them available for processing.
- Ideal for real-time **telemetry**, **logging**, and **data pipelines**.

---

## 📥 Ingestion (Senders)

**Ingestion** is the process of sending events to Event Hub.

### Common Sources:
- IoT sensors
- Backend apps
- Logging services
- Kafka-compatible producers

### Real-World Examples:
- IoT device sending temperature readings
- Mobile app sending activity logs
- Vehicles streaming GPS data
- Financial app sending live trade events

---

## 📤 Outgest (Receivers / Consumers)

**Outgest** is reading and processing data from Event Hub.

### Common Consumers:
- Azure Functions
- Azure Stream Analytics
- Azure Databricks / Apache Spark
- Custom apps (C#, Java, Python)

---

## 🔁 Event Hub vs. Service Bus

| Feature            | Event Hub                          | Service Bus                        |
|--------------------|------------------------------------|------------------------------------|
| Use Case           | Real-time **data streaming**       | **Enterprise messaging**           |
| Message retention  | Time-based (1–7 days)              | Queue-based until consumed         |
| Consumer model     | Partitioned / parallel readers     | Point-to-point / pub-sub           |
| Ideal for          | Telemetry, logs, sensors, etc.     | Order-sensitive business workflows |

---

## 🧠 Key Concepts

- **Namespace**: Container for Event Hubs
- **Event Hub**: The event stream
- **Partition**: Divides stream for scale-out
- **Consumer Group**: Allows multiple apps to read the same data independently

---

## 🚀 Sample: Send to Event Hub (C# Console)

```csharp
using Azure.Messaging.EventHubs;
using Azure.Messaging.EventHubs.Producer;

string connectionString = "<EVENT_HUBS_NAMESPACE_CONNECTION_STRING>";
string eventHubName = "<EVENT_HUB_NAME>";

await using var producerClient = new EventHubProducerClient(connectionString, eventHubName);

// Create a batch
using EventDataBatch eventBatch = await producerClient.CreateBatchAsync();

eventBatch.TryAdd(new EventData("Event 1"));
eventBatch.TryAdd(new EventData("Event 2"));
eventBatch.TryAdd(new EventData("Event 3"));

await producerClient.SendAsync(eventBatch);

Console.WriteLine("Events sent!");
````

---

## ⚡ Azure Function Trigger for Event Hub

### 🔹 `function.json`

```json
{
  "bindings": [
    {
      "type": "eventHubTrigger",
      "name": "events",
      "direction": "in",
      "eventHubName": "myeventhub",
      "connection": "EventHubConnection",
      "cardinality": "many",
      "consumerGroup": "$Default"
    }
  ]
}
```

### 🔹 Azure Function C# Code

```csharp
using Microsoft.Azure.WebJobs;
using Microsoft.Extensions.Logging;
using System.Text;
using Azure.Messaging.EventHubs;

public static class EventHubListener
{
    [FunctionName("EventHubListener")]
    public static void Run(
        [EventHubTrigger("myeventhub", Connection = "EventHubConnection", ConsumerGroup = "$Default")] EventData[] events,
        ILogger log)
    {
        foreach (var eventData in events)
        {
            string body = Encoding.UTF8.GetString(eventData.EventBody.ToArray());
            log.LogInformation($"Received event: {body}");
        }
    }
}
```

---

## 🛠 Best Practices

* Use **batching** for high-throughput ingestion.
* Create **separate consumer groups** for independent processing systems.
* Monitor throughput using **Azure Monitor / Insights**.
* Keep event payloads **small (\~1 KB)** when possible.

---

## 📚 Useful Links

* [[Azure Event Hubs Documentation](https://learn.microsoft.com/en-us/azure/event-hubs/)](https://learn.microsoft.com/en-us/azure/event-hubs/)
* [[Event Hubs .NET SDK (NuGet)](https://www.nuget.org/packages/Azure.Messaging.EventHubs/)](https://www.nuget.org/packages/Azure.Messaging.EventHubs/)
* [[Azure Function Trigger for Event Hubs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs)

```

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the <strong>enhanced Markdown version</strong> of your <strong>Azure Event Hub documentation</strong>, including <strong>Apache Kafka-compatible .NET Core code snippets</strong> for both <strong>Sender</strong> (Producer) and <strong>Receiver</strong> (Consumer), fully compatible with <strong>GitHub Markdown</strong>.</p>
<p>Save it as <code inline="">azure-event-hub-kafka-dotnet.md</code>:</p>
<hr>
<pre><code class="language-markdown"># 📘 Azure Event Hub with Apache Kafka - .NET Core Guide

Azure Event Hub is a fully managed, real-time data ingestion service that also offers **Kafka protocol compatibility**. This allows you to use **Apache Kafka SDKs**, including **Confluent.Kafka**, with **Azure Event Hubs**.

---

## ✅ Prerequisites

- Azure Event Hubs Namespace with Kafka enabled.
- Event Hub name (works like a Kafka topic).
- SAS key or Azure AD credentials.
- Install NuGet package:

```bash
dotnet add package Confluent.Kafka
</code></pre>
<hr>
<h2>📥 Kafka Producer (.NET Core)</h2>
<h3>🔹 Send Events to Event Hub using Kafka Protocol</h3>
<pre><code class="language-csharp">using Confluent.Kafka;

var config = new ProducerConfig
{
    BootstrapServers = "&lt;your-namespace&gt;.servicebus.windows.net:9093",
    SecurityProtocol = SecurityProtocol.SaslSsl,
    SaslMechanism = SaslMechanism.Plain,
    SaslUsername = "$ConnectionString",
    SaslPassword = "&lt;your-eventhub-connection-string&gt;",
    BrokerVersionFallback = "1.0.0",
    ApiVersionRequest = false
};

string topic = "&lt;eventhub-name&gt;";

using var producer = new ProducerBuilder&lt;Null, string&gt;(config).Build();

for (int i = 0; i &lt; 5; i++)
{
    var message = new Message&lt;Null, string&gt; { Value = $"Message {i}" };
    var deliveryReport = await producer.ProduceAsync(topic, message);
    Console.WriteLine($"Delivered '{deliveryReport.Value}' to '{deliveryReport.TopicPartitionOffset}'");
}
</code></pre>
<hr>
<h2>📤 Kafka Consumer (.NET Core)</h2>
<h3>🔹 Receive Events from Event Hub using Kafka Protocol</h3>
<pre><code class="language-csharp">using Confluent.Kafka;

var config = new ConsumerConfig
{
    BootstrapServers = "&lt;your-namespace&gt;.servicebus.windows.net:9093",
    SecurityProtocol = SecurityProtocol.SaslSsl,
    SaslMechanism = SaslMechanism.Plain,
    SaslUsername = "$ConnectionString",
    SaslPassword = "&lt;your-eventhub-connection-string&gt;",
    GroupId = "$Default",
    AutoOffsetReset = AutoOffsetReset.Earliest,
    BrokerVersionFallback = "1.0.0",
    ApiVersionRequest = false
};

string topic = "&lt;eventhub-name&gt;";

using var consumer = new ConsumerBuilder&lt;Ignore, string&gt;(config).Build();

consumer.Subscribe(topic);

Console.WriteLine("Listening for messages...");

try
{
    while (true)
    {
        var cr = consumer.Consume();
        Console.WriteLine($"Received message: {cr.Message.Value} at {cr.TopicPartitionOffset}");
    }
}
catch (OperationCanceledException)
{
    consumer.Close();
}
</code></pre>
<hr>
<h2>⚠️ Important Notes</h2>
<ul>
<li>
<p>Kafka protocol access uses <strong>port 9093 over TLS</strong>.</p>
</li>
<li>
<p>SASL/PLAIN mechanism is required; the username must be <strong><code inline="">$ConnectionString</code></strong>, and the password is your <strong>connection string</strong>.</p>
</li>
<li>
<p>You must <strong>enable Kafka protocol</strong> on your Event Hub namespace (this is on by default).</p>
</li>
</ul>
<hr>
<h2>🧠 Concepts Recap</h2>

Term | Kafka Equivalent | Azure Event Hub Term
-- | -- | --
Topic | Kafka topic | Event Hub
Consumer Group | Kafka consumer group | Event Hub consumer group
Broker | Kafka broker | Event Hub Namespace


<hr>
<h2>📚 Useful Links</h2>
<ul>
<li>
<p><a href="https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-for-kafka-ecosystem-overview">Event Hub Kafka Overview</a></p>
</li>
<li>
<p><a href="https://www.nuget.org/packages/Confluent.Kafka">Confluent.Kafka NuGet Package</a></p>
</li>
<li>
<p><a href="https://learn.microsoft.com/en-us/azure/event-hubs/">Azure Event Hubs Documentation</a></p>
</li>
</ul>
<pre><code>
---

✅ Save this as `azure-event-hub-kafka-dotnet.md` in your GitHub repository.

Let me know if you want a **Kafka + Event Hub Docker testing setup**, or to integrate this into **GitHub Pages with a sidebar navigation**.
</code></pre></body></html><!--EndFragment-->
</body>
</html>Here's the **enhanced Markdown version** of your **Azure Event Hub documentation**, including **Apache Kafka-compatible .NET Core code snippets** for both **Sender** (Producer) and **Receiver** (Consumer), fully compatible with **GitHub Markdown**.

Save it as `azure-event-hub-kafka-dotnet.md`:

---

````markdown
# 📘 Azure Event Hub with Apache Kafka - .NET Core Guide

Azure Event Hub is a fully managed, real-time data ingestion service that also offers **Kafka protocol compatibility**. This allows you to use **Apache Kafka SDKs**, including **Confluent.Kafka**, with **Azure Event Hubs**.

---

## ✅ Prerequisites

- Azure Event Hubs Namespace with Kafka enabled.
- Event Hub name (works like a Kafka topic).
- SAS key or Azure AD credentials.
- Install NuGet package:

```bash
dotnet add package Confluent.Kafka
````

---

## 📥 Kafka Producer (.NET Core)

### 🔹 Send Events to Event Hub using Kafka Protocol

```csharp
using Confluent.Kafka;

var config = new ProducerConfig
{
    BootstrapServers = "<your-namespace>.servicebus.windows.net:9093",
    SecurityProtocol = SecurityProtocol.SaslSsl,
    SaslMechanism = SaslMechanism.Plain,
    SaslUsername = "$ConnectionString",
    SaslPassword = "<your-eventhub-connection-string>",
    BrokerVersionFallback = "1.0.0",
    ApiVersionRequest = false
};

string topic = "<eventhub-name>";

using var producer = new ProducerBuilder<Null, string>(config).Build();

for (int i = 0; i < 5; i++)
{
    var message = new Message<Null, string> { Value = $"Message {i}" };
    var deliveryReport = await producer.ProduceAsync(topic, message);
    Console.WriteLine($"Delivered '{deliveryReport.Value}' to '{deliveryReport.TopicPartitionOffset}'");
}
```

---

## 📤 Kafka Consumer (.NET Core)

### 🔹 Receive Events from Event Hub using Kafka Protocol

```csharp
using Confluent.Kafka;

var config = new ConsumerConfig
{
    BootstrapServers = "<your-namespace>.servicebus.windows.net:9093",
    SecurityProtocol = SecurityProtocol.SaslSsl,
    SaslMechanism = SaslMechanism.Plain,
    SaslUsername = "$ConnectionString",
    SaslPassword = "<your-eventhub-connection-string>",
    GroupId = "$Default",
    AutoOffsetReset = AutoOffsetReset.Earliest,
    BrokerVersionFallback = "1.0.0",
    ApiVersionRequest = false
};

string topic = "<eventhub-name>";

using var consumer = new ConsumerBuilder<Ignore, string>(config).Build();

consumer.Subscribe(topic);

Console.WriteLine("Listening for messages...");

try
{
    while (true)
    {
        var cr = consumer.Consume();
        Console.WriteLine($"Received message: {cr.Message.Value} at {cr.TopicPartitionOffset}");
    }
}
catch (OperationCanceledException)
{
    consumer.Close();
}
```

---

## ⚠️ Important Notes

* Kafka protocol access uses **port 9093 over TLS**.
* SASL/PLAIN mechanism is required; the username must be **`$ConnectionString`**, and the password is your **connection string**.
* You must **enable Kafka protocol** on your Event Hub namespace (this is on by default).

---

## 🧠 Concepts Recap

| Term           | Kafka Equivalent     | Azure Event Hub Term     |
| -------------- | -------------------- | ------------------------ |
| Topic          | Kafka topic          | Event Hub                |
| Consumer Group | Kafka consumer group | Event Hub consumer group |
| Broker         | Kafka broker         | Event Hub Namespace      |

---

## 📚 Useful Links

* [[Event Hub Kafka Overview](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-for-kafka-ecosystem-overview)](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-for-kafka-ecosystem-overview)
* [[Confluent.Kafka NuGet Package](https://www.nuget.org/packages/Confluent.Kafka)](https://www.nuget.org/packages/Confluent.Kafka)
* [[Azure Event Hubs Documentation](https://learn.microsoft.com/en-us/azure/event-hubs/)](https://learn.microsoft.com/en-us/azure/event-hubs/)

```

---

✅ Save this as `azure-event-hub-kafka-dotnet.md` in your GitHub repository.

Let me know if you want a **Kafka + Event Hub Docker testing setup**, or to integrate this into **GitHub Pages with a sidebar navigation**.
```