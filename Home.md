# Introduction
MinimalAzureServiceBus is a .NET library designed to simplify integration with Azure Service Bus in .NET applications. It offers a streamlined approach to register Azure Service Bus workers for processing queues and topics, alongside configuring error handling and retries.

## Getting Started
### Installation
To begin using MinimalAzureServiceBus, you must first install the NuGet package in your project:

```bash
Install-Package MinimalAzureServiceBus
```

Or via the .NET CLI:

```bash
dotnet add package MinimalAzureServiceBus
```

### Configuration
MinimalAzureServiceBus is designed to integrate seamlessly with the Microsoft.Extensions.DependencyInjection. To register the Azure Service Bus worker in your application, call RegisterAzureServiceBusWorker on your IServiceCollection:

```c#
public void ConfigureServices(IServiceCollection services)
{
    string serviceBusConnectionString = "<YourServiceBusConnectionString>";
    string appName = "<YourAppName>";

    services.RegisterAzureServiceBusWorker(serviceBusConnectionString, appName);
}
```

This method performs the necessary setup for your Azure Service Bus integration, including registering the worker as a hosted service and setting up dependency injection for message sending capabilities.

## AzureServiceBusWorkerRegistration
`AzureServiceBusWorkerRegistration` is the central class in `MinimalAzureServiceBu`s. It is used to configure message processing for queues and topics, as well as error handling strategies. Calling `RegisterAzureServiceBusWorker` will return an instance of `AzureServiceBusWorkerRegistration` that will allow you to register handlers for topics and queues

### Registering Handlers
To register a handler for a specific queue or topic, use the ProcessQueue or SubscribeTopic methods respectively:

```c#
public void ConfigureAzureServiceBusWorker(AzureServiceBusWorkerRegistration registration)
{
    registration
        .ProcessQueue("myQueueName", async (MessageToProcess message) => {
            // Your message processing logic for the queue
        })
        .SubscribeTopic("myTopicName", async (MessageToProcess message) => {
            // Your message processing logic for the topic
        });
}
```

Handlers are delegates that you define to process incoming messages. Their signature can be any set of parameters and `MinimalAzureServiceBus` will attempt to resolve all parameters via DI. If all params are resolved through DI then it will be invoked, if one type is unresolved then that type will be used to deserialize the body. If more than one is unresolved an exception will be thrown.

### Handling Messages with Delegate Results

In MinimalAzureServiceBus, message processing delegates have the option to just be a void method or a simple async method. If however there is a desire for a little more control, you have the option of returning one of four distinct result types to indicate the outcome of message processing. These result types enable fine-grained control over message handling and error management. Here's an overview of each result type and its use case:

#### Result Types

- **SuccessResult**: Indicates that the message was processed successfully.
- **RetryableFailureResult**: Indicates a temporary failure that suggests the message processing can be retried.
- **CompleteFailureResult**: Represents a non-recoverable failure, suggesting that retrying won't succeed.
- **DeferredResult**: Indicates that the message processing is postponed to a later time or condition.

#### Use Cases and Delegate Examples

##### SuccessResult

Use this result when your message processing completes successfully without any issues.

```csharp
public async Task<MessageProcessingResult> ProcessOrderMessage(ISimpleService service)
{
    // Message processing logic here
    // ...

    return new SuccessResult("Order processed successfully.");
}

##### RetryableFailureResult
Use this result for transient issues like network failures or temporary resource unavailability, where a retry could potentially succeed.

```c#
public async Task<MessageProcessingResult> ProcessPaymentMessage(ISimpleService service)
{
    try
    {
        // Attempt to process payment
        // ...
    }
    catch (NetworkException)
    {
        return new RetryableFailureResult("Network error, retry recommended.");
    }

    return new SuccessResult("Payment processed successfully.");
}

```

##### CompleteFailureResult
This result is used when processing fails due to reasons that won't change with retries, such as invalid message format, missing or incomplete data or specific conditions that prevent the message from processing.

```c#
public async Task<MessageProcessingResult> ValidateMessage(ISimpleService service)
{
    if (!IsValidMessage(args.Message))
    {
        return new CompleteFailureResult("Invalid message format.");
    }
    return new SuccessResult("Message is valid.");
}
```

##### DeferredResult
Use this result when processing cannot proceed immediately due to unmet conditions or dependencies.

```c#
public async Task<MessageProcessingResult> ProcessTimeSensitiveMessage(ISimpleService service)
{
    if (!IsBusinessHour())
    {
        return new DeferredResult("Processing deferred to business hours.");
    }
 
   return new SuccessResult("Message processed during business hours.");
}
```

By leveraging these result types, you gain granular control over how your system reacts to different outcomes of message processing, improving the robustness and reliability of your Azure Service Bus integration.

### Error Handling
MinimalAzureServiceBus provides flexible error handling configurations through the EnableErrorHandling method. You can specify an error queue name, and configure whether unhandled exceptions should be sent to this error queue:

```c#
registration.EnableErrorHandling(config => {
    config.ErrorQueueName = "myErrorQueue";
    config.SendUnhandledExceptionsToErrorQueue = true;
});
```
Alternatively, you can pass an ErrorHandlingConfiguration instance directly or use a string to set the error queue name:
```c#
registration.EnableErrorHandling(new ErrorHandlingConfiguration {
    ErrorQueueName = "myErrorQueue",
    SendUnhandledExceptionsToErrorQueue = true
});

// Or simply set the error queue name with a default configuration
registration.EnableErrorHandling("myErrorQueue");
```

The default error queue name is constructed using the application name, formatted as {appName}-error.

The purpose of the error queue is to store failing messages with real context and data to empower you resolve your issues in a timely manner. When the exceptions or issues occur details such as stack trace and error details are sent along, 