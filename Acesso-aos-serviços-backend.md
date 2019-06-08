### Acesso serviços backend na amazon


* **URL BASE**: ec2-3-17-26-1.us-east-2.compute.amazonaws.com

* **Porta 8080** -> Mase User Serice
* **Porta 8081** -> Mase Plan Service
* **Porta 8082** -> Mase Disaster Service

sudo docker run -d network="host" [serviceImageName]
