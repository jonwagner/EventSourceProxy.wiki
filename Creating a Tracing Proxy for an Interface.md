# Creating a Tracing Proxy for an Interface #

Since ESP can implement ANY interface as a logging interface, it opens up the possibility of automatically logging all calls to an interface. We can intercept all calls to an interface by wrapping it in a proxy.

Given an IMyInterface, we want:

* A TracingProxy implements IMyInterface
	* For each method,
		* Call the EventSource for IMyInterface
		* Call the original interface
		* Call the EventSource for IMyInterface with a _Completed notification
		* If an exeception occurs on the method, call a _Faulted notification

The TracingProxy class does all of this for you. Let's say that you have defined an ICalculator interface and a Calculator implementation:

	public interface ICalculator
	{
		int Add(int x, int y);
		int Multiply(int x, int y);
	}

	public class Calculator : ICalculator
	{
		public int Add(int x, int y) { return x + y; }
		public int Multiply(int x, int y) { return x * y; }
	}

We want to be able to wrap a Calculator in logging. It's easy:

	ICalculator original = new Calculator();
	ICalculator proxy = TracingProxy.Create<ICalculator>(original);

	Console.WriteLine(proxy.Multiply(2, 2));

Now all calls to the proxy are logged to ETW. This is a great way to instrument existing interfaces in your code without any additional work. We can listen to calculator calls with a few more lines of code:

	var log = EventSourceImplementer.GetEventSourceAs<ICalculator>();
	ConsoleEventListener listener = new ConsoleEventListener();
	listener.EnableEvents((EventSource)log, EventLevel.LogAlways, (EventKeywords)(-1));

Or, since we are using ETW, we can change the trace levels remotely or log to PerfMon!

You may ask why the call to TracingProxy.Create takes a type parameter. Many objects implement more than one interface or may have virtual methods that ESP could log. The type parameter forces you to explicitly choose which interface or aspect of the object that you want to proxy and trace. NOTE: Other interfaces are not logged, nor are calls directly to the object not through the proxy.

## TracingProxy and Inversion of Control ##

If your code is factored into different interfaces, and you are using an IoC container such as Unity or Ninject, you can use your aggregate root as a great place to instrument your interfaces. For example, in Ninject, you could add:

	Bind<ICalculator>().ToMethod(context => TracingProxy.Create<ICalculator>(new Calculator()));

And now whenever you need an ICalculator, you get a calculator with ETW logging.

## Exceptions ##

When a method throws an exception, a _Faulted event is generated. By default, it is at the Error level. You can change the level of exception events a few ways.

Attribute the class or method with the EventException attribute:

	public interface IBeerRepository
	{
		[EventException(Level.Warning)]
		void BeerAdded(Beer beer);
	}

Register a different EventAttributeProvider for the interface:

	// the first parameter is the start/completed level
	// the second parameter is the exception level
	EventSourceImplementer.RegisterProvider<IBeerRepository>(
		new EventAttributeProvider(EventLevel.Informational, EventLevel.Warning));

## Methods that Return Tasks ##

If your method returns a Task, ESP will defer the completed notification until the Task completes. That way the logger has the opportunity to log the results of the task. If the Task faults, ESP will log the exception from the Task.