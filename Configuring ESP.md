# Configuration of ESP #

There are two main ways to configure ESP: attributes and providers.

Attributes allow you to annotate your classes and interfaces with metadata that control how ESP and ETW generate the proxies and log the data. You can add the following attributes to your code:

* EventSourceImplementationAttribute
* EventAttributeProviderAttribute
* EventExceptionAttribute
* EventAttribute
* TraceContextProviderAttribute
* TraceContextAttribute
* TraceSerializationProviderAttribute
* TraceSerializationAttribute

You may prefer to seprate your logging configuration from your code. That's supported too. You can define and register providers to programmatically define the logging configuration:

* EventAttributeProvider - specifies the data for EventAttributes, such as IDs, Levels, and Messages.
* TraceContextProvider - specifies additional crosscutting data to log for an entire interface.
* TraceSerializationProvider - specifies how objects are serialized into the logging stream.

You can use the EventSourceImplementer.RegisterProvider method to register any of these providers. You can do all of the configuration in code, or perhaps a kind person may write some providers that let you read the configuration from a file (hint hint).