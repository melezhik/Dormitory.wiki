Sometimes services require external dependencies like database or redis cache. It’s to spin up those by using so called Sparrow plugins. Checkout as example this link - https://sparrowhub.io/search?q=sparkyci to get a list of some external services plugins


To install some external service:

- Go to master UI
- Run external services job 
- Chose specific service or package
- Install 

Depending on specific service they are installed either on master node or workers nodes or even on entire cluster. 

For example, when chose to install PostgreSQL database, database server is installed on master node, while PostgreSQL client library on workers nodes. Such a behavior sometime is configurable through external service installation page.



