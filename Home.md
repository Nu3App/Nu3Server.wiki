Por meio desta Wiki, você aprenderá a instalar e configurar seu ambiente para trabalhar com a parte servidora do Nu3.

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
Importe os projetos que compõe o servidor para o Eclipse. Após carregar todos os projetos, siga os passos abaixo.


## Configurar/Utilizar Tomcat7:

Com o Eclipse aberto, vá até a aba _Servers_ na parte inferior (caso não encontre a aba, vá em _Window > Show View > Servers_), clique com o botão direito na área em branco: _New > Server_.
Escolha o Tomcat v7.0 e navegue até a pasta que foi descompactado seu Tomcat7. Confirme (**OK**). Com isso, o Eclipse está configurado para usar o Tomcat.

## Configurar/Utilizar MongoDB:

  - Crie em qualquer local (ex: `C:\temp\`) uma pasta chamada 'mongo', e dentro dessa pasta crie outra chamada 'db'.

  - Abra o prompt de comando e acesse a pasta 'bin' contida no local onde descompactou o MongoDB. (ex: cd C:\local\da\pasta\mongodb\bin\`)

  - **(*)** Execute:  
  `mongod --dbpath C:\local\da\pasta\mongo\db\` (local da pasta que criou)

Abra outro prompt de comando, acesse a pasta bin novamente e execute:  
  `mongo.exe`

**I)** Criar usuário admin no mongodb  
```mongodb
  > use admin  
  > db.addUser("admin","nutri123")  
```
**II)** autenticar como admin e criar a o usuário no bd que armazenara as informações
```mongodb
  > db.auth("admin","nutri123")  
  > use nutridb  
  > db.addUser("nutri","nutripwd123")  
```
**III)** Após autenticar, 'reinicie' o prompt que está aberto o passo **(*)** e execute:  
  `mongod --dbpath C:\local\da\pasta\mongo\db\ --auth`


# Configurando no Ubuntu/Debian  
Estas configurações foram testadas em Ubuntu e Debian mas as diferenças com sistemas unix-like, se houverem, serão minimas.

## Instalar Ferramentas:

### Eclipse:
  - Fazer o download da versão mais atual do Eclipse IDE for Java EE Developers ([Página de download](https://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr2)).
  - Descompactar no diretório mais conveniente no seu ambiente de trabalho.
  - Por exemplo, em sistemas 64-bit:  

```
$ wget http://goo.gl/6DcGJm -O eclipse-jee-luna-SR2-linux-gtk-x86_64.tar.gz
$ tar -zxvf eclipse-jee-luna-SR2-linux-gtk-x86_64.tar.gz
```
### Tomcat
  - Fazer o download do Tomcat versão 7 ([Página de download](https://tomcat.apache.org/download-70.cgi)).
  - Descompactar no diretório mais conveniente no seu ambiente de trabalho.
  - Por exemplo, em sistemas 64-bit:  

```
$ wget http://goo.gl/jZltI1 -O apache-tomcat-7.0.61.tar.gz
$ tar -zxvf apache-tomcat-7.0.61.tar.gz
```
### MongoDB
  - Fazer o download da versão mais recente do MongoDB ([Página de download](https://www.mongodb.org/downloads)).
  - Descompactar no diretório mais conveniente no seu ambiente de trabalho.
  - Por exemplo, em sistemas 64-bit:  

```
$ wget https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-ubuntu1204-3.0.5.tgz
$ tar -zxvf mongodb-linux-x86_64-ubuntu1204-3.0.5.tgz
```

## Começando:  
Importe os projetos que compõe o servidor para o Eclipse. Após carregar todos os projetos, siga os passos abaixo.

## Configurações:
Considere que as pastas onde foram descompactados o Tomcat e o MongoDB são, respectivamente: `/home/user/tomcat/` e `/home/user/mongodb/`.

### Tomcat:
Com o Eclipse aberto, vá até a aba `Servers` na parte inferior clique com o botão direito na área em branco e selecione `New > Server`. Caso não encontre a aba, selecione `Window > Show View > Servers`.  
Escolha `Apache > Tomcat v7.0` e navegue até `/home/user/tomcat/`, que é a pasta onde o Tomcat foi descompactado . Confirme (**OK**). Selecione `Next` e selecione os projetos `nu3`, `nutri-rest-patient` e `nutri-rest-medic` para serem adicionados a este servidor. Selecione `Finish` e terá configurado o Eclipse para usar o Tomcat.

### MongoDB:
  - Crie no diretório de sua preferência uma pasta para "hospedar" o banco de dados. Para fins de exemplo será considerado o diretório `/db/`.
  - Em um terminal execute o [daemon](https://pt.wikipedia.org/wiki/Daemon_%28computa%C3%A7%C3%A3o%29) do MongoDB (que é o banco de dados propriamente dito) da seguinte forma:  
`$ /home/user/mongodb/bin/mongod --dbpath /db/`.  
**Não se assuste** com as mensagens, o banco demora um pouco para iniciar na primeira vez.
  - Em outro terminal execute o cliente do MongoDB (um programa que podemos usar para interagir com o banco) da seguinte forma: `$ /home/user/mongodb/bin/mongo`. Este terminal sera usado nos próximos passos onde é configurado o banco.
  - No terminal do MongoDB (passo anterior) crie o usuário admin, da seguinte forma:  

```
  > use admin  
  > db.createUser({user: "admin", pwd: "nutri123", roles:[]})
```
  - Faça login como o usuário recém criado e crie o usuário que sera usado pela aplicação para acessar o banco, da seguinte forma:

```
  > db.auth("admin","nutri123")  
  > use nutridb  
  > db.createUser({user: "nutri", pwd: "nutri123", roles:[]})
```

  - Termine o processo aberto no primeiro terminal (`Ctrl+C`) e inicie novamente, mas desta vez usando autenticação.  
`$ /home/user/mongodb/bin/mongod --dbpath /db/ --auth`

  - Depois de feitas estas configurações pode ligar/desligar o banco conforme for necessário. Não é necessário mante-lo em execução quando não estiver sendo usado.