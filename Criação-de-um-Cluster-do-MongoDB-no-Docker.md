
<!--Iniciar os contêiner-->

docker run -d --rm -p 27018:27017 --name mongo20 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo20

docker run -d --rm -p 27019:27017 --name mongo30 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo30

docker run -d --rm -p 27020:27017 --name mongo40 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo40

docker run -d --rm -p 27021:27017 --name mongo50 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo50

docker run -d --rm -p 27022:27017 --name mongo60 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo60

<!-- Comando para entrar no mongosh do container mongo40 -->

docker exec -it mongo40 mongosh

<!-- Verificar o contêiner esta sendo executado -->

db.runCommand ({hello:1})

<!-- Salvando o "Connection To" para usar depois no MongoDB -->

mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=2000&appName=mongosh+2.4.2

<!-- Criação dos Conjuto de Replicas -->

rs.initiate ({ _id: "myReplicaSet", members:[{_id:0, host: "mongo40"}, {_id:1, host: "mongo20"}, {_id:3, host: "mongo30"}, {_id:4, host: "mongo60"}, {_id:5, host: "mongo50"}]})

<!-- Mostra o Status dos Conjunto de Replicas -->

docker exec -it mongo20 mongosh --eval "rs.status()"

<!-- Verificar Qual No esta Conectado -->

rs.isMaster().primary

<!-- Comando de Inserção de Dados -->

use CorporeSystem

db.cliente.insertOne({codigo:1, nome: "Ana Maria"});
db.cliente.insertOne({codigo:2, nome: "Maria Jose"});
db.cliente.insertOne({codigo:3, nome: "Jose Silva"});
db.cliente.insertOne({codigo:4, nome: "Luis Souza"});
db.cliente.insertOne({codigo:5, nome: "Fernanda Silva"});

db.cliente.find()

<!-- Comandos para dar um Stop no contêiner -->

docker stop mongo60

docker stop mongo30

docker stop mongo40

<!-- Comandos para Subir os contêiner Parados -->

docker run -d --rm -p 27020:27017 --name mongo40 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo40

docker run -d --rm -p 27019:27017 --name mongo30 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo30

docker run -d --rm -p 27022:27017 --name mongo60 --network mongoCluster mongodb/mongodb-community-server:latest --replSet myReplicaSet --bind_ip localhost,mongo60
