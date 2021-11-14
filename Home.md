Welcome to the B2CSM wiki!

## 1. Create docker swarm network

- 1.1 fully distributed architecture
```
docker swarm init --advertise-addr 10.102.2.54
```
> Note that `10.102.2.54` is the first node's IP address

- 1.2 create the overlay network
```
$ docker network create -d overlay --attachable b2csmnetwork
```
> Note that `b2csmnetwork` is the overlay network name

- 1.3 scp the generated result of how to join the swam (i.e., step 1.1) to other hosts and execute to join the swarm


## Pull docker images
docker pull bftsmart/fabric-tools:amd64-1.2.0
docker pull bftsmart/fabric-orderingnode:amd64-1.2.0
docker pull bftsmart/fabric-frontend:amd64-1.2.0

docker pull hyperledger/fabric-peer:amd64-1.2.0
docker pull hyperledger/fabric-ca:amd64-1.4.5 (tag as "latest")
docker pull hyperledger/fabric-ccenv:amd64-1.4.5 (tag as "latest")
docker pull hyperledger/fabric-couchdb:amd64-0.4.12 (tag as "latest")
docker pull hyperledger/fabric-baseos:amd64-0.4.10 (tag as "latest")



