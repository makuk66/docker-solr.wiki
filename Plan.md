Plan:

- change the "Single-container SolrCloud" example to not have the prompt (see if `-f` works), and run it detached
- test with [the official java image](https://registry.hub.docker.com/_/java/) -- may not work because of the solr bin helper scripts
- otherwise create a makuk66/docker-oracle-java8
- it might be nice to create some wrapper scripts for the `/opt/solr/bin/solr start -f -z $ZK_PORT_2181_TCP_ADDR:$ZK_PORT_2181_TCP_PORT` bit
- we should have separate Dockerfiles so we can maintain multiple versions
- we should look at what it would take to become an official solr build for the registry