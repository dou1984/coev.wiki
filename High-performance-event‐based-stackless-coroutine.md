
Date: 2023-10-1 <br/>
Auther: Zhao Yun Shan <br/>
Project: Programming Language C++ <br/>

## Contents
|[introduction](#introduction)|
[priorities](#priorities)|
[motivation](#motivation) |
[solution](#solution) |
[principle](#principle) |
[event](#event) |
[async](#async) |
[awaiter](#awaiter) |
[task](#task) |
[summarize](#summarize) |
[references](#references)] |

# Introduction
&nbsp;&nbsp;&nbsp;&nbsp;This paper proposes an event-based mechanism for C++20 stackless coroutines, elaborates on the features of this mechanism, and it explains the design idea of the wrappers.

# Motivation

&nbsp;&nbsp;&nbsp;&nbsp;In the field of modern programming and concurrency, coroutines are considered an extremely important feature. 
They effectively solve the synchronization issues present in traditional thread models. Coroutines allow programs to pause and resume execution and yield the CPU while waiting for I/O, thus improving system utilization. Moreover, coroutines make the logical flow of programs clearer, greatly simplifying the code and enhancing its readability and maintainability. 

&nbsp;&nbsp;&nbsp;&nbsp;C++20 coroutines library provides a powerful solution for high-performance coroutines; however, its widespread adoption has been limited due to the lack of user-friendly wrappers. To address this issue, the author introduces a set of event-basded coroutine wrappers. These wrappers decouple coroutines from other modules, allowing developers to easily transform existing libraries and programs into coroutine-based programs, thereby enhancing code readability and maintainability.

# Priorities
1. Improve C++20 coroutines by providing a carefully designed wrappers that make coroutines easier to understand and use. 
2. Construct a unified event-based coroutine mechanism that allows code to switch between thread scope and coroutine scope through events. This enables developers to use coroutines with a consistent mechanism, simplifying program design and enhancing code readability.

# awaitable

&nbsp;&nbsp;&nbsp;&nbsp;C++20 coroutines offer three built-in functions for suspending execution: `initial_suspend`, `final_suspend`, and `await_ready`. These functions are the points where the execution of the coroutine may be suspended. `initial_suspend` and `final_suspend` are member functions of `promise_type`, `initial_suspend` invoked when the `coroutine_handle` is created and `final_suspend` invoked before the `coroutine_handle` destroyed. For users, the `await_ready` suspends the coroutine if the data is not yet ready.

&nbsp;&nbsp;&nbsp;&nbsp;Coroutine have been described as "functions whose execution you can pause"<sup>[1]</sup>. This paper starts from this perspective, treating a coroutine as a function, which is an very important point. The author introduces a class named `awaitable`, which allows users to pass parameters to the `awaitable` function. The `awaitable` function has temporary variables and can return values of different types.

``` cpp
awaitable<int> sleep_for_seconds(int t)
{	
	co_await sleep_for(t);
	co_return 0;
}
```

&nbsp;&nbsp;&nbsp;&nbsp;When the `awaitable` function is invoked, a `co_await` operation creates an `awaitable` object associated with a `coroutine_handle`, and the `initial_suspend` method is called. However, it is not necessary to suspend execution at this point, as the `initial_suspend` method returns `suspend_never`. 
&nbsp;&nbsp;&nbsp;&nbsp;Similarly, 
When the function exits, the coroutine_handle is destroyed, and the final_suspend should be set to suspend_never, ensuring that the caller's awaitable function is resumed if the caller is available.


&nbsp;&nbsp;&nbsp;&nbsp;The author has encapsulated four pivotal classes—namely, **awaiter**, **event**, **async** and **task**—utilizing the C++20 coroutine framework. The core principle underpinning these subpackage classes is their event-driven nature. Developers are no longer burdened with the task of intertwining C++20 coroutine code with file I/O, network operations, or pipeline handling. Instead, they can create highly abstract coroutine code that remains entirely segregated from other modules. During the development process, the sole responsibility lies in preserving the context while waiting for data completion and suspending the coroutine. When the data becomes available, developers can seamlessly trigger the context restoration, enabling the coroutine to resume its execution seamlessly.

# Principle

+ **event** is the minimal requirement coroutine class, responsible only for event driving. It does not generate new **coroutine_handle**. When waiting for data preparation, `co_await event` can immediately suspend the **awaiter** coroutine. When data is ready, it can resume the awaiter coroutine asynchronously. The event serves as the core of event-driven mechanisms.
+ **awaiter** is an encapsulated coroutine class that generate new **coroutine_handle**. When waiting for data preparation, you can use `co_await` on **events** and **awaiters** within the **awaiter** funtion body, suspending the current **awaiter**. When the **awaiter** function body completes (`co_return` or `co_yield`), it will resume to the upper-level **awaiter** that called it, allowing the function body of the upper-level **awaiter** to continue execution.
+ **async** is a collection of events used to store multiple **event**, allowing for the waiting of **event** in different categories. It is used for multiple **awaiters** to sequentially await **event**.
+ **task** is used when simultaneously waiting for multiple **awaiter** coroutines. **task** can be used to await the completion of multiple independent coroutine simultaneously. Different combinations of tasks can accomplish complex workflows.

# event

&nbsp;&nbsp;&nbsp;&nbsp;**event** is the most basic coroutine class, responsible only for event-driven operations. The member variable **m_awaiter** within the class represents the **awaiter** created for the **event**. When data becomes available, it resumes execution in the coroutine function body via **m_awaiter**.

```cpp
struct event final : chain // chain is a simplified list
{
  std::atomic_int m_status{INIT};
  std::coroutine_handle<> m_awaiter = nullptr;// waiting for the upper coroutine_handle of the event
  event(chain *_eventchain);
  virtual ~event();
  void await_resume();
  bool await_ready();
  void await_suspend(std::coroutine_handle<> awaiter);
  void resume();
};
```

# async

&nbsp;&nbsp;&nbsp;&nbsp;**evl** is an “event list” usd for storing events. When waiting for data, the **wait_for** method is called, which inserts an event into the evl. At this point, the awaiter coroutine enters a waiting state. When it’s necessary to resume the coroutine, the resume function of the event can be invoked, allowing the awaiter function body to continue executing. Additionally, evlts represents a thread-safe "event list", protecting the data within the event list in multi-threaded programs.

&nbsp;&nbsp;&nbsp;&nbsp;**async** is a collection of events. **async** contains multiple "event lists", which can be distinguished by using tags. For example, I/O read and write events can be separated into two independent "event lists" for storage.

```cpp
struct evl : chain {};
struct evlts : chain, std::mutex {};
template <typename T>
concept async_t = std::is_same<T, evl>::value || std::is_same<T, evlts>::value;
template <async_t G = evl, async_t... T>
struct async : std::tuple<G, T...>
{
};
```

# awaitable

&nbsp;&nbsp;&nbsp;&nbsp;**awaiter** is a coroutine wrapper class. When `co_await` is used within an **awaitable**, it creates a **coroutine_handle** and records the **coroutine_handle** of the caller’s **awaitable**. When the **awaitable** function body completes execution, the current **coroutine_handle** is destroyed, and the caller’s `resume` function is invoked, allowing the execution to resume within the caller’s **awaitable** function body.

&nbsp;&nbsp;&nbsp;&nbsp;Developer can wait for an **event** within the **awaitable** function body. The `wait_for` method is used to wait for the event. When the **event** is completed, the `resume` function is called, allowing the **awaitable** coroutine function body to continue executing.

```cpp
struct awaitablefinal : taskevent // Taskevent is used when waiting for multiple coroutines to completed.
{
  struct promise_type 
  {   
   int value;   
   awaiter *m_awaiter = nullptr; // current awaiter
   promise_type() = default;
   awaiter get_return_object();
   std::suspend_never return_value(int v);
   std::suspend_never yield_value(int v); 
   // Part of the implementation is omitted here
  };
  awaiter(std::coroutine_handle<promise_type> h); 
  void resume(); // resume to the caller's awaiter
  bool done() { return m_coroutine ? m_coroutine.done() : true; }
  bool await_ready() { return m_state == READY; } 
  void await_suspend(std::coroutine_handle<> caller) { m_caller = caller; }
  auto await_resume() { return m_callee ? m_callee.promise().value : 0; }
  void destroy(); // terminate current coroutine force.
  std::coroutine_handle<promise_type> m_callee = nullptr;
  std::coroutine_handle<> m_caller = nullptr;		
  std::atomic_int m_state {INIT};
  // Part of the implementation is omitted here
};
```

&nbsp;&nbsp;&nbsp;&nbsp;In an **awaitable**, when using `wait_for` with an **event**, the `wait_for` function inserts the event into the **async** and waits for data and an event trigger. When the data is ready or the event is triggered, **async** can asynchronously invoke the `resume` function of the **event**, which will resume execution in the caller's **awaiter**. The async can contain multiple **event lists**.

```cpp
async<evl> g_triger;
awaiter co_waiting()
{ 
 co_await wait_for(&g_trigger); // waiting for date and an event trigger
 co_return 0;
}
awaiter co_trigger()
{
 co_await sleep_for(1);   // sleep for 1 second.
 notify(g_trigger);    // data is ready, resume and go to co_waiting 
 co_return 0;
}
```

&nbsp;&nbsp;&nbsp;&nbsp;Developer can launch multiple **awaitable** coroutines while simultaneously waiting for events from an **event list**. When data is ready and an event is triggered, the **awaiter** can resume execution sequentially.

```cpp
awaitable<int> co_waiting_first()
{ 
 co_return co_await wait_for(&g_trigger); 
}
awaitable<int> co_waiting_second()
{ 
 co_return co_await wait_for(&g_trigger); 
}
void co_trigger()
{
 while(notify(&g_trigger));//Resume waiting awaiters one by one
}
```

&nbsp;&nbsp;&nbsp;&nbsp;Developer can nest **awaitable** coroutines within each other. This nesting allows developers to encapsulate different libraries and share them with others without additional wrapping of the **awaitable** coroutines.

```cpp
awaitable<int> co_sleep(int t)
{
  co_await sleep_for(t);
  co_return 0；
}
awaitable<int> co_iterator(int t)
{
 if (t > 0)
 {
  co_await co_iterator(t - 1);
  co_await sleep_for(1);
 }
 co_return 0;
}
```

# task 

&nbsp;&nbsp;&nbsp;&nbsp;**task** is used when simultaneously waiting for multiple **awaiter** coroutines. It is a list that stores **taskevent** instances and hold multiple **awaiter** coroutines.
&nbsp;&nbsp;&nbsp;&nbsp;`wait_for_all`function waits for multiple **awaiter** coroutines to complete. When all the awaited coroutines finish, `wait_for_all` returns.

```cpp
template <class... T>
awaitable<void> wait_for_all(T &&..._task)
{
  task w;
  (w.insert_task(&_task), ...);
  while (!w.empty()) 
   co_await wait_for<EVEvent>(&w);
  co_return 0;
}
awaiter co_wait_complated()
{
  co_await wait_for_all(sleep_for(1), sleep_for(2));
}
```

&nbsp;&nbsp;&nbsp;&nbsp;`wait_for_any` function waits for any of the **awaitable** coroutines to complete. When one of the **awaitable** coroutines finishes, `wait_for_any` returns.

```cpp
template <class... T>
awaitable<int> wait_for_any(T &&..._task)
{
  task w;
  (w.insert_task(&_task), ...);
  co_await wait_for<EVEvent>(&w);
  w.destroy();
  co_return 0;
}
awaitable<int> co_wait_incomplated()
{
 co_await wait_for_any(sleep_for(1), sleep_for(2));
}
```

# Summarize

&nbsp;&nbsp;&nbsp;&nbsp;All awaitable coroutines are event-based. When waiting for an event, save the event in async. When the event completes, resume the event and jump to the waiting awaitable. When the awaitable completes, it can return to the waiting caller’s awaitable. Developers only need to understand awaitable, event, async, and the wait_for function. There is no need to understand concepts like promise_type or coroutine_handle , nor is there a need to encapsulate coroutines based on different business logic.

&nbsp;&nbsp;&nbsp;&nbsp;The solution is highly abstract and can be used to transform asynchronous programs into coroutines. Whether it’s file I/O, networking, pipelines, or business code, all asynchronous processes can be converted into coroutines. This significantly reduces development complexity and aligns with the thinking habits of most developers.

&nbsp;&nbsp;&nbsp;&nbsp;The author has provided a complete implementation, including examples with HTTP, MySQL client, and Hiredis. You can find the source code at <https://github.com/dou1984/coev/tree/main/src/coev>.

# References
1. "How the heck does async/await work in Python 3.5?". Tall, Snarky Canadian. 2016-02-11. Retrieved 2023-01-10.