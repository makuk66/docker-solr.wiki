Plan:

- change the "Single-container SolrCloud" example to not have the prompt (see if `-f` works), and run it detached. Done
- test with [the official java image](https://registry.hub.docker.com/_/java/) -- may not work because of the solr bin helper scripts. Tested single node, and single server, and distributed; appears to work.
- otherwise create a makuk66/docker-oracle-java8. Not needed
- it might be nice to create some wrapper scripts for the `/opt/solr/bin/solr start -f -z $ZK_PORT_2181_TCP_ADDR:$ZK_PORT_2181_TCP_PORT` bit. Then again, perhaps that's just more opaque and confusing.
- we should have separate Dockerfiles so we can maintain multiple versions. That will require version-specific instructions too.
- we should look at what it would take to become an official solr build for the registry. See [guidelines](https://docs.docker.com/docker-hub/official_repos/)