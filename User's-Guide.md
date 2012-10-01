
## Getting ParSeq

See [[Getting ParSeq]].

## Key Concepts

Before getting into the details of using ParSeq it is worth describing a few terms that will be used frequently.

A **[Promise](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/Promise.html)** is like a fully asynchronous Java Future. In Java, user code must call `future.get()` to wait for a Future to complete, which blocks the calling thread. A Promise provides a mechanism for adding a listener that will be notified when the Promise completes (`[[promise.addListener|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/Promise.html#addListener(com.linkedin.parseq.promise.PromiseListener)]]`).

A **[Task](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Task.html)** is a basic unit of work in the ParSeq system - it is similar to a Java Callable, but its result can be set asynchronously after the Task has returned from its run method. Tasks can be executed by an Engine (see below) or a Context (see below); they are not executed by the user directly.

An **[Engine](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Engine.html)** is used to run tasks. Each Task has a **[Context](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Context.html)** which can be used to run sub-tasks.

ParSeq is designed to make it easy to compose Tasks. A couple of common composition strategies are **[[par|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Tasks.html#par(java.lang.Iterable)]]**, which runs a list of tasks in parallel, and **[[seq|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Tasks.html#seq(java.lang.Iterable)]]**, which runs a list of tasks sequentially.

## Creating an Engine

The [Engine](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Engine.html) is used to run tasks in the ParSeq framework. To construct an instance, use:

```java
final int numCores = Runtime.getRuntime().availableProcessors();
final ExecutorService taskScheduler = Executors.newFixedThreadPool(numCores + 1);
final ScheduledExecutorService timerScheduler = Executors.newSingleThreadScheduledExecutor(); 

final Engine engine = new EngineBuilder()
        .setTaskExecutor(taskScheduler)
        .setTimerScheduler(timerScheduler)
        .build();
```

With these settings ParSeq will have `numCores + 1` threads available for executing tasks and `1` thread available for scheduling timers. These settings are reasonable place to start, but can be customized to particular use cases.

To stop the engine, use:

```java
engine.shutdown();
engine.awaitTermination(1, TimeUnit.SECOND);
```

This will initiate shutdown (no new tasks can be executed, but old tasks are allowed to finish) and waits for the engine to quiesce within 1 second.

## Creating and Running Tasks

Depending on the behavior needed, there are different ways to create Tasks in ParSeq:

1. If your task is a computation, such as a non-blocking transform, [create a Callable task](#creating-callable-tasks).

2. Other you will want to [create an asynchronous task](#creating-asynchronous-tasks) that extend [BaseTask](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/BaseTask.html), which is the root of all tasks in ParSeq.

Once you've created a Task, you can run it by submitting it to the Engine:

```java
engine.run(task);
```

<a name="creating-callable-tasks"></a>
### Creating Callable Tasks

A Callable task can be used to do simple non-blocking computations and transforms. Here's a trivial example of a Callable task that returns the length of an input string.

```java
class GetLength implements Callable<Integer>
{
  private final String _string;
  
  public GetLength(String string) {
    _string = string;
  }
  
  @Override
  public Integer call() throws Exception
  {
    return _string.length();
  }
};
final Task<Integer> task = Tasks.callable("length of 'test str'", new GetLength("test str"));
```

Typically Callable tasks are used to transform the results of other tasks. See the [Composing Tasks](#composing-tasks) section below for more details about how to do this.

<a name="creating-asynchronous-tasks"></a>
### Creating Asynchronous Tasks

ParSeq's [[BaseTask|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/BaseTask.html]] can be extended to integrate with asynchronous library code and to provide custom task composition.

Suppose you have an asynchronous HTTP library that you want to use from ParSeq. The API for this library looks something like:

```java
public interface HttpClient
{
  void request(HttpRequest request, Callback<HttpResponse> response);
}
```

`HttpRequest`, `HttpResponse`, and `Callback` are all classes from this HTTP client library (not ParSeq).

To integrate the library into ParSeq, we'll create a new `HttpClientTask` as follows:

```java
public class HttpClientTask extends BaseTask<HttpResponse>
{
  private final HttpClient _httpClient;
  private final HttpRequest _request;

  public HttpClientTask(HttpClient httpClient, HttpRequest request)
  {
    _httpClient = httpClient;
    _request = request;
  }

  @Override
  protected Promise<HttpResponse> run(final Context context) throws Exception
  {
    // Create a settable promise. We'll use this to tell ParSeq when the
    // HttpClient response has been received.
    final SettablePromise<HttpResponse> promise = Promises.settable();

    // Send the request with HttpClient and register a callback that we can
    // use to update our promise.
    _httpClient.request(_request, new Callback<HttpResponse>() {
      @Override
      public void onResponse(final HttpResponse httpResponse)
      {
        // At this point the HttpClient has given us the HTTP response
        // asynchronously. We set the response value on our promise to indicate
        // that the task is complete.
        promise.done(httpResponse);
      }
    });

    // Return the promise to the ParSeq framework. It may or may not be resolved
    // at this point.
    return promise;
  }
}
```

The key ideas in the snippet above are:

1. Create a [[SettablePromise|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/SettablePromise.html]] that will eventually get the result for the Task.

2. Make a request via the library and add a listener for completion of the asynchronous operation.

3. In the listener set the value on our settable promise.

4. Return our settable promise.

<a name="builtin-task-composition"></a>
### Built-in Task Composition

Many tasks are composed of other tasks that are run sequentially or in parallel. ParSeq makes it easy to sequence tasks using `seq` and to parallelize tasks using `par`.

Suppose you have an HTTP client that can retreive web pages asynchronously (see above for example API), but we only need the HTTP content type. We can get the content type with the following code:

```java
public class ContentTypeFetcher
{
  private final HttpClient _httpClient;

  public ContentTypeFetcher(final HttpClient httpClient)
  {
    _httpClient = httpClient;
  }

  public Task<String> getContentType(URL url)
  {
    // Create an HttpClient task to make a HEAD request for the url
    final Task<HttpResponse> head = new HttpClientTask(_httpClient, new HttpRequest(HttpRequest.HEAD, url));

    final Task<String> contentType = Tasks.callable("getContentType", new Callable<String>()
    {
      @Override
      public String call() throws Exception
      {
        // Get the Content-Type header from the HTTP response
        return head.get().getHeader("Content-Type");
      }
    });

    // seq tells ParSeq to run the head task first and then run the contentType
    // task. The result of the seq task is the value returned from the 
    // contentType task.
    return Tasks.seq(head, contentType);
  }
}
```

In this example `Tasks.seq` creates a new Task that will first run the `head` task and then run the `contentType` task. The result of a `seq` task is the result of the last task in the sequence.

TBD: `Tasks.par`

## Handling Errors

TBD

## Using Timeouts

TBD
