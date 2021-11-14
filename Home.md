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

3.5 copy config directory to each material directory
> config directory location: (in https://github.com/bft-smart/fabric-orderingservice.git)  

3.6 edit `config/hosts.config` file with the IDs, IP address, and ports of each host running an ordering node. E.g.,
```
0 0.orderer.b2csm 11000
1 1.orderer.b2csm 11000
2 2.orderer.b2csm 11000
3 3.orderer.b2csm 11000
```

3.7 edit the GENESIS and MSPID parameters at the `<type>_material/config/node.config` file. GENESIS should be the path to the genesis block within the container. MSPID should be set to `OrderingNodes` at the ordering nodes, and `Frontends` at the frontends.
```
# In orderingnode_material:
GENESIS=/bft-config/channel-artifacts/genesis.block
MSPID=OrderingNodes
# In frontend_material:
GENESIS=/bft-config/channel-artifacts/genesis.block
MSPID=Frontends
# the RECEIVERS parameter should be correspond to Orderer->Addresses parameter in the configtx.yaml file
RECEIVERS=1000,2000
```

3.8 edit in `orderingnode_material/config/system.config` file
```
system.communication.defaultkeys = false
system.servers.num = 4
system.servers.f = 1
system.initial.view = 0,1,2,3
system.bft = true
```

3.9 place the private key for the frontend and ordering node, as well as certificates for both ordering nodes and frontends at `<type>_material/config/keys`. Rename each certificate generated with crptogen to `cert<ID>.pem`, and the private key to `keystore.pem`
```
# For certs:
#!/bin/bash
## ordering nodes
cp crypto-config/ordererOrganizations/orderer.b2csm/orderers/0.orderer.b2csm/msp/signcerts/0.orderer.b2csm-cert.pem ./orderingnode_material/config/keys/
cp crypto-config/ordererOrganizations/orderer.b2csm/orderers/1.orderer.b2csm/msp/signcerts/1.orderer.b2csm-cert.pem ./orderingnode_material/config/keys/
cp crypto-config/ordererOrganizations/orderer.b2csm/orderers/2.orderer.b2csm/msp/signcerts/2.orderer.b2csm-cert.pem ./orderingnode_material/config/keys/
cp crypto-config/ordererOrganizations/orderer.b2csm/orderers/3.orderer.b2csm/msp/signcerts/3.orderer.b2csm-cert.pem ./orderingnode_material/config/keys/
mv orderingnode_material/config/keys/0.orderer.b2csm-cert.pem orderingnode_material/config/keys/cert0.pem
mv orderingnode_material/config/keys/1.orderer.b2csm-cert.pem orderingnode_material/config/keys/cert1.pem
mv orderingnode_material/config/keys/2.orderer.b2csm-cert.pem orderingnode_material/config/keys/cert2.pem
mv orderingnode_material/config/keys/3.orderer.b2csm-cert.pem orderingnode_material/config/keys/cert3.pem
## frontends
cp crypto-config/ordererOrganizations/frontend.b2csm/orderers/1000.frontend.b2csm/msp/signcerts/1000.frontend.b2csm-cert.pem orderingnode_material/config/keys/
cp crypto-config/ordererOrganizations/frontend.b2csm/orderers/2000.frontend.b2csm/msp/signcerts/2000.frontend.b2csm-cert.pem orderingnode_material/config/keys/
cp crypto-config/ordererOrganizations/frontend.b2csm/orderers/3000.frontend.b2csm/msp/signcerts/3000.frontend.b2csm-cert.pem orderingnode_material/config/keys/
mv orderingnode_material/config/keys/1000.frontend.b2csm-cert.pem orderingnode_material/config/keys/cert1000.pem
mv orderingnode_material/config/keys/2000.frontend.b2csm-cert.pem orderingnode_material/config/keys/cert2000.pem
mv orderingnode_material/config/keys/3000.frontend.b2csm-cert.pem orderingnode_material/config/keys/cert3000.pem
## private key, it should be operated on each node, so the private key is corresponding to each public key on each node
```

3.10 scp all these configurations (i.e., the whole directory) to all other peer nodes
```
scp -r $(pwd) username@peer-ip-address:/tmp/
```

3.11 on each node (including orders and frontends): private key should be renamed on each node corresponding to its public key

```
# for example, for 0.orderer.b2csm:
cp crypto-config/ordererOrganizations/orderer.b2csm/orderers/0.orderer.b2csm/msp/keystore/xx_sk ./orderingnode_material/config/keys/  
mv ./orderingnode_material/config/keys/xx_sk ./orderingnode_material/config/keys/keystore.pem
```

```
> # Note: two main different configuration between ordering nodes and frontends:  
> (1) MSPID: `OrdererMSP` ("MSP OrderingNodes is unknown", must match with the MSP ID (not name) in `configtx.yaml`) vs. `Frontends`  
> (2) keystore.pem
> For ordering_materials: crypto-config/ordererOrganizations/orderer.b2csm/orderers/0.orderer.b2csm/msp/keystore/xx_sk  
> For frontend_material: /crypto-config/ordererOrganizations/frontend.b2csm/orderers/1000.frontend.b2csm/msp/keystore/xx_sk  
> For peer_material: /crypto-config/peerOrganizations/ent1.b2csm/peers/0.peer.ent1.b2csm/msp/keystore/xx_sk  
```

```
> For CA (ent1ca.sh):
/crypto-config/peerOrganizations/ent1.b2csm/ca/xx_sk
```

```
> For `network-config.json`:
adminPrivateKey: /crypto-config/peerOrganizations/ent1.b2csm/users/Admin@ent1.b2csm/msp/keystore/"------BEGIN PRIVATE KEY-------\nMI.....-------END PRIVATE KEY--------"
signCert: src/main/resources/fabric/b2csm/crypto-config/peerOrganizations/ent1.b2csm/users/Admin@ent1.b2csm/msp/signcerts/Admin@ent1.b2csm-cert.pem
```

## 4. Scale to more nodes (tolerating more faulty nodes)
- Configure the `crypto-config.yaml` to enable various configuration, i.e., multiple enterprises/organizations, or more orderers, peers
- restart from the priori step 3 to run the whole b2cssm network

## 5. Run the B2CSM network
> this is elaborated in the `README.md` page
