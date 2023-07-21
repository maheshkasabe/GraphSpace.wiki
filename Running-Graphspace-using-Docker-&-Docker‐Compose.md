In order to run graphspace locally using docker you need to install docker & docker-compose in your local machine. before running the docker-compose file make sure you have a docker version >= 20.10.21 & docker-compose version >= 1.25.0. The following instructions should apply to computers running a version of the Linux or OS X operating systems. 

1. Download the GraphSpace code by running git clone https://github.com/Murali-group/GraphSpace.git or by downloading the latest release: https://github.com/Murali-group/GraphSpace/releases.
2. Visit the GraphSpace directory: `cd GraphSpace`
3. Now run the command: `docker-compose -f docker-compose.yaml up --build ` (before running this command make sure you don't have any local  docker container running with postgres on same port as `5432`)
4. Once the docker-compose succesfully builds all the images open your browser and visit `0.0.0.0:8000`


In case if the user, developer wants to run the graphspace image using Docker locally (for testing purposes) without using docker-compose file make sure to follow the below commands and instructions to create and run the docker image! 

1. Create the docker network intially: `docker network create graphspace_network`
2. Pull the postgres, elasticsearch images & build the graphspace container: 
```
docker pull postgres:9.6
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.5.2

docker build -t graphspace .   
```
3. Now run the postgres image with environment variables as shown here: 
```
docker run -d --name db -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=graphspace --network graphspace_network postgres:9.6
```
4. Now Create extensions inside our postgres docker container: 
```
docker exec -it db psql -U postgres graphspace

CREATE EXTENSION IF NOT EXISTS "pg_trgm";
CREATE EXTENSION IF NOT EXISTS "btree_gin";
```
5. Now up the elasticsearch container using following command: `docker run -d --name elasticsearch -p 9200:9200 --network graphspace_network docker.elastic.co/elasticsearch/elasticsearch:7.5.2`

6. At last we are ready to run our Graphspace container: `docker run -d --name graphspace_container --network graphspace_network graphspace`