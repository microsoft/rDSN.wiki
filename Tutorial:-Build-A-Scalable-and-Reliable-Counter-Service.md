We will continue using the [counter](https://github.com/Microsoft/rDSN/wiki/Tutorial:-Build-A-Single-Node-Counter-Service) example and turn it from a single node service to a partitioned and replicated service for scalability and reliability. 

### STEP 1. Code generation

Code generation is very similar to what we do for the single-node service development before, except for the following two minor additions.

##### STEP 1.1 Annotate the interface, tell rDSN which methods need to be replicated.

Methods for a service usually contain both read-only and write methods. Replication is necessary for only those write methods. Developers therefore use a separated annotation file (in order to support both Thrift and Google Protoc, as well as further ones) to mark them. Following is the example as in [here](https://github.com/Microsoft/rDSN/blob/master/tutorial/counter.thrift.annotations).

```bash
; annotation format
;[type.name[[.subname]...]]
;key = vlaue

[service.counter]
stateful = true ; counter is a stateful service

[function.counter.add]
write = true  ; counter.add is a write function

[function.counter.read]
write = false
```
##### STEP 1.2 Generate the code with both the IDL definition file and the annotation file as inputs.
```bash
~/projects/rdsn/tutorial$ dsn.cg.sh counter.thrift counter.rep replication
generate 'counter.rep/CMakeLists.txt' successfully!
generate 'counter.rep/counter.app.example.h' successfully!
generate 'counter.rep/counter.client.h' successfully!
generate 'counter.rep/counter.code.definition.h' successfully!
generate 'counter.rep/config.ini' successfully!
generate 'counter.rep/counter.main.cpp' successfully!
generate 'counter.rep/counter.makefile' successfully!
generate 'counter.rep/counter.server.h' successfully!
generate 'counter.rep/counter.types.h' successfully!
generate 'counter.rep/counter.replication.client.h' successfully!
generate 'counter.rep/counter.replication.server.h' successfully!
...
```


