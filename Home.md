Welcome to the Dormitory wiki!

# Configuring master node 

```
ssh master_node
zef install --/test Dormitory
dorm bootstrap --master # remember SPARKY_TOKEN, you'll need the one when installing worker nodes
```

- Install some worker nodes ( see next section ) 
- Run sparky job, called configure
- Point list of worker nodes in format  of ip1, ip2, ipN, where ip is IP address 


# Configuring worker node

```
ssh worker_node
zef install --/test Dormitory
dorm bootstrap --worker # add the same SPARKY_TOKEN you get during master node install 
```