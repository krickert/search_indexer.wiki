The following external servers are required for this to work:
* Solr 9.0.0, running in cloud mode
* Confluent Platform 
* JDK (I'm using 19 for now)
* Docker

For now we're going to do this development in docker.  You can install any of the above in anyway you feel fit, but if you have docker, this would be helpful.

For convenience, this project does come with a script in src/main/bash called `docker_install_all_deps.sh`. Please review before running, and use at your own risk.

# Installing solr 9
This app does have a solr installer, but I'm probably going to delete it in favor of using docker.

To install solr via docker:
`docker run -d -p 8983:8983 --name my_solr solr solr-precreate wikipedia_en  `

test by going to:
http://localhost:8983

Please note: we have to still secure solr to get open NLP configuration working right.

# installing confluent platform
The app takes advantage of kafka with the schema registry.  So to install it:
`mkdir confluent_docker
curl --silent --output docker-compose.yml \\n  https://raw.githubusercontent.com/confluentinc/cp-all-in-one/7.2.2-post/cp-all-in-one/docker-compose.yml
docker up`

Test by going to:
http://localhost:9021/clusters
