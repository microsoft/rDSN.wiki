Pao Ding Jie Niu – understand the performance of our system step-by-step
 
1	Performance of our basic components  
1.1	Local procedure calls (LPC via tasking::enqueuer)  
1.1.1	Intra-thread => how many cycles for each local EMPTY task  
Tianyi: 1 thread, 1 million/s  
Zhenyu: understand why 2000+ instructions for each EMPTY task  
1.1.2	Inter-thread => what is the cost of task-queue  
Tianyi: 2 threads, 300k/s  
Zhenyu: is it reasonable overhead? What is the raw performance of the synchronization primitives used in task queues?   (1.6?)
1.2	Network providers => see whether we can achieve the raw device performance   
1.2.1	Local machine  
1.2.2	Remote machine   
1.3	Rpc frameworks with simulated network provider => what is the CPU cost of rpc stack in rDSN  
1.4	Rpc framework with native/fast network provider => end-to-end rpc performance  
1.4.1	Local machine  
Tianyi: 280k/s  
Zhenyu: What is the setting? Seems too good compared to 1.1.2  
1.4.2	Remote machine  
1.5	Aio performance => see whether we can achieve the raw device performance  
1.5.1	Read/write performance on disk  
1.5.2	Read/write performance on SSD  
1.6	Synchronization primitives?  
2	Computation in replication => gap between this and 1.3 should be small~  
2.1	Start 1 replica server only and simulated network to avoid network communication  
2.2	Use empty aio provider or RAM disk to minimize disk operations  
2.3	Use 1 partition and max_replica_degree = 1 to minimize the interference of meta server and cross-thread   contentions in replica server
Tianyi: qps = 100k for empty request, 40k for write request  
Zhenyu: slowdown is too much even compared to 1.4, why?  
3	Network + computation performance in replication/1 server => gap between this and 1.4 should be small  
3.1	+ native network provider atop of step 2  
4	IO performance of mutation log w/ native aio provider => gap between this and 1.5 should be small  
4.1	Write  
4.2	Replay  
5	Network + computation + IO performance in replication/1 server => gap between this and 1.5 should be small  
5.1	+ native aio provider atop of step 3  
6	Network + computation performance + throttling in replication/1 server  
6.1	+ large client concurrency atop of step 3  
7	Network + computation performance in replication/2 servers => ???  
7.1	+ replica_count = 2 atop of step 3  
8	Network + computation performance in replication/3 servers => ???  
8.1	+ replica_count = 3 atop of step 3  
9	// TODO: more combinations  
10	End-to-end using nativerun tool  
11	End-to-end using fastrun tool  
   
To-be-fixed:  
   
	throttling mechanism  
  