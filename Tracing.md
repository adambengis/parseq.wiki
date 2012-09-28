ParSeq provides a couple of mechanisms for observing the execution of tasks. We have a mechanism for capturing traces as JSON data and rendering them, and we have logging facilities.

<a id="toc"></a>
* [JSON Trace](#json-trace)
    * [Getting a Trace](#getting-trace)
    * [Saving the Trace as JSON](#saving-trace)
    * [ParSeq Trace Tools](#trace-tools)
        * [Waterfall View](#waterfall-view)
        * [Graphviz View](#graphviz-view)
        * [Table View](#table-view)
* [Logging](#logging)

<a id="json-trace"></a>
# [JSON Trace](#toc)

<a id="getting-trace"></a>
## [Getting a Trace](#toc)

At any time (even mid-execution) it is possible to ask a Task for it's trace information, using the following interaction:

```java
final Task<String> task = ...;
engine.run(task);
final Trace trace = task.getTrace();
```

The Trace object includes information about the task such as it's name, its value, when it was started and completed, and references to tasks that are related to the task. See the [Trace javadoc](http://linkedin.github.com/parseq/javadoc/latest/com/linkedin/parseq/trace/Trace.html) for details.

A handy way to get trace information only when the Tasks is finished involves the use of a PromiseListener:

```java
task.addListener(new PromiseListener<Void>()
{
  @Override
  public void onResolved(final Promise<Void> promise)
  {
    final Trace trace = task.getTrace();
  }
});
```

<a id="saving-trace"></a>
## [Saving the Trace as JSON](#toc)

ParSeq can serialize a trace to JSON using the following code:

```java
new JsonTraceCodec().encode(trace, outputStream);
```

Here `outputStream` is any Java `OutputStream` implementation. This will produce an output that has the following basic structure:

```json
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

<a id="trace-tools"></a>
## [ParSeq Trace Tools](#toc)

ParSeq has some tools for inspecting a trace. To use the tools, navigate to [`tools/tracevis`](https://github.com/linkedin/parseq/tree/master/tools/tracevis) in the source tree and follow the instructions in the [README](https://github.com/linkedin/parseq/blob/master/tools/tracevis/README.md).

Once you have the console up, copy the JSON trace into the "JSON Trace Input" box. If you just want to try out the viewer, you tre JSON trace below (which is also used to generate the visualization examples further down in this document).

```json
{"traces":[{"id":11,"name":"getNetwork","resultType":"SUCCESS","hidden":false,"systemHidden":false,"value":"com.linkedin.parseq.example.composite.classifier.Network@e8234ec","startNanos":1348699279670920000,"endNanos":1348699279796287000},{"id":0,"name":"ClassifierPlan[viewerId=0]","resultType":"SUCCESS","hidden":false,"systemHidden":false,"value":"{0=FULL_VISIBILITY, 1=FULL_VISIBILITY, 2=FULL_VISIBILITY, 3=NO_VISIBILITY, 4=PARTIAL_VISIBILITY, 5=NO_VISIBILITY, 6=NO_VISIBILITY, 7=NO_VISIBILITY, 8=FULL_VISIBILITY, 9=PARTIAL_VISIBILITY, 10=NO_VISIBILITY, 11=FULL_VISIBILITY, 12=FULL_VISIBILITY, 13=NO_VISIBILITY, 14=PARTIAL_VISIBILITY, 15=NO_VISIBILITY, 17=NO_VISIBILITY, 16=NO_VISIBILITY, 19=PARTIAL_VISIBILITY, 18=FULL_VISIBILITY}","startNanos":1348699279669004000,"endNanos":1348699279830978000},{"id":7,"name":"CommonGroupsClassifier","resultType":"SUCCESS","hidden":false,"systemHidden":false,"startNanos":1348699279830399000,"endNanos":1348699279830519000},{"id":5,"name":"seq","resultType":"SUCCESS","hidden":false,"systemHidden":true,"startNanos":1348699279797395000,"endNanos":1348699279830537000},{"id":19,"name":"MessagedClassifier","resultType":"SUCCESS","hidden":false,"systemHidden":false,"startNanos":1348699279682969000,"endNanos":1348699279683090000},{"id":16,"name":"getGroupInvited","resultType":"SUCCESS","hidden":false,"systemHidden":false,"value":"{1=true, 3=false, 4=false, 5=false, 6=false, 7=false, 8=false, 9=false, 10=false, 11=true, 13=false, 14=false, 15=false, 17=false, 16=false, 19=false, 18=false}","startNanos":1348699279671238000,"endNanos":1348699279794374000},{"id":1,"name":"seq","resultType":"EARLY_FINISH","hidden":false,"systemHidden":true,"startNanos":1348699279669575000,"endNanos":1348699279830999000},{"id":6,"name":"getCommonGroups","resultType":"SUCCESS","hidden":false,"systemHidden":false,"value":"{17=false, 16=false, 3=false, 4=true, 5=false, 6=false, 7=false, 10=false, 13=false, 14=true, 15=false}","startNanos":1348699279797600000,"endNanos":1348699279830240000},{"id":18,"name":"getMessaged","resultType":"SUCCESS","hidden":false,"systemHidden":false,"value":"{1=false, 2=true, 3=false, 4=false, 5=false, 6=false, 7=false, 8=false, 9=false, 10=false, 11=false, 12=true, 13=false, 14=false, 15=false, 17=false, 16=false, 19=false, 18=false}","startNanos":1348699279671430000,"endNanos":1348699279682730000},{"id":13,"name":"seq","resultType":"SUCCESS","hidden":false,"systemHidden":true,"startNanos":1348699279670603000,"endNanos":1348699279794866000},{"id":12,"name":"ConnectedClassifier","resultType":"SUCCESS","hidden":false,"systemHidden":false,"startNanos":1348699279796436000,"endNanos":1348699279796570000},{"id":17,"name":"seq","resultType":"SUCCESS","hidden":false,"systemHidden":true,"startNanos":1348699279670759000,"endNanos":1348699279683116000},{"id":2,"name":"SelfClassifier","resultType":"SUCCESS","hidden":false,"systemHidden":false,"startNanos":1348699279669936000,"endNanos":1348699279670042000},{"id":20,"name":"par","resultType":"SUCCESS","hidden":false,"systemHidden":true,"value":"[null, null, null]","startNanos":1348699279670192000,"endNanos":1348699279796671000},{"id":21,"name":"par","resultType":"SUCCESS","hidden":false,"systemHidden":true,"value":"[null, null]","startNanos":1348699279796972000,"endNanos":1348699279830607000},{"id":10,"name":"seq","resultType":"SUCCESS","hidden":false,"systemHidden":true,"startNanos":1348699279670437000,"endNanos":1348699279796588000},{"id":3,"name":"DefaultClassifier","resultType":"SUCCESS","hidden":false,"systemHidden":false,"startNanos":1348699279830880000,"endNanos":1348699279831174000},{"id":8,"name":"NetworkClassifier","resultType":"SUCCESS","hidden":false,"systemHidden":false,"startNanos":1348699279797158000,"endNanos":1348699279797251000},{"id":14,"name":"GroupInvitedClassifier","resultType":"SUCCESS","hidden":false,"systemHidden":false,"startNanos":1348699279794686000,"endNanos":1348699279794824000}],"relationships":[{"relationship":"PARENT_OF","from":0,"to":1},{"relationship":"SUCCESSOR_OF","from":7,"to":6},{"relationship":"PARENT_OF","from":5,"to":7},{"relationship":"PARENT_OF","from":5,"to":6},{"relationship":"SUCCESSOR_OF","from":19,"to":18},{"relationship":"PARENT_OF","from":1,"to":21},{"relationship":"PARENT_OF","from":1,"to":20},{"relationship":"PARENT_OF","from":1,"to":3},{"relationship":"PARENT_OF","from":1,"to":2},{"relationship":"PARENT_OF","from":13,"to":16},{"relationship":"PARENT_OF","from":13,"to":14},{"relationship":"SUCCESSOR_OF","from":12,"to":11},{"relationship":"PARENT_OF","from":17,"to":19},{"relationship":"PARENT_OF","from":17,"to":18},{"relationship":"PARENT_OF","from":20,"to":17},{"relationship":"SUCCESSOR_OF","from":20,"to":2},{"relationship":"PARENT_OF","from":20,"to":13},{"relationship":"PARENT_OF","from":20,"to":10},{"relationship":"SUCCESSOR_OF","from":21,"to":20},{"relationship":"PARENT_OF","from":21,"to":8},{"relationship":"PARENT_OF","from":21,"to":5},{"relationship":"PARENT_OF","from":10,"to":12},{"relationship":"PARENT_OF","from":10,"to":11},{"relationship":"SUCCESSOR_OF","from":3,"to":21},{"relationship":"SUCCESSOR_OF","from":14,"to":16}]}
```

The trace tool allows some basic filtering:

* **Don't show user hidden tasks** hides tasks that user code indicated should not be displayed. This is enabled by default, but can be disabled to get a complete view of an execution.

* **Don't show system hidden tasks** hides tasks that the ParSeq system indicated should not be displayed. This is usually used to make it easier to see user tasks without the clutter of system tasks. This is enabled by default.

* **Don't show all parent tasks** hides tasks that contains other tasks. In other words, with this option enabled you will only see leaf tasks (tasks with no children). This option is disabled by default.

Each of the views uses a color scheme to indicate the status of a task.

* **Green** indicates success
* **Red** indicates an error
* **Yellow** indicates that a task was cancelled because its parent finished before the task itself finished
* **Gray** indicates a task that was not finished (either successfully or with an error) at the time the trace was taken

<a id="waterfall-view"></a>
### [Waterfall View](#toc)

The waterfall view shows how long each task took to complete. Task names with a bold font are composite - they have child tasks. This view can give you a sense for which tasks in the graph took the most time to execute.

[[images/classifier-waterfall-example.png]]

<a id="graphviz-view"></a>
### [Graphviz View](#toc)

The graphviz view currently generates text that can be fed into the `dot` tool in graphviz. To generate the output, follow these steps:

1. Install [graphviz](http://www.graphviz.org/).

2. Save the text content to a file. We'll use the name `graph.dot` for subsequent steps.

3. Render the graph to a PDF use `dot` (part of the graphviz package):

```sh
dot -Tpdf -Grankdir=LR < graph.dot > graph.pdf
```

The output looks like the following (click on it to enlarge it):

[![Graphviz Example](images/classifier-graphviz-example.png)](images/classifier-graphviz-example.png)

#### Tasks

Tasks are represented as nodes in the graph. They have a name, a box with `@start-timestamp`, and a box with `+elapsed-timestamp`. The start-timestamp indicates when the task started in milliseconds relative to the start of the root task. The elapsed-timestamp indicate the time elapsed from the start of the task to the time it completed.

Edges between tasks indicate ordering. For example, in the graph above `ConnectedClassifier` was configured to run after `getNetwork`. In some cases you may see a dashed line between tasks. This indicates that one task was declared to run after the other, but when the plan was executed the successor task was executed due to some other reason (like the completion of another task).

#### Composite Tasks

Composite tasks are tasks that trigger the execution of one or more child tasks. They are represented in the graph as a box with a dashed edge. Like tasks, they have a `@start-timestamp` and an `+elapsed-timestamp`. They also contain all of their child tasks.

Composite tasks has a grey circle that represents where a composite task was started. They have a double circle to indicate where they finished.

An edge from a grey circle - known as a source - to a task indicates that the task was kicked off as a direct result of executing the parent task. An edge from a task to a double circle - known as a sink - indicates that the task was one of the final tasks run before finishing the parent task. In some cases an edge between a task and a source or sink will be dashed. This indicates that the task could have been run in the context of the parent task but was actually run as a child of another task.

<a id="table-view"></a>
### [Table View](#toc)

The table view is a text representation of the JSON trace. This is the only view that shows a text representation of the result of a task (usually the `toString()` of the result object).

[[images/classifier-table-example.png]]

<a id="logging"></a>
# [Logging](#toc)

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