Por meio deste Wiki, você aprenderá a instalar e configurar seu ambiente para trabalhar com a parte servidora do Nu3.

# Configurando no Windows

## Instalar Ferramentas:

### Eclipse:
	- Fazer download do Eclipse IDE for Java EE Developers
	- Descompactar a pasta em seu ambiente de trabalho

### Tomcat7:
	- Fazer download do Apache Tomcat7 (.zip). (https://tomcat.apache.org/download-70.cgi)
	- Descompactar em qualquer pasta

### MongoDB:
	- Fazer download do MongoDB (.zip). (https://www.mongodb.org/downloads)
	- Descompactar em qualquer pasta.

## Começando:

Importe o projeto do servidor para o Eclipse. Após carregar todo o projeto, siga os passos abaixo.


## Configurar/Utilizar Tomcat7:

Com o Eclipse aberto, vá até a aba 'Servers' na parte inferior (caso não encontre a aba, vá em _Window > Show View > Servers_), clique com o botão direito na área em branco: _New > Server_.
Escolha o Tomcat v7.0 e navegue até a pasta que foi descompactado seu Tomcat7. Confirme (**OK**). Com isso, o Tomcat7 está configurado no Eclipse.

## Configurar/Utilizar MongoDB:

Crie em qualquer local (ex: C:\temp\) uma pasta chamada 'mongo', e dentro dessa pasta crie outra chamada 'db'.

Abra o prompt de comando e acesse a pasta 'bin' contida no local onde descompactou o MongoDB. (ex: cd C:\local\da\pasta\mongodb\bin\)

**(*)** Execute:
	mongod --dbpath C:\local\da\pasta\mongo\db\ (local da pasta que criou)

Abra outro prompt de comando, acesse a pasta bin novamente e execute:
	mongo.exe

**I)** Criar usuario admin no mongodb  
	> use admin
	> db.addUser("admin","nutri123")

**II)** autenticar como admin e criar a o usuario no bd que armazenara as informacoes  
	> db.auth("admin","nutri123")
	> use nutridb
	> db.addUser("nutri","nutripwd123")

**III)** Após autenticar, 'reinicie' o prompt que está aberto o passo (*) e execute:  
	mongod --dbpath C:\local\da\pasta\mongo\db\ (local da pasta que criou) --auth

