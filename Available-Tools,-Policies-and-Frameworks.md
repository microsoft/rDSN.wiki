This page lists all the available tools, runtime policies, and frameworks that are developed atop of rDSN to achieve the above goals, and they can be leveraged by almost **all rDSN applications**. Note the framework themselves are also developed on atop of rDSN and benefit from lower-layer support, while the others are built using rDSN's [Tool API](https://github.com/Microsoft/rDSN/wiki/Tool-API:-Component-Providers,-Join-Points,-and-State-Extensions).

#### Tools 

* [nativerun](https://github.com/Microsoft/rDSN/blob/master/src/tools/common/nativerun.cpp#L32): native runtime for online usage
* [simulator](https://github.com/Microsoft/rDSN/blob/master/src/tools/simulator/simulator.cpp#L36): runtime for development with replay capability

#### Toollets

* [tracer](https://github.com/Microsoft/rDSN/blob/master/src/tools/common/tracer.cpp): task-level flow tracing
* [profiler](https://github.com/Microsoft/rDSN/blob/master/src/tools/common/profiler.cpp): task-level profiling
* [fault-injector](https://github.com/Microsoft/rDSN/blob/master/src/tools/common/fault_injector.cpp): network, disk, computation fault injection 

#### Runtime policies

* admission controllers: traffic throttling

#### Distributed Frameworks

* [perfect failure detector](https://github.com/Microsoft/rDSN/blob/master/include/dsn/dist/failure_detector/failure_detector.h#L36): monitor node liveness
* [replication](https://github.com/Microsoft/rDSN/blob/master/include/dsn/dist/replication.h#L28): turn a single node service into a partitioned and replicated service

