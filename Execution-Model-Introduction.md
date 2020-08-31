ParSeq is a library for executing async code in Java. It can be integrated in other frameworks as the asynchronous task engine due to its extensibility and simple APIs. It has been widely used inside LinkedIn.
 
## What ParSeq does
Most users will want to use ParSeq for one simple thing: Wrap the Java code that best be executed asynchronously into a [Task](https://javadoc.io/doc/com.linkedin.parseq/parseq/latest/com/linkedin/parseq/Task.html), then run it with ParSeq [Engine](https://javadoc.io/static/com.linkedin.parseq/parseq/4.0.1/com/linkedin/parseq/Engine.html).
 
By reading [user guides](https://github.com/linkedin/parseq/wiki/User's-Guide), one can quickly ramp up knowledge about using ParSeq, as the examples cover common [use cases](https://github.com/linkedin/parseq/wiki/User's-Guide#creating-and-running-tasks). However, to understand the scenarios where efficient usage of ParSeq can benefit during runtime execution, it might be useful to understand how the ParSeq execution model works. In its design principle, ParSeq means to hide implementation for transparency in API and provides abstraction as few as possible. For example in ParSeq exposed APIs, most users will achieve the goal of running async code by [creating Tasks](https://github.com/linkedin/parseq/wiki/User's-Guide#creating-and-running-tasks) and [work with the Engine](https://github.com/linkedin/parseq/wiki/User's-Guide#creating-an-engine). However there are also concepts and abstractions such as [Plan](https://javadoc.io/static/com.linkedin.parseq/parseq/4.0.1/com/linkedin/parseq/internal/PlanContext.html) and [Executor](https://javadoc.io/static/com.linkedin.parseq/parseq/4.0.1/com/linkedin/parseq/internal/SerialExecutor.html) that can be tuned to tweak ParSeq performance and runtime behaviors.
 
## Concurrency terminology used
 
In order to minimize confusion, ParSeq documentation uses the following definitions.
 
**Sequential:**
What Sequential means for tasks is that each task as a whole, runs completely without interleaving with another task, and all tasks complete in serial order. For example, if CPU Task T1, and CPU Task T2 together run as a sequential task in one single CPU (assume one thread context per CPU), it means T1 runs first and T2 runs after T1 completes, or vice versa.
 
**Parallel:**
In the above example, if T1 and T2 run in two CPUs, they run in parallel.
 
**Concurrency:**
Concurrency is the abstraction to the user that multiple processes are "in progress". Though parallelism implies concurrency, concurrency does not necessarily mean Parallelism. Code blocks can start executing and become "in-progress" simultaneously although only a few can be truly run in parallel on the limited thread context resource in the CPU. For example, in a single CPU, the execution of T1 and T2 can be interleaved and in this case, they are concurrent as well. One synonyms for concurrent tasks could be "overlapping tasks".
 
**Serial:**
Similar to the concept of [Serializability](https://en.wikipedia.org/wiki/Serializability), serial means a group of execution units are run sequentially. In ParSeq, because the basic unit of execution is Task, therefore serial execution and sequential execution are the same thing.
 
![Serial vs Concurrent](images/serial_vs_concurrent.png)
 
As will be mentioned in the later part of the doc, ParSeq engine ensures that for tasks in **one single plan**, task is the basic unit of execution, and tasks will be run in serial. There will be no parallelism between CPU execution (although I/O can be conducted in parallel). Please don't confuse this definition with [Task.par()](https://javadoc.io/doc/com.linkedin.parseq/parseq/latest/com/linkedin/parseq/Task.html) since `Task.par()` actually means tasks are submitted to the engine concurrently and their child tasks will be run **concurrently**. No tasks will be run in **parallel** in one single plan.
 
 
## Introduction to Async programming in a nutshell
Some background regarding Synchronous and [Asynchronous programming](https://en.wikipedia.org/wiki/Asynchrony_(computer_programming)) might help the user decide and understand when ParSeq should be used. **This section can be skipped if the reader already knows when to use and why to use ParSeq in your code.**
 
 
In general, there are two categories of code one will be writing in a program: CPU Bound process and I/O Bound process. The name suggests what limits the scaling of execution speed when codes are executed by computer resources. CPU Bound means the rate at which process progresses is limited by the speed of the CPU. I/O Bound means the rate at which a process progresses is limited by the speed of the I/O subsystem, which requires reading data from an I/O device, such as disk or network.
 
To optimize CPU bound tasks, splitting the workload and running them in parallel in multiple instances of the CPU will cut the total running time.
 
However, for I/O tasks, this will not work the best to run the task in parallel since the CPU will be waiting for I/O reading to complete and this is considered as a waste. For optimizing I/O bound tasks, some abstractions have been provided by Operating systems, like Threads and Processes. They are scheduled by Operating system so each Thread and Process will essentially take turns to run an interval of time so that not all CPU resources will be wasted while waiting for I/O.
 
But the parallelism brought by using Threads or Processes are not necessarily most efficient since the scheduling granularity will be coarse. The operating system does not necessarily know your task, and it cannot optimize the best. In I/O bound tasks, multithreading can still waste lots of CPU cycles busy waiting on I/O. In order to tackle this problem, finer granularity of concurrency needs to be used so that all CPUs can be used for running code other than I/O waiting.
 
 
Some programming languages offer another abstraction, “coroutine", which is essentially a light-weight thread that is scheduled in user space (instead of kernel space). By using the coroutine, users can schedule the thread context switching based on language defined primitives. Quite a few async libraries are written in many different languages that can help users manage coroutines. By using coroutines and event loops, the concurrency boosts I/O throughput and gives you better performance on I/O bound tasks. To name a few, such techniques have been adopted in Go runtime scheduler, Python Asyncio, Node.Js and Netty
 
![Serial vs Concurrent](images/concurrent_schedules.png)
 
Programmers will need to decide whether they want to best run their code using programming language. Taking Java as an example, the programmer can determine it by writing the code in synchronous way or asynchronous way. Synchronous code can be blocking or non-blocking, meaning the code might be blocking to wait for I/O to complete before running the next lines of code. Or non-blocking meaning the program will poll the I/O result periodically and run the code selectively based on the polling result. Synchronous code always decides the execution flow after explicitly dealing with I/O. Asynchronous code on the contrary, has to rely on certain API provided by framework, library (or Kernel for low-level programming), to arrange the notification of I/O completion. The code scheduled after the I/O competition is therefore often called callback. Callback can cause bad coding style. There have been several variations or alternatives to callback interface, such as "await" primitives, or "Promise/Future" based interface. ParSeq uses the Promise approach and chain callback after the promise is resolved.
 
In conclusion, asynchronous code works in par or better than synchronous code regarding performance. The concurrency renders big performance gain in I/O heavy multiple-tasking, as CPUs skips busy-waiting for I/O.  On the other hand, async code is also considered harder to maintain, design and debug since it involves concurrency. Simple async code consisting of callbacks can easily introduce "callback hell" issues. Therefore, asynchronous frameworks or libraries, like ParSeq, aim to
- provide efficient scheduling mechanisms in executing code flow
- provide good interfaces or API to keep code clean and natural
- make programmers write concurrent code easier by providing abstraction of no parallelism - serial execution.
 
ParSeq users can leverage the asynchronous programming through following APIs to convert code into [ParSeq Task](https://javadoc.io/doc/com.linkedin.parseq/parseq/latest/com/linkedin/parseq/Task.html) to run it asynchronously:
- Submit trunks of synchronous code and the library will wrap the code into a Task. The Task extends an [Promise](https://javadoc.io/doc/com.linkedin.parseq/parseq/latest/com/linkedin/parseq/promise/Promise.html) interface, and by doing so. ParSeq can schedule the code asynchronously in its engine. The API to be used are Task.value(), Task.async(), Task.action(), Task.callable(), Task.blocking(), etc.
- One can also provide a callback function and uses the functional programming interface to composite with tasks defined elsewhere. The API to be used are .andThen(), .transform(), .map() .recover(), .withSideEffect(), etc.
- Users can also integrate CompletionStage/CompletableFuture from Java concurrent library to the Promise interface that ParsSeq is using. Please find more info [here](https://github.com/linkedin/parseq/wiki/User's-Guide#integrating-completionstage)
- Some tasks such as HTTP requests, are so common that ParSeq provides [modules](https://github.com/linkedin/parseq/wiki/User's-Guide#integrating-with-parseq) that integrate the clients with task API.
 
## How does ParSeq Engine executes async tasks
 
Once the user coded their logic using ParSeq Task and ran with Engine, this asks the engine to generate a Plan to run. Internally, after tasks are passed to ParSeq Engine, the Engine generates a Context and initializes a Plan as part of Context. The engine then runs the Task with Context. The Context manages the lifecycle effect of Task such as cancellation, side-effect, and "runAfter" order relationship between tasks. The actual execution of the task is carried out by the SerialExecutor in the Plan.
 
![executor_diagram](images/executor_diagram.png)
 
### Run tasks using single plan
 
#### Task hierarchy by composition and transformation
Task is the basic execution unit in the ParSeq engine.
 
The APIs which composites, or transform tasks would actually create more tasks, and the newly created task will depend on initiating task, and which task might have their own result and exception, which might or might not propagate to their predecessors.
 
For example:
```java
Task<String> task1 = fetchByUrl("https://www.google.com");
Task<String> task2 = task1.withTimeOut(10);
Task<String> task3 = task2.recover(() -> Systems.out.println("TimedOut"));
// equivalent to the following
Task<String> task3 = fetchByUrl("https://www.google.com").withTimeOut(10).recover(() -> System.out.println("TimedOut"));
```
Three tasks are created, but you simply need to pass `task3` to the engine, i.e. run `engine.run(task3)`
 
When the timeout happens, `task1` is considered `cancelled`, `task2` is considered failed with `TimeoutException` and `task3` is considered completed..
 
Similarly, for transformation such as `.map()`, e.g.
```
Task<Integer> task4 = task3.map("length", s -> s.length())
```
This creates a "PropagetResult" task to propagate results from task3 to task4.
 
Also, for `Task.par()` or `Tasks.seq()` higher level tasks are created to wrap the tasks so they can be either composed parallely or sequentially.
 
#### Task execution
As mentioned earlier in the doc, ParSeq works best for I/O intensive tasks. When running these tasks in the engine, it takes a relatively long time for the promise to complete due to the waiting for I/O and ParSeq doesn't wait for the Promise to complete before running another Task. Therefore the time for waiting I/O is utilized and not wasted. The following example can help illustrate this point:
 
The example is to run CPU intensive blocking code and starts the tasks concurrently using `Task.par()`:
```java
Task.par(
   Task.callable("1000th prime", () -> nthPrime(1000)),
   Task.callable("1000th prime", () -> nthPrime(1000)),
   Task.callable("1000th prime", () -> nthPrime(1000))
);
```
As can be seen from the trace below, though the tasks are launched in parallel and run in concurrent, because the code is blocking the engine picking up another task, the three tasks created by `Task.callable` actually execute one after another, which defeated the purpose of `Task.par()`. There is no chance for optimization here because they are all CPU intensive and interleaving the execution of them does not bring any benefits. The ParSeq engine will work with this blocking task as a basic unit of execution.
 
![task_exeuction_1](images/task_execution_1.png)
 
On the other hand, for I/O task, most of the time spent on waiting I/O to complete, so for I/O tasks launched by `Task.par()`, after the Task starts, and I/O completes, the result needs to be propagated back to be set to the Promise. The trace visualization shows how the time is spent on completing tasks, which can tell most of the time was spent on waiting for the Promise to complete.
```java
Task<String> fetchGoogle = fetchBody("http://www.google.com");
Task<String> fetchBing = fetchBody("http://www.bing.com");
Task<String> fetchYahoo = fetchBody("http://www.yahoo.com");
Task<?> par3 = Task.par(fetchBing, fetchGoogle, fetchYahoo)
```
 
![task_exeuction_2](images/task_execution_2.png)
 
 #### Task scheduling
As mentioned in the [User Guide](https://github.com/linkedin/parseq/wiki/User's-Guide#parallel-composition), `Task.par` is a parallel composition method. There are also other sequential composition methods, such as `Tasks.seq`.  Users can provide ParSeq Engine the task created by these composition methods in order to compose multiple tasks to run in a single plan. The following example will be used to illustrate the order at which the tasks are scheduled.
 
```
Task<String> task1_1= fetchUrl(httpClient, "http://www.google.com", 10000);
Task<Integer> task1_2 = task1_1.map("length", s -> s.length());
 
Task<String> task2_1= fetchUrl(httpClient, "http://www.bing.com", 10000);
Task<Integer> task2_2 = task2_1.map("length", s -> s.length());
 
 
```
 
 
As mentioned in the terminology section, tasks composed from Tasks.seq() will be sequentially executed.
```
Engine.run(Tasks.seq(task1_2, task2_2))
```
 
This code tells the engine to run all children tasks of tasks1_2 sequentially, and then runs all children tasks of task2_2. Task 1 will be completed all at once, before Task 2.
 
Tasks composed from Task.par() will be started concurrently
 
```
Engine.run(Task.par(task1_2, task2_2))
```
This line of code tells the engine to start running task1_2 and task2_2 concurrently. What happens underneath the engine is that the two tasks will be added to the queue for execution. The number label in the diagram tells the order of which the task should be picked up by the engine from the Queue (assuming first task started should be scheduled first, i.e. FIFO).
 
![Par vs Seq](images/seq_vs_par.png)
 
 
In summary, the tasks inside one single plan has following guarantees:
- Serial execution: Only one task is being executed at any time. This means for tasks in one single plan, there is no parallelism, but only concurrency, any time during the execution, (with Task.Blocking() as an exception since this API requires you to provide an executor service, the blocking task therefore runs in another executor service)
- Can be run in a executor service using multiple thread
 
An example to illustrate these two feature is as followed:
```java
Task<String> fetchGoogle = fetchBody("http://www.google.com");
Task<String> fetchBing = fetchBody("http://www.bing.com");
Task<String> processGoogle = fetchGoogle.andThen(this::processBodoogley);
Task<String> processGBing = fetchBing.andThen(this::processBody);
```
The above example created 4 tasks, when they are run internally by an engine, they will run one after another, but not necessarily on the same thread.
 
![task_exeuction_3](images/task_execution_3.png)
 
#### Effect of choosing a different queue
During initialization of Engine, the TaskQueueFactory attribute can be chosen between default which implies a LIFOPriorityQueue versus a FIFOPriorityQueue. This does not necessarily impact your execution because the Tasks are asynchronous in nature. However if your task is synchronous and blocking, then you might see the impact of order of execution.
Everytime when one task creates a child task, it will add to the Queue in SerialExecutor so the ExecutorLoop can run it later. In the default implementation, the LIFOPriorityQueue is used. The rationale behind using a LIFO queue is to leverage temporal and spatial locality of parent task and its child task.
 
 
 
![lifo vs fifo](images/lifo_vs_fifo_2.png)
 
 
 
#### Recover, cancellation and shareable
Created Task can stop running due to mainly two reasons
(1) Exception
(2) Cancellation
 
Note from ParSeq API's point of view, cancellation should be considered as failure. and Task created by Failure related API, such as `.recover()`, `.failure()` does not run if the originating task was cancelled. But for the curious, underneath the hood, "cancellation" is indeed a failure with `EarlyFinishException`.
 
Note if the current task throws an exception, the task which originates the current task will be cancelled. Sometime this behavior is not desired, for example in `Task.par()`, one task should not cause all task to fail
```java
final Task <Response> google = HttpClient.get("http://google.com").task();
final Task <Response> bing = HttpClient.get("http://bing.com").task();
 
// this task will fail because google task will timeout after 10ms
// as a consequence bing task will be cancelled
final Task both = Task.par(google.withTimeout(10, TimeUnit.MILLISECONDS), bing);
```
 
In this case, one can use shareable
```java
// this task will fail because wrapped google task will timeout after 10ms
// notice however that original google and bing tasks were not cancelled
  final Task both =
      Task.par(google.shareable().withTimeout(10, TimeUnit.MILLISECONDS), bing.shareable());
```
 
#### Side effect task
Task provides an API to create side effects. The side effect task can be created by chain a existing task with .withSideEffect().
 
Note that side effect tasks have behavior that is very different from "non side effect task", such as `Task.action()`. The side effect task has following properties:
> The side effect will complete successfully even though the underlying Task fails.\
The side effect will always complete with a null value \
If an exception is thrown in the Task supplying Callable then the entire plan would fail with that exception and any subsequent tasks won't run. If this is not desired, one should use `.withSafeSideEffect()`
 
In implementation the side effect task starts asynchronously and it is started in a separate plan.
 
 
### Run tasks using multiple plan
 
If the user submits multiple plans to the ParSeq engine, those plans will be running on different threads in parallel. That means multiple tasks will be running at the same time. But for each single plan, the aforementioned guarantees still apply.
 
 
 
 
 


