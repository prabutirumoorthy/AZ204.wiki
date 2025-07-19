<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a clean and complete <strong>Azure event grid</strong> that explains <strong>custom apps and custom events</strong> in <strong>Azure Event Grid</strong>. You can copy this and save it as <code inline="">azure-event-grid-custom-apps.md</code> in your GitHub documentation or GitHub Pages.</p>
<hr>
<pre><code class="language-markdown"># 📘 Azure Event Grid: Custom Apps and Custom Events

Azure Event Grid enables you to build **event-driven applications** by connecting event sources (publishers) to event handlers (subscribers). With **custom apps**, you can publish your own events to **custom topics** and trigger downstream services in real-time.

---

## 🧠 What Are Custom Apps in Event Grid?

A **custom app** is any application (e.g., web API, mobile app, backend service) that wants to **publish its own events** to Azure Event Grid.

These events can represent anything important to your system:
- User sign-ups
- Payment processing
- Alerts
- IoT telemetry
- Anything business-specific

You send these custom events to a **custom topic** created in Azure.

---

## 🔧 Key Components

| Component       | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| **Custom App**  | Your application (mobile, web, backend) that generates and publishes events |
| **Custom Topic**| A user-defined endpoint in Event Grid that receives custom events           |
| **Subscriber**  | The service that reacts to the event (e.g., Azure Function, Webhook)        |
| **Custom Event**| Your app’s event data following the Event Grid schema                       |

---

## ✅ Why Use Custom Events?

- Enable **real-time processing** across microservices.
- **Decouple** publishers and subscribers.
- Implement **serverless automation** using Azure Functions or Logic Apps.
- Create an **audit trail** or trigger workflows on business-specific actions.

---

## 🧪 Example Use Case

| Event Source (Publisher) | Event | Subscriber |
|--------------------------|-------|------------|
| Web App                  | `app.user.created` | Azure Function sends welcome email |
| Mobile App               | `app.alert.raised` | Webhook to a monitoring system     |
| E-Commerce System        | `order.placed`     | Logic App updates warehouse system|

---

## 📤 Sample Custom Event (JSON)

```json
[
  {
    "id": "1",
    "eventType": "app.user.created",
    "subject": "users/1234",
    "eventTime": "2025-07-19T10:00:00Z",
    "data": {
      "userId": "1234",
      "email": "user@example.com"
    },
    "dataVersion": "1.0"
  }
]
</code></pre>
<hr>
<h2>🛠 Step-by-Step: Create and Publish Custom Events</h2>
<h3>🔹 1. Create a Custom Topic</h3>
<pre><code class="language-bash">az eventgrid topic create \
  --name my-custom-topic \
  --resource-group my-rg \
  --location eastus
</code></pre>
<h3>🔹 2. Get Endpoint and Key</h3>
<pre><code class="language-bash">az eventgrid topic show \
  --name my-custom-topic \
  --resource-group my-rg \
  --query endpoint

az eventgrid topic key list \
  --name my-custom-topic \
  --resource-group my-rg \
  --query key1
</code></pre>
<h3>🔹 3. Publish Event from Your App (C# Example)</h3>
<pre><code class="language-csharp">using System.Net.Http;
using System.Text;
using System.Text.Json;

var httpClient = new HttpClient();
httpClient.DefaultRequestHeaders.Add("aeg-sas-key", "&lt;your-topic-key&gt;");

var events = new[]
{
    new
    {
        id = Guid.NewGuid().ToString(),
        eventType = "app.user.created",
        subject = "users/signup",
        eventTime = DateTime.UtcNow,
        data = new { userId = "123", email = "user@example.com" },
        dataVersion = "1.0"
    }
};

string json = JsonSerializer.Serialize(events);
var content = new StringContent(json, Encoding.UTF8, "application/json");

var response = await httpClient.PostAsync("&lt;your-topic-endpoint&gt;", content);
Console.WriteLine($"Posted with status: {response.StatusCode}");
</code></pre>
<hr>
<h2>⚡ Subscribe to Custom Events</h2>
<h3>Example: Azure Function Subscriber</h3>
<pre><code class="language-csharp">[FunctionName("UserSignupHandler")]
public static void Run(
    [EventGridTrigger] EventGridEvent eventGridEvent,
    ILogger log)
{
    log.LogInformation($"Event Type: {eventGridEvent.EventType}");

    if (eventGridEvent.EventType == "app.user.created")
    {
        var data = JsonSerializer.Deserialize&lt;UserData&gt;(eventGridEvent.Data.ToString());
        log.LogInformation($"New user: {data.Email}");
    }
}

public class UserData
{
    public string UserId { get; set; }
    public string Email { get; set; }
}
</code></pre>
<p>You can also use:</p>
<ul>
<li>
<p>Logic Apps</p>
</li>
<li>
<p>Webhooks</p>
</li>
<li>
<p>Azure Event Hubs</p>
</li>
<li>
<p>Service Bus</p>
</li>
</ul>
<hr>
<h2>🔐 Security Considerations</h2>
<ul>
<li>
<p>Use the <code inline="">aeg-sas-key</code> header for authentication when posting to Event Grid.</p>
</li>
<li>
<p>Rotate keys regularly.</p>
</li>
<li>
<p>For production, consider <strong>Azure AD-based authentication</strong> for higher security.</p>
</li>
</ul>
<hr>
<h2>📚 Useful Resources</h2>
<ul>
<li>
<p>📘 <a href="https://learn.microsoft.com/en-us/azure/event-grid/overview">Event Grid Overview</a></p>
</li>
<li>
<p>📘 <a href="https://learn.microsoft.com/en-us/azure/event-grid/custom-topics">Custom Topics</a></p>
</li>
<li>
<p>📘 <a href="https://learn.microsoft.com/en-us/azure/event-grid/event-schema">Event Schema</a></p>
</li>
<li>
<p>📘 <a href="https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid">EventGridTrigger in Azure Functions</a></p>
</li>
</ul>
<hr>
<h2>✅ Summary</h2>

Feature | Description
-- | --
Custom App | Your application that creates and publishes events
Custom Topic | Azure resource to receive your events
Subscriber | Function, Logic App, or Webhook that processes the event
Benefit | Real-time, loosely coupled, serverless event-driven system


<pre><code>
---

✅ You can now copy this into a file called `azure-event-grid-custom-apps.md` and publish it to your GitHub Pages, documentation folder, or readme.

Let me know if you want this extended into a working GitHub sample project with Function App + Custom Topic!
</code></pre></body></html><!--EndFragment-->
</body>
</html>Here’s a clean and complete **GitHub Markdown file** that explains **custom apps and custom events** in **Azure Event Grid**. You can copy this and save it as `azure-event-grid-custom-apps.md` in your GitHub documentation or GitHub Pages.

---

````markdown
# 📘 Azure Event Grid: Custom Apps and Custom Events

Azure Event Grid enables you to build **event-driven applications** by connecting event sources (publishers) to event handlers (subscribers). With **custom apps**, you can publish your own events to **custom topics** and trigger downstream services in real-time.

---

## 🧠 What Are Custom Apps in Event Grid?

A **custom app** is any application (e.g., web API, mobile app, backend service) that wants to **publish its own events** to Azure Event Grid.

These events can represent anything important to your system:
- User sign-ups
- Payment processing
- Alerts
- IoT telemetry
- Anything business-specific

You send these custom events to a **custom topic** created in Azure.

---

## 🔧 Key Components

| Component       | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| **Custom App**  | Your application (mobile, web, backend) that generates and publishes events |
| **Custom Topic**| A user-defined endpoint in Event Grid that receives custom events           |
| **Subscriber**  | The service that reacts to the event (e.g., Azure Function, Webhook)        |
| **Custom Event**| Your app’s event data following the Event Grid schema                       |

---

## ✅ Why Use Custom Events?

- Enable **real-time processing** across microservices.
- **Decouple** publishers and subscribers.
- Implement **serverless automation** using Azure Functions or Logic Apps.
- Create an **audit trail** or trigger workflows on business-specific actions.

---

## 🧪 Example Use Case

| Event Source (Publisher) | Event | Subscriber |
|--------------------------|-------|------------|
| Web App                  | `app.user.created` | Azure Function sends welcome email |
| Mobile App               | `app.alert.raised` | Webhook to a monitoring system     |
| E-Commerce System        | `order.placed`     | Logic App updates warehouse system|

---

## 📤 Sample Custom Event (JSON)

```json
[
  {
    "id": "1",
    "eventType": "app.user.created",
    "subject": "users/1234",
    "eventTime": "2025-07-19T10:00:00Z",
    "data": {
      "userId": "1234",
      "email": "user@example.com"
    },
    "dataVersion": "1.0"
  }
]
````

---

## 🛠 Step-by-Step: Create and Publish Custom Events

### 🔹 1. Create a Custom Topic

```bash
az eventgrid topic create \
  --name my-custom-topic \
  --resource-group my-rg \
  --location eastus
```

### 🔹 2. Get Endpoint and Key

```bash
az eventgrid topic show \
  --name my-custom-topic \
  --resource-group my-rg \
  --query endpoint

az eventgrid topic key list \
  --name my-custom-topic \
  --resource-group my-rg \
  --query key1
```

### 🔹 3. Publish Event from Your App (C# Example)

```csharp
using System.Net.Http;
using System.Text;
using System.Text.Json;

var httpClient = new HttpClient();
httpClient.DefaultRequestHeaders.Add("aeg-sas-key", "<your-topic-key>");

var events = new[]
{
    new
    {
        id = Guid.NewGuid().ToString(),
        eventType = "app.user.created",
        subject = "users/signup",
        eventTime = DateTime.UtcNow,
        data = new { userId = "123", email = "user@example.com" },
        dataVersion = "1.0"
    }
};

string json = JsonSerializer.Serialize(events);
var content = new StringContent(json, Encoding.UTF8, "application/json");

var response = await httpClient.PostAsync("<your-topic-endpoint>", content);
Console.WriteLine($"Posted with status: {response.StatusCode}");
```

---

## ⚡ Subscribe to Custom Events

### Example: Azure Function Subscriber

```csharp
[FunctionName("UserSignupHandler")]
public static void Run(
    [EventGridTrigger] EventGridEvent eventGridEvent,
    ILogger log)
{
    log.LogInformation($"Event Type: {eventGridEvent.EventType}");

    if (eventGridEvent.EventType == "app.user.created")
    {
        var data = JsonSerializer.Deserialize<UserData>(eventGridEvent.Data.ToString());
        log.LogInformation($"New user: {data.Email}");
    }
}

public class UserData
{
    public string UserId { get; set; }
    public string Email { get; set; }
}
```

You can also use:

* Logic Apps
* Webhooks
* Azure Event Hubs
* Service Bus

---

## 🔐 Security Considerations

* Use the `aeg-sas-key` header for authentication when posting to Event Grid.
* Rotate keys regularly.
* For production, consider **Azure AD-based authentication** for higher security.

---

## 📚 Useful Resources

* 📘 [[Event Grid Overview](https://learn.microsoft.com/en-us/azure/event-grid/overview)](https://learn.microsoft.com/en-us/azure/event-grid/overview)
* 📘 [[Custom Topics](https://learn.microsoft.com/en-us/azure/event-grid/custom-topics)](https://learn.microsoft.com/en-us/azure/event-grid/custom-topics)
* 📘 [[Event Schema](https://learn.microsoft.com/en-us/azure/event-grid/event-schema)](https://learn.microsoft.com/en-us/azure/event-grid/event-schema)
* 📘 [[EventGridTrigger in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid)

---

## ✅ Summary

| Feature      | Description                                                |
| ------------ | ---------------------------------------------------------- |
| Custom App   | Your application that creates and publishes events         |
| Custom Topic | Azure resource to receive your events                      |
| Subscriber   | Function, Logic App, or Webhook that processes the event   |
| Benefit      | Real-time, loosely coupled, serverless event-driven system |

```

---

✅ You can now copy this into a file called `azure-event-grid-custom-apps.md` and publish it to your GitHub Pages, documentation folder, or readme.

Let me know if you want this extended into a working GitHub sample project with Function App + Custom Topic!
```