rDSN provides a coherent framework from which developers build their systems with **minor adjustment** from traditional development styles. Specifically, in order to ensure the applications can be upgraded later with little or no cost for achieving integration with tools, runtime policies and distributed frameworks, code built on atop of rDSN conforms to **certain rules**. 

* all non-deterministic behavior must go through the service API.

This is to ensure the underlying tools and runtime frameworks be reliable. Image something you want to do perfectly while some hidden hands suddenly dig a hole where you don't see. We have already listed the set of non-deterministic APIs you may use (including task library, RPC, thread synchronization(locks, semaphore etc.), file IO, and environment input(random and time, etc.)), and our experience shows that this is almost enough for service API, while calling deterministic and blocking APIs is safe. Any further non-determinisms we should be aware of, please let us know.

Besides, developers do not need to care about RPC calls as they are called already using our code generation tools. As for other service APIs, please refer to: /include/dsn/internal/service.api.oo.h. There is another low level service API available at /include/dsn/service_api.h. However, we don't recommend usage of this as we are planning to convert the low level API to C interface so as to support other language bindings atop in the future.

* no global variables

Because rDSN allows multiple "service processes" as "service apps" (see service_app) inside the same physical process for simulation with lots of useful tools, global variables are not allowed to avoid global state confliction. A suggested approach to have "global variables" is to put them as member variables of your target "service app". Note you can always get your current service app by call ::dsn::service::system::get_current_app(). 

* every service app must have separated listening ports (if as servers)

This is to allow separated deployment model where multiple service apps are deployed each as a single process and on the same machine. This also simplifies the mapping between the service app and the underlying service node (which contains all the necessary constructs such as RPC engine, file engine, task thread pool) as a 1:1 mapping instead of N:1 mapping. 

###### We are also trying to accumulate some programming tips.

* where should I write typical 'main' for my service app?

As the same reason above, rDSN does not write `main' logic inside the true main directly, so as to support multiple apps (therefore multiple mains) in the same process. Instead, since each app is wrapped as a "service app", you can have your original main logic in the service_app::start method, with the similar argc and argv arguments.

