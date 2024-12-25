CICD is backed into Dormitory system, so only little efforts are required to setup the one

- configure new service according [the wiki](https://github.com/melezhik/Dormitory/wiki/Cluster-install#configuring-services)
- dorm will try it's best to guess underlying language and stack to build a project (should it be Raku, Golang or Python) and deploy new build to cluster
- in case one need to override dorm's autoguess logic, place `.dorm.yaml` in service source repo:


```yaml
build:
  command: make && make install # specify build command 
  run: ./app --foo --bar # setup run command for service, notice you don't need to demonize it 
```

# Languages and stacks supported by dorm 

- Raku/Cro
- Go
- Python/Flask

