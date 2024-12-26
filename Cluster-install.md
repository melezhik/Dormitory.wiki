Welcome to the Dormitory wiki!

# Configuring master node


Master node is a heart and brain of cluster. It configures and deploys services onto worker nodes and provides load balancer to handle all internal and external traffic. 

```
ssh master_node
zef install --/test Dormitory
dorm node init --master # remember SPARKY_TOKEN, you'll need the one when installing worker nodes
```

- Install some worker nodes ( see next section ) 
- Go to master node UI (http://127.0.0.1:3000), run cluster configuration job -> add worker nodes 
- Point list of worker nodes in format  of ip1, ip2, ipN, where ip-i is IP address of worker node

Wait till dorm sync changes across cluster 

# Configuring worker node

Worker nodes run services and are used for horizontal auto scaling, thus the same serve may have many of its copies get run across many worker nodes, master node’s Nginx load balance external and internal traffic across cluster.

```
ssh worker_node
zef install --/test Dormitory
dorm node init --worker # add the same SPARKY_TOKEN you get during master node install 
```

# Configuring services

Service are ... just microservices that constitute cluster landscape, microservirces could be writing in any programming language, internally they get run on different ports to avoid conflicts and are accessible within cluster and for external clients via endpoint paths.

To add service:

- Go to master node UI (http://127.0.0.1:3000), run config cluster job -> add/configure services
- Point: 
  - a git repository with a source code
  - tcp port
  - endpoint path
  

