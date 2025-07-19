Here’s a complete  **Azure Event Grid**, including a **simple explanation**, **features**, **use cases**, and **C# code examples** with Azure Function.


---

````markdown
# 📘 Azure Event Grid Documentation

Azure Event Grid is a fully managed **event routing service** that enables **event-driven architecture** across Azure and external systems.

---

## 🧠 What is Azure Event Grid?

Event Grid **connects event publishers with event subscribers** using a **pub-sub model**.

- **Publishers**: Emit events (e.g., Blob Storage, Resource Manager, Custom apps)
- **Event Grid**: Routes and filters events
- **Subscribers**: Handle events (e.g., Azure Functions, Logic Apps, Webhooks)

Event Grid **pushes events**, so there is no need for polling.

---

## 🌟 Key Features

- 🔁 **Push-based delivery** (HTTP)
- ⚡ **Low-latency** (near real-time)
- 🎯 **Event filtering** (by subject or type)
- 🔄 **Retry logic and dead-lettering**
- 🔌 **Built-in integrations** with many Azure services
- 📈 **High throughput** and scalable
- 🌍 **Custom topics** for external systems

---

## ✅ Common Use Cases

| Scenario | Publisher | Subscriber |
|----------|-----------|------------|
| Trigger processing on file upload | Azure Blob Storage | Azure Function |
| Audit Azure resource changes | Azure Resource Manager | Event Hub or Logic App |
| Send email on user signup | Custom App | Webhook / Logic App |
| Resize images on upload | Storage | Function |
| Notify Teams/Slack on changes | Custom Topic | Webhook |
| Trigger CI/CD on GitHub push | Custom App | Azure Function |

---

## 🔔 Event Flow Example: Blob Upload Trigger

1. A file is uploaded to **Blob Storage**.
2. **Event Grid** receives a `BlobCreated` event.
3. Event is routed to an **Azure Function**.
4. The function processes the file (e.g., generates a thumbnail).

---

## 🧪 Sample Event JSON (Blob Created)

```json
[
  {
    "eventType": "Microsoft.Storage.BlobCreated",
    "topic": "/subscriptions/<sub-id>/resourceGroups/<rg>/providers/Microsoft.Storage/storageAccounts/<account>",
    "subject": "/blobServices/default/containers/images/blobs/photo.jpg",
    "eventTime": "2024-07-19T09:51:23.123456Z",
    "data": {
      "api": "PutBlob",
      "url": "https://<account>.blob.core.windows.net/images/photo.jpg"
    },
    "dataVersion": "",
    "metadataVersion": "1"
  }
]
````

---

## ⚡ Azure Function: Event Grid Trigger

### `function.json`

```json
{
  "bindings": [
    {
      "type": "eventGridTrigger",
      "name": "event",
      "direction": "in"
    }
  ]
}
```

### C# Code Example

```csharp
using Microsoft.Azure.WebJobs;
using Microsoft.Azure.WebJobs.Extensions.EventGrid;
using Microsoft.Extensions.Logging;
using Azure.Messaging.EventGrid;
using System.Text.Json;

public static class BlobCreatedFunction
{
    [FunctionName("BlobCreatedFunction")]
    public static void Run([EventGridTrigger] EventGridEvent eventGridEvent, ILogger log)
    {
        log.LogInformation($"Event Type: {eventGridEvent.EventType}");

        if (eventGridEvent.EventType == "Microsoft.Storage.BlobCreated")
        {
            var data = JsonDocument.Parse(eventGridEvent.Data.ToString()).RootElement;
            string url = data.GetProperty("url").GetString();
            log.LogInformation($"Blob Created at: {url}");
        }
    }
}
```

---

## 🧩 Supported Publishers

* Azure Blob Storage
* Azure Resource Manager
* Azure Media Services
* Azure Maps
* Azure IoT Hub (via routing)
* Custom apps (via custom topics)

---

## 🔗 Useful Links

* [[Azure Event Grid Overview](https://learn.microsoft.com/en-us/azure/event-grid/overview)](https://learn.microsoft.com/en-us/azure/event-grid/overview)
* [[Event Grid Triggers for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid)
* [[Supported Event Sources and Handlers](https://learn.microsoft.com/en-us/azure/event-grid/event-handlers)](https://learn.microsoft.com/en-us/azure/event-grid/event-handlers)

---

## 💡 Pro Tip

Use **Event Grid** when:

* You need **real-time notifications**.
* You want to **decouple components** using events.
* You’re integrating Azure services in a **serverless** or **microservices** architecture.

```



