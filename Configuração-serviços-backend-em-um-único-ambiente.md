# Passo a passo de como rodar os serviços mase, em uma única instancia (ambiente)

1. Prepare um ambiente para executar os serviços (local, ou na cloud), com no mínimo 10 GB de armazenamento e 4 GB de RAM e com um sistema operacional seja linux-based (Ubuntu, CentOS, Fedora, etc).
1. Instale o [Git](https://git-scm.com/) em seu ambiente.
1. Instale o [Docker](https://www.docker.com/) em seu ambiente.
1. Instale o [Docker Compose](https://docs.docker.com/compose/) em seu ambiente.
1. Clone o repositório [mase](https://github.com/AGES-PUCRS/mase) central.
1. Dentro da pasta raiz (/mase) execute os seguintes comandos:

   git submodule update --recursive --init

   git submodule foreach git checkout master

   git submodule foreach git pull origin master
1. Execute o comando docker-compose up e aguarde (a execução pode demorar).
1. Pronto, seus serviços estarão disponíveis nas portas presentes neste [documento](https://github.com/AGES-PUCRS/mase/wiki/Acesso-aos-servi%C3%A7os-de-backend-(Mase-REST-APIs)) (a url base deve divergir de acordo com o ambiente).




