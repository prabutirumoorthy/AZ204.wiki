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