<a name="toc"></a>
* [Getting ParSeq](#getting-parseq)
* [Key Concepts](#key-concepts)
* [Creating an Engine](#creating-an-engine)
    * [A Note about Rejection Policies](#note-about-rejection-policies)
* [Creating and Running Tasks](#creating-and-running-tasks)
    * [Creating Callable Tasks](#creating-callable-tasks)
    * [Creating Asynchronous Tasks](#creating-asynchronous-tasks)
    * [Task Composition](#task-composition)
* [Handling Errors](#handling-errors)
* [Using Timeouts](#using-timeouts)
* [Tracing](#tracing)

---

<a name="getting-parseq"></a>
## [Getting ParSeq](#toc)

See [[Getting ParSeq]] for instructions on how to integrate ParSeq with your project or to get the latest ParSeq binaries.

<a name="key-concepts"></a>
## [Key Concepts](#toc)

Before getting into the details of using ParSeq it is worth describing a few terms that will be used frequently.

A **[Promise](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/Promise.html)** is like a fully asynchronous Java Future. In Java, user code must call `future.get()` to wait for a Future to complete, which blocks the calling thread. A Promise provides a mechanism for adding a listener that will be notified when the Promise completes ([[promise.addListener|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/Promise.html#addListener(com.linkedin.parseq.promise.PromiseListener)]]).

A **[Task](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Task.html)** is a basic unit of work in the ParSeq system - it is similar to a Java Callable, but its result can be set asynchronously after the Task has returned from its run method. Tasks can be executed by an Engine (see below) or a Context (see below); they are not executed by the user directly.

An **[Engine](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Engine.html)** is used to run tasks. Each Task has a **[Context](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Context.html)** which can be used to run sub-tasks.

ParSeq is designed to make it easy to compose Tasks. A couple of common composition strategies are **[[par|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Tasks.html#par(java.lang.Iterable)]]**, which runs a list of tasks in parallel, and **[[seq|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Tasks.html#seq(java.lang.Iterable)]]**, which runs a list of tasks sequentially.

<a name="creating-an-engine"></a>
## [Creating an Engine](#toc)

The [Engine](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Engine.html) is used to run tasks in the ParSeq framework. To construct an instance, use:

```java
import com.linkedin.parseq.Engine;
import com.linkedin.parseq.EngineBuilder;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;

// ...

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
engine.awaitTermination(1, TimeUnit.SECONDS);
taskScheduler.shutdown();
timerScheduler.shutdown();
```

This will initiate shutdown (no new tasks can be executed, but old tasks are allowed to finish) and waits for the engine to quiesce within 1 second. This also shuts down the executors that are used by ParSeq. ParSeq does not manage the lifecycle for these executors.

<a name="note-about-rejection-policies"></a>
### [A Note About Rejection Policies](#toc)

We do not recommend using the `CallerRunsPolicy` or the `AbortPolicy` with the underlying ParSeq task executor. The former may tie up unrelated threads (e.g. IO worker threads) in the execution of ParSeq tasks. The latter, as of v1.3.7, will cause a plan to be aborted if it cannot be rescheduled due to a `RejectedExecutionException`.

Instead we recommend using standard strategies for managing overload: back-pressure, load shedding, or degraded responses. In addition, the time spent on a plan can be bounded using a timeout task.

<a name="creating-and-running-tasks"></a>
## [Creating and Running Tasks](#toc)

Depending on the behavior needed, there are different ways to create Tasks in ParSeq:

1. If your task involves computation, such as a non-blocking transform, [create a Callable task](#creating-callable-tasks).

2. Otherwise you will want to [create an asynchronous task](#creating-asynchronous-tasks).

Once you've created a Task, you can run it by submitting it to the Engine:

```java
engine.run(task);
```

<a name="creating-callable-tasks"></a>
### [Creating Callable Tasks](#toc)

A Callable task can be used to do simple non-blocking computations and transforms. Here's a trivial example of a Callable task that returns the length of an input string.

```java
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;

import java.util.concurrent.Callable;

// ...

class GetLengthTask implements Callable<Integer>
{
  private final String _string;
  
  public GetLengthTask(String string) {
    _string = string;
  }
  
  @Override
  public Integer call() throws Exception {
    return _string.length();
  }
}

final Task<Integer> task = Tasks.callable("length of 'test str'", new GetLength("test str"));
```

Typically Callable tasks are used to transform the results of other tasks. See the [Composing Tasks](#composing-tasks) section below for more details about how to do this.

<a name="creating-asynchronous-tasks"></a>
### [Creating Asynchronous Tasks](#toc)

ParSeq's [[BaseTask|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/BaseTask.html]] can be extended to integrate with asynchronous library code and to provide custom task composition. In this section we show an example of integrating with [Async Http Client](https://github.com/AsyncHttpClient/async-http-client). The same ideas can be applied to other asynchronous libraries and frameworks.

To integrate the library into ParSeq, we'll create a new `HttpRequestTask` as follows:

```java
import com.linkedin.parseq.BaseTask;
import com.linkedin.parseq.Context;
import com.linkedin.parseq.promise.Promise;
import com.linkedin.parseq.promise.Promises;
import com.linkedin.parseq.promise.SettablePromise;

import com.ning.http.client.AsyncCompletionHandler;
import com.ning.http.client.AsyncHttpClient;
import com.ning.http.client.Request;
import com.ning.http.client.Response;

// ...

class HttpRequestTask extends BaseTask<Response>
{
  private final Request _request;

  public HttpRequestTask(Request request) {
    super("Http request: " + request);
    _request = request;
  }

  @Override
  protected Promise<Response> run(final Context context) throws Exception {
    // Create a settable promise. We'll use this to signal completion of this
    // task once the response is received from the HTTP client.
    final SettablePromise<Response> promise = Promises.settable();

    // Send the request and register a callback with the client that will
    // set the response on our promise.
    HTTP_CLIENT.prepareRequest(_request).execute(new AsyncCompletionHandler<Response>() {
      @Override
      public Response onCompleted(final Response response) throws Exception {
        // At this point the HTTP client has given us the HTTP response
        // asynchronously. We set the response value on our promise to indicate
        // that the task is complete.
        promise.done(response);
        return response;
      }

      @Override
      public void onThrowable(final Throwable t)
      {
        // If there was an error then we should set it on the promise.
        promise.fail(t);
      }
    });

    // Return the promise to the ParSeq framework. It may or may not be
    // resolved by the time we return this promise.
    return promise;
  }
}
```

The key ideas in the snippet above are:

1. Create a [[SettablePromise|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/SettablePromise.html]] that will eventually get the result for the http request task.

2. Issue a request via HTTP_CLIENT (this is an `AsyncHttpClient` instance) and add a listener for completion of the asynchronous operation.

3. In the listener set the value on our settable promise.

4. Return our settable promise.

<a name="task-composition"></a>
### [Task Composition](#toc)

Many tasks are composed of other tasks that are run sequentially or in parallel. ParSeq makes it easy to sequence tasks using `seq` and to parallelize tasks using `par`.

Suppose we only need the HTTP content type for an HTTP URL. We can get the content type with the following code:

```java
import com.linkedin.parseq.BaseTask;
import com.linkedin.parseq.Context;
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;
import com.linkedin.parseq.promise.Promise;

import com.ning.http.client.Request;
import com.ning.http.client.RequestBuilder;
import com.ning.http.client.Response;

// ...

public static Task<String> getContentType(final String url) {
  return new BaseTask<String>("Get content type: " + url)
  {
    @Override
    protected Promise<String> run(final Context context) throws Exception {
      // We only need to make a HEAD request to get the Content-Type header.
      final Request request = new RequestBuilder()
          .setUrl(url)
          .setMethod("HEAD")
          .build();

      // Create a task to make the HTTP request
      final Task<Response> httpResponse = new HttpRequestTask(request);

      // Create a task to extract the Content-Type header from the response
      final Task<String> contentType = Tasks.callable("Extract content type: " + url, new Callable<String>() {
        @Override
        public String call() throws Exception {
          return httpResponse.get().getContentType();
        }
      });

      // Sequence the tasks
      final Task<String> plan = Tasks.seq(httpResponse, contentType);
      context.run(plan);

      return plan;
    }
  };
}
```

In this example we first build a HEAD request for the specified URL (`httpResponse` in the code above). We build a separate task for getting the content type from the http response. Finally we sequence these tasks using `Tasks.seq`, run them, and return them as the result of the composite task.

When we run the above task to get the content-type for google we get a waterfall graph that looks like the following:

[[images/users-guide-seq-example.png]]

Suppose we want to get the content type for a few different pages in parallel. We can do that pretty easily using our existing `getContentType(String)` method with `Tasks.par`:

```java
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;

// ...

final Task<String> googleContentType = getContentType("http://www.google.com");
final Task<String> bingContentType = getContentType("http://www.bing.com");
final Task<String> yahooContentType = getContentType("http://www.yahoo.com");
final Task<List<String>> fetchContentTypes = Tasks.par(googleContentType, bingContentType, yahooContentType);
```

`Tasks.par` creates a new task that will run the `googleContentType`, `bingContentType`, and `yahooContentType` tasks in parallel. 

When fetching these pages in parallel we get a waterfall graph that looks like the following:

[[images/users-guide-par-example.png]]

<a name="handling-errors"></a>
## [Handling Errors](#toc)

If a Task throws an exception in it's run method or if it returns a Promise with an error it will be marked as failed. Calls to `task.get()` for a failed task will cause the task's exception to be rethrown (in a [PromiseException](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/PromiseException.html)). This default behavior causes errors to propagate up through chains of tasks where there are dependencies from one task to another failed task.

Sometimes degraded behavior is a better choice than simply propagating an exception. In those cases, there are two options for tasks that could depend on a task that has failed:

1. Use `[[Promise.isFailed|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/Promise.html#isFailed()]]` to check for an error and perform some different behavior.
2. Use `[[Promise.getErrorOrDefault|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/promise/Promise.html#getOrDefault(P)]]` to automatically use a default value. This is only reasonable if the default value is inexpensive to create or can be reused for multiple failures.

Let's add another url to fetch - one that does not exist and will yield a `ConnectException`:

```java
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;

// ...

final Task<String> googleContentType = getContentType("http://www.google.com");
final Task<String> bingContentType = getContentType("http://www.bing.com");
final Task<String> yahooContentType = getContentType("http://www.yahoo.com");
final Task<String> noPageContentType = getContentType("http://invalid-http-url");
final Task<List<String>> fetchContentTypes = Tasks.par(googleContentType,
                                                       bingContentType,
                                                       yahooContentType,
                                                       noPageContentType);
```

As is, the `ConnectException` will propagate from the noPageContentType task to the fetchContentTypes task. Code that tries to get the result from fetchContentTypes will instead get an exception.

Suppose we want to get as many content types as possible and ignore the rest.

One approach would be to mark the content type for failed requests as `null`. We could do that by changing the contentType task in getContentType. Recall the our contentType task looks like:

```java
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;

// ...

// Create a task to extract the Content-Type header from the response
final Task<String> contentType = Tasks.callable("Extract content type: " + url, new Callable<String>() {
  @Override
  public String call() throws Exception {
    return httpResponse.get().getContentType();
  }
});
```

Instead we could check for an error and set our response to null:

```java
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;

// ...

// Create a task to extract the Content-Type header from the response
final Task<String> contentType = Tasks.callable("Extract content type: " + url, new Callable<String>() {
  @Override
  public String call() throws Exception {
    if (httpResponse.isFailed()) {
      return null;
    }
    return httpResponse.get().getContentType();
  }
});
```

Notice that we didn't have to change anything in the HTTP request task. What if someone else wrote the getContentType task and we still want to all of the successfully retrieved content types? We can change our fetchContentTypes tasks slightly to return `ParTask<String>` instead of `Task<List<String>>`:

```java
import com.linkedin.parseq.ParTask;
import com.linkedin.parseq.Tasks;

// ...

final ParTask<String> fetchContentTypes = Tasks.par(googleContentType,
                                                    bingContentType,
                                                    yahooContentType,
                                                    noPageContentType);
```

With `[[ParTask|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/ParTask.html]]` we can check to see if the task failed and if it did we can get the results from the parallelized tasks directly or we can get the list of successful responses:

```java
import com.linkedin.parseq.Task;

// ...

// This is the list of all content types we successfully retrieved
final List<String> successful = fetchContentTypes.getSuccessful();

// This is the list of all tasks that were embedded in the par task. We can
// iterate over the list and extract successful responses.
final List<Task<String>> tasks = fetchContentTypes.getTasks();
```

Of course, if we composed the fetchContentTypes, we could also go back to the original tasks and get their values directly as well.

<a name="using-timeouts"></a>
## [Using Timeouts](#toc)

ParSeq comes with facilities for creating timeouts and dynamic timers. For example, suppose we're only willing to wait 200 milliseconds for a response from each of the pages we're fetching. We can easily add a timeout to our HttpRequestTask:

```java
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;

// ...

// Create a timeout task and start the timer
final Task<Void> timeoutTask = Tasks.action("timeout", new Runnable()
{
  @Override
  public void run()
  {
    promise.fail(new TimeoutException());
  }
});
context.createTimer(200, TimeUnit.MILLISECONDS, timeoutTask);
```

First we create a new task that will set a `TimeoutException` on the promise returned from HttpRequestTask. If this task is invoked before a successful response is received then it will cause the task to fail. Next we schedule the timeout task to run 200 milliseconds later using the task's `[[Context|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Context.html]]`.

For reference, the entire class (including timeout) now looks like:

```java
import com.linkedin.parseq.BaseTask;
import com.linkedin.parseq.Context;
import com.linkedin.parseq.Task;
import com.linkedin.parseq.Tasks;
import com.linkedin.parseq.promise.Promise;
import com.linkedin.parseq.promise.Promises;
import com.linkedin.parseq.promise.SettablePromise;

import com.ning.http.client.AsyncCompletionHandler;
import com.ning.http.client.AsyncHttpClient;
import com.ning.http.client.Request;
import com.ning.http.client.Response;

// ...

public static class HttpRequestTask extends BaseTask<Response>
{
  private final Request _request;

  public HttpRequestTask(Request request) {
    super("Http request: " + request);
    _request = request;
  }

  @Override
  protected Promise<Response> run(final Context context) throws Exception {
    // Create a settable promise. We'll use this to signal completion of this
    // task once the response is received from the HTTP client.
    final SettablePromise<Response> promise = Promises.settable();

    // Send the request and register a callback with the client that will
    // set the response on our promise.
    HTTP_CLIENT.prepareRequest(_request).execute(new AsyncCompletionHandler<Response>() {
      @Override
      public Response onCompleted(final Response response) throws Exception {
        // At this point the HTTP client has given us the HTTP response
        // asynchronously. We set the response value on our promise to indicate
        // that the task is complete.
        promise.done(response);
        return response;
      }

      @Override
      public void onThrowable(final Throwable t)
      {
        // If there was an error then we should set it on the promise.
        promise.fail(t);
      }
    });

    // Create a timeout task and start the timer
    final Task<Void> timeoutTask = Tasks.action("timeout", new Runnable()
    {
      @Override
      public void run()
      {
        promise.fail(new TimeoutException());
      }
    });
    context.createTimer(200, TimeUnit.MILLISECONDS, timeoutTask);

    // Return the promise to the ParSeq framework. It may or may not be
    // resolved by the time we return this promise.
    return promise;
  }
}
```

ParSeq also provides a utility function, `[[Tasks.timeoutWithError(...)|http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/Tasks.html#timeoutWithError(long, java.util.concurrent.TimeUnit, com.linkedin.parseq.Task)]]`, which makes it easy to wrap an existing task with a timeout.

<a name="tracing"></a>
## [Tracing](#toc)

See [[Tracing]] for details about ParSeq's tracing and visualization features.