Welcome to the B2CSM wiki!

## 1. Create docker swarm network

1.1 fully distributed architecture
```
docker swarm init --advertise-addr 10.102.2.54
```
> Note that `10.102.2.54` is the first node's IP address

1.2 create the overlay network
```
$ docker network create -d overlay --attachable b2csmnetwork
```
> Note that `b2csmnetwork` is the overlay network name

1.3 scp the generated result of how to join the swam (i.e., step 1.1) to other hosts and execute to join the swarm


## 2. Pull docker images
docker pull bftsmart/fabric-tools:amd64-1.2.0
docker pull bftsmart/fabric-orderingnode:amd64-1.2.0
docker pull bftsmart/fabric-frontend:amd64-1.2.0

docker pull hyperledger/fabric-peer:amd64-1.2.0
docker pull hyperledger/fabric-ca:amd64-1.4.5 (tag as "latest")
docker pull hyperledger/fabric-ccenv:amd64-1.4.5 (tag as "latest")
docker pull hyperledger/fabric-couchdb:amd64-0.4.12 (tag as "latest")
docker pull hyperledger/fabric-baseos:amd64-0.4.10 (tag as "latest")

## 3. Initialize the configurations
3.1 enter into bftsmart/fabric-tools container, once exit, this container is removed automatically
```
docker run -i -t --rm -v $(pwd):/home/ bftsmart/fabric-tools:amd64-1.2.0
```

3.2 enter into /home and generate crypto materials
```
cryptogen generate --config=./crypto-config.yaml
```
3.3 using configtx.yaml file to generate the genesis block
```
export FABRIC_CFG_PATH=$PWD  
configtxgen -profile B2CSMGenesis -outputBlock ./channel-artifacts/genesis.block
```
> 2019-06-02 18:13:59.756 UTC [msp] getMspConfig -> INFO 002 Loading NodeOUs  
> 2019-06-02 18:13:59.756 UTC [msp] getMspConfig -> INFO 003 Loading NodeOUs  
> 2019-06-02 18:13:59.756 UTC [common/tools/configtxgen] doOutputBlock -> INFO 004 Generating genesis block  
> 2019-06-02 18:13:59.757 UTC [common/tools/configtxgen] doOutputBlock -> INFO 005 Writing genesis block  

3.4 create materials directory for different roles
```
sudo mkdir cli_material
sudo mkdir frontend_material
sudo mkdir orderingnode_material
sudo mkdir peer_material
```
> No need if exist
