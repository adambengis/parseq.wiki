ParSeq provides a couple of mechanisms for observing the execution of tasks. We have a mechanism for capturing traces as JSON data and rendering them, and we have logging facilities.

# JSON Trace

## Getting a Task Trace

At any time (even mid-execution) it is possible to ask a Task for it's trace information, using the following interaction:

```Java
final Task<String> task = ...;
engine.run(task);
final Trace trace = task.getTrace();
```

The Trace object includes information about the task such as it's name, its value, when it was started and completed, and references to tasks that are related to the task. See the [Trace javadoc](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/trace/Trace.html) for details.

A handy way to get trace information only when the Tasks is finished involves the use of a PromiseListener:

```Java
task.addListener(new PromiseListener<Void>()
{
  @Override
  public void onResolved(final Promise<Void> promise)
  {
    final Trace trace = task.getTrace();
  }
});
```

## Saving the Trace as JSON

ParSeq can serialize a trace to JSON using the following code:

```java
new JsonTraceCodec().encode(trace, outputStream);
```

Here `outputStream` is any Java `OutputStream` implementation. This will produce an output that has the following basic structure:

```javascript
{
  "traces": [
    {
      "id": 5,
      "name": "printResults",
      "resultType": "SUCCESS",
      "hidden": false,
      "systemHidden": false,
      "startNanos": 1.3486979401871e+18,
      "endNanos": 1.3486979401876e+18
    },
    {
      "id": 0,
      "name": "seq",
      "resultType": "SUCCESS",
      "hidden": false,
      "systemHidden": true,
      "startNanos": 1.3486979400423e+18,
      "endNanos": 1.3486979401876e+18
    },
    ...
  ],
  "relationships": [
    {
      "relationship": "PARENT_OF",
      "from": 0,
      "to": 5
    },
    ...
  ]
}
```

## ParSeq Trace Tools

ParSeq has some tools for inspecting a trace. To use the tools, navigate to [`tools/tracevis`](https://github.com/linkedin/parseq/tree/master/tools/tracevis) in the source tree and follow the instructions in the README.

More instructions TBD.

# Logging

We have 3 types of loggers that log basic events as they occur:

1. Log events for root tasks
    * Set logger "com.linkedin.parseq.Engine:root" to DEBUG or TRACE.
    * A root task is a task that is given to an Engine with `engine.run(task)`.
    * This loggers helps to get a sense for how long plans take to run without generating large volumes of logs.
2. Log events for plan tasks
    * Set logger "com.linkedin.parseq.Engine:planClass=*XTask*" to DEBUG or TRACE.
    * When the root task is of type *XTask* this logger will log events for *XTask* and any tasks that are transitively executed (i.e. its child tasks, their child tasks, etc.).
    * This logger helps to get a deeper understanding of each step taking during the execution of a particular plan.
3. Log events for all tasks
    * Set logger "com.linkedin.parseq.Engine:all" to DEBUG or TRACE
    * This logs events for every tasks that is executed.
    * This logger can be quite verbose, so logger #1 and #2 above should be preferred where appropriate.

At the DEBUG level, loggers will log the following events:

```
2012-09-26 15:18:16,910 [plan=0]: Starting task 'fetch[url=http://www.yahoo.com]'
2012-09-26 15:18:16,994 [plan=0]: Ending task 'fetch[url=http://www.yahoo.com]'. Elapsed: 81ms, Result type: SUCCESS.
```

At the TRACE level, loggers will log the following events:

```
2012-09-26 15:19:00,055 [plan=0]: Starting task 'fetch[url=http://www.bing.com]'
2012-09-26 15:19:00,101 [plan=0]: Ending task 'fetch[url=http://www.bing.com]'. Elapsed: 42ms, Result type: SUCCESS. Value: <!doctype html><html>...
```