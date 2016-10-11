This tutorial demonstrates how to manage a cluster and run services in rDSN with our web portal as well as the existing modules. To start with, make sure you have already finished the [installation](https://github.com/Microsoft/rDSN/wiki/Installation) of rDSN. We here use Windows as the example, but the tutorial also works on Linux.

### Build plugin modules and install them appropriately

The following commands will install all related modules into ```DSN_ROOT/lib```.

```
c:\Work> git clone git@github.com:Microsoft/rDSN.git
c:\Work> cd rDSN
c:\Work\rDSN> ./run.cmd build Debug .\buildsln build_plugins
c:\Work\rDSN> ./run.cmd install Debug .\buildsln
```

On Linux
```
$ git clone git@github.com:Microsoft/rDSN.git
$ cd rDSN
$ ./run.sh build --build_plugins
$ ./run.sh install
```

### Start the meta server, the daemons, and the web portal to mimic a cluster on the local machine

```
c:\Work\rDSN> dsn.run.cmd onecluster
```

On Linux
```
$ dsn.run.sh one cluster
```

Now you can open your web browser and visit [here](http://localhost:8088). If the web site is not accessible, it is highly because the python support is not installed appropriately (e.g., ```python``` command not available yet or certain modules are not installed). Checkout [web studio](https://github.com/Microsoft/rDSN/tree/master/src/tools/webstudio) for instructions and start the web portal manually.

### Setup meta server address in web studio, and check cluster information

Click [here](http://localhost:8088/setting.html) and set meta server address to ```localhost:24601```.
![meta-setting](https://raw.githubusercontent.com/Microsoft/rDSN/master/src/tools/webstudio/app_package/static/img/meta-setting.jpg)

Click [here](http://localhost:8088/machine.html) and you should see all the ```machines``` in your demo cluster.
![cluster](https://raw.githubusercontent.com/Microsoft/rDSN/master/src/tools/webstudio/app_package/static/img/cluster.jpg)

### Package your target service, and register it to web portal

Developers now use our code generator to develop a service module (see [tutorial](https://github.com/Microsoft/rDSN/wiki/Tutorial:-Build-A-Single-Node-Counter-Service)), and package them into a tar ball (.zip on windows, and .tar.gz on Linux). Here we use the existing sample service ```dsn.apps.simple_kv``` as an example.

- prepare the package
```
c:\Work\rDSN> mkdir simple_kv
c:\Work\rDSN> copy .\buildsln\bin\Debug\dsn.app.simple_kv.dll .\simple_kv\
c:\work\rDSN> copy .\src\plugins\apps.skv\config.deploy.ini .\simple_kv\
```

- pack the directory ```simple_kv``` above into a zip file, i.e., ```simple_kv.zip```.

- register it into our web portal [here](http://localhost:8088/store.html)

![register](https://raw.githubusercontent.com/Microsoft/rDSN/master/src/tools/webstudio/app_package/static/img/register.jpg)

Don't forget to find a nice icon for your project:) You can skip Step 2 and 3 for now in the registration wizard by simply clicking ```Next```, then everything is done.


### Deploy your first service

Click the deploy button at the same store [page](http://localhost:8088/store.html), and fill the deployment form as follows.

![deploy](https://raw.githubusercontent.com/Microsoft/rDSN/master/src/tools/webstudio/app_package/static/img/deploy.jpg)

Click ```Deploy```, and you can see the service running by checking the [service view](http://localhost:8088/service_meta.html) and the [machine view](http://localhost:8088/machine.html).

You may try the other deployment options for more scenarios such as client workload test, deployed as a stateful service, etc. Following is a sample screen shot with performance monitoring for a stateful service.

![stateful](https://raw.githubusercontent.com/Microsoft/rDSN/master/src/tools/webstudio/app_package/static/img/stateful.jpg)

### How it works

The cluster management is done by [```dsn.dist.service.stateless```](https://github.com/imzhenyu/rDSN.dist.service/tree/master/src/app_daemon) and [```dsn.dist.service.meta_server```](https://github.com/imzhenyu/rDSN.dist.service/tree/master/src/meta_server) frameworks. 

For local cluster deployment of the cluster management software, you can try the ```dsn.run.cmd deploy|start|stop|cleanup``` commands, etc. 

For services deployed as stateful replicated service, we are using [```dsn.dist.service.meta_server```](https://github.com/imzhenyu/rDSN.dist.service/tree/master/src/meta_server) and [```dsn.dist.service.stateful.type1```](https://github.com/imzhenyu/rDSN.dist.service/tree/master/src/replica_server) frameworks. 

All deployment configurations are defined [here](https://github.com/Microsoft/rDSN/blob/master/src/tools/webstudio/app_package/static/js/rdsn.envs.js), which can be enhanced with more configurations in the future.








