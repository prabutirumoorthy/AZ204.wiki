<html>
<body>
<!--StartFragment--><html><head></head><body><p>Apologies for the confusion! Here's the <strong>correct Markdown format</strong> for GitHub. You can copy and paste it directly into a <code inline="">.md</code> file in your GitHub repository, and it will render correctly on GitHub Pages.</p>
<p>Below is the <strong>correctly formatted GitHub Markdown</strong>:</p>
<pre><code class="language-markdown"># 📘 Azure Event Hub with Apache Kafka - .NET Core Guide

This documentation demonstrates how to use **Azure Event Hub** as a **Kafka-compatible endpoint** using the **Confluent.Kafka** client in **.NET Core**.

Azure Event Hub supports the Kafka protocol, allowing you to integrate it with Kafka-based applications without running your own Kafka infrastructure.

---

## ✅ Prerequisites

- An **Azure Event Hub Namespace** with Kafka protocol **enabled** (default).
- An **Event Hub** (which acts like a Kafka topic).
- **SAS policy &amp; connection string** with send/receive permissions.
- Install NuGet package:

```bash
dotnet add package Confluent.Kafka
</code></pre>
<hr>
<h2>📥 Kafka Producer in .NET Core</h2>
<p>This sends messages to Azure Event Hub using Kafka protocol.</p>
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
<h2>📤 Kafka Consumer in .NET Core</h2>
<p>This receives messages from Azure Event Hub using Kafka protocol.</p>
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
<h2>📌 Important Notes</h2>
<ul>
<li>
<p>Kafka-compatible endpoint is accessed via port <strong>9093 (TLS)</strong>.</p>
</li>
<li>
<p>Username should be <strong><code inline="">$ConnectionString</code></strong>.</p>
</li>
<li>
<p>Password should be your <strong>Event Hub connection string</strong>.</p>
</li>
<li>
<p>Event Hub name = Kafka topic name.</p>
</li>
<li>
<p>Kafka support is enabled by default on <strong>Standard</strong> and <strong>Dedicated</strong> Event Hubs tiers.</p>
</li>
</ul>
<hr>
<h2>🧠 Key Concepts Comparison</h2>

Kafka Term | Azure Event Hub Equivalent
-- | --
Topic | Event Hub
Consumer Group | Consumer Group
Broker | Event Hubs Namespace


<hr>
<h2>🔗 Useful Links</h2>
<ul>
<li>
<p>📘 <a href="https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-for-kafka-ecosystem-overview">Event Hubs for Kafka Overview</a></p>
</li>
<li>
<p>📦 <a href="https://www.nuget.org/packages/Confluent.Kafka">Confluent.Kafka on NuGet</a></p>
</li>
<li>
<p>📚 <a href="https://learn.microsoft.com/en-us/azure/event-hubs/">Azure Event Hubs Documentation</a></p>
</li>
</ul>
<hr>
<h2>💡 Tip</h2>
<p>Use <strong>Event Hub with Kafka clients</strong> if:</p>
<ul>
<li>
<p>You want Kafka functionality without managing Kafka servers.</p>
</li>
<li>
<p>You are building a real-time event streaming platform with <strong>.NET</strong>, <strong>IoT</strong>, or <strong>log ingestion</strong> use cases.</p>
</li>
</ul>
<pre><code>
---

### How to Use This Markdown

1. Copy the content from above.
2. Create a new file in your GitHub repo, e.g., `azure-event-hub-kafka-dotnet.md`.
3. Paste the copied content into that file.
4. Commit and push to GitHub.

GitHub will automatically render this as a **well-formatted documentation page** with syntax highlighting for code blocks.

Let me know if you'd like any other adjustments or further help!
</code></pre></body></html><!--EndFragment-->
</body>
</html>Apologies for the confusion! Here's the **correct Markdown format** for GitHub. You can copy and paste it directly into a `.md` file in your GitHub repository, and it will render correctly on GitHub Pages.

Below is the **correctly formatted GitHub Markdown**:

````markdown
# 📘 Azure Event Hub with Apache Kafka - .NET Core Guide

This documentation demonstrates how to use **Azure Event Hub** as a **Kafka-compatible endpoint** using the **Confluent.Kafka** client in **.NET Core**.

Azure Event Hub supports the Kafka protocol, allowing you to integrate it with Kafka-based applications without running your own Kafka infrastructure.

---

## ✅ Prerequisites

- An **Azure Event Hub Namespace** with Kafka protocol **enabled** (default).
- An **Event Hub** (which acts like a Kafka topic).
- **SAS policy & connection string** with send/receive permissions.
- Install NuGet package:

```bash
dotnet add package Confluent.Kafka
````

---

## 📥 Kafka Producer in .NET Core

This sends messages to Azure Event Hub using Kafka protocol.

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

## 📤 Kafka Consumer in .NET Core

This receives messages from Azure Event Hub using Kafka protocol.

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

## 📌 Important Notes

* Kafka-compatible endpoint is accessed via port **9093 (TLS)**.
* Username should be **`$ConnectionString`**.
* Password should be your **Event Hub connection string**.
* Event Hub name = Kafka topic name.
* Kafka support is enabled by default on **Standard** and **Dedicated** Event Hubs tiers.

---

## 🧠 Key Concepts Comparison

| Kafka Term     | Azure Event Hub Equivalent |
| -------------- | -------------------------- |
| Topic          | Event Hub                  |
| Consumer Group | Consumer Group             |
| Broker         | Event Hubs Namespace       |

---

## 🔗 Useful Links

* 📘 [[Event Hubs for Kafka Overview](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-for-kafka-ecosystem-overview)](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-for-kafka-ecosystem-overview)
* 📦 [[Confluent.Kafka on NuGet](https://www.nuget.org/packages/Confluent.Kafka)](https://www.nuget.org/packages/Confluent.Kafka)
* 📚 [[Azure Event Hubs Documentation](https://learn.microsoft.com/en-us/azure/event-hubs/)](https://learn.microsoft.com/en-us/azure/event-hubs/)

---

## 💡 Tip

Use **Event Hub with Kafka clients** if:

* You want Kafka functionality without managing Kafka servers.
* You are building a real-time event streaming platform with **.NET**, **IoT**, or **log ingestion** use cases.

```

---

### How to Use This Markdown

1. Copy the content from above.
2. Create a new file in your GitHub repo, e.g., `azure-event-hub-kafka-dotnet.md`.
3. Paste the copied content into that file.
4. Commit and push to GitHub.

GitHub will automatically render this as a **well-formatted documentation page** with syntax highlighting for code blocks.

Let me know if you'd like any other adjustments or further help!
```