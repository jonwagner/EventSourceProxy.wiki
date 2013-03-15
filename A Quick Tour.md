# A Quick Tour #

## Creating a Logging Interface ##

Here is ESP implementing a logging interface for you automatically. All calls to the interface are logged to ETW, including parameters:

	public interface ILog
	{
		void SomethingIsStarting(string message);
		void SomethingIsFinishing(string message);
	}

	// yeah, this is it
	var log = EventSourceImplementer.GetEventSourceAs<ILog>();

	log.SomethingIsStarting("hello");
	log.SomethingIsFinishing("goodbye");

## Implementing an EventSource ##

In .NET 4.5, you could also derive a class from EventSource and implement calls to WriteEvent yourself. But this is boilerplate code that is error prone. Just let ESP do it for you by declaring your class as `abstract`. ESP will automatically implement any abstract methods.

	public abstract MyEventSource : EventSource
	{
		public abstract void SomethingIsStarting(string message);
		public abstract void SomethingIsFinishing(string message);
	}

	// ESP does the rest
	var log = EventSourceImplementer.GetEventSourceAs<MyEventSource>();

You can also add `Event` and `EventSource` attributes to your class and ESP will honor them.

## Instrumenting an Existing Interface ##

You probably have a few interfaces designed into your existing code to provide boundaries between parts of your system. This is a great place to add tracing, but why write any code to do that? Let ESP do it for you! ESP can take any interface and create a proxy for it, with the calls being automatically logged to an ETW source.

Here is ESP wrapping an existing interface for tracing:

	public interface ICalculator
	{
		void Clear();
		int Add(int x, int y);
		int Multiply(int x, int y);
	}

	public class Calculator : ICalculator
	{
		// blah blah
	}

	Calculator calculator = new Calculator();

	// again, that's it
	ICalculator proxy = TracingProxy.Create<ICalculator>(calculator);

	// all calls are automatically logged when the ETW source is enabled
	int total = proxy.Add(1, 2);