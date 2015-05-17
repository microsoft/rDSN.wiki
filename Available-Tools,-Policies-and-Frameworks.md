rDSN provides three-layer support for applications atop of rDSN.

* layer 1: single node tools: simulation, fault injection, tracing, profiling, replay, ...
  * systematic test against various failures and scheduling decisions, exposing possible bugs early  
  * reproduce bugs, with all nodes' state in one process and debug w/o worrying about false timeouts
  * progressive system complexity via configuration to minimize reasoning space when a bug surfaces
* layer 2: from single node to a partitioned and/or replicated service
  * **automated replication** with minor further development cost
* layer 3: from single service to workflow across multiple services to handle end-to-end incoming workloads (coming later)

This page lists all the available tools, runtime policies, and frameworks that are developed atop of rDSN to achieve the above goals, and they can be leveraged by almost **all rDSN applications**. Note the framework themselves are also developed on atop of rDSN and benefit from lower-layer support, while the others are built using rDSN's [Tool API](https://github.com/Microsoft/rDSN/wiki/Tool-API:-Component-Providers,-Join-Points,-and-State-Extensions).

#### Tools 

* nativerun: native runtime for online usage
* simulator: runtime for development with replay capability

#### Toollets

* tracer: task-level flow tracing
* profiler: task-level profiling
* fault-injector: network, disk, computation fault injection 

#### Runtime policies

* admission controllers: traffic throttling

#### Distributed Frameworks

* perfect failure detector: monitor node liveness
* replication: turn a single node service into a partitioned and replicated service

