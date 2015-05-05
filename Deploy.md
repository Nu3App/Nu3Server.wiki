# Deploy
Deploy é como é chamado o processo de levar um projeto do ambiente de desenvolvimento para o ambiente de produção. É importante enfatizar que isto só deve ser feito quando o projeto já foi devidamente testado e, portanto, está num estado considerado estável. A seguir são descritos os passos do deploy de qualquer parte do servidor do projeto Nu3.

## Considerações
Será considerado que o leitor desta wiki já tem o ambiente de desenvolvimento devidamente instalado e configurado assim como chaves de acesso via SSH ao servidor onde esta hospedado o Nu3.

## SSH
Uma vez conectado à VPN onde esta o servidor basta usar o comando `ssh seu_usuario@ip_servidor` a senha e o IP do servidor lhe serão fornecidos, assim como o acesso à VPN.

## Geração do _war_
O Tomcat (servidor web no qual entregamos a aplicação) espera receber um arquivo do tipo _war_ para que possa executar as aplicações. Assim, é importante saber gerar tais arquivos a partir dos códigos fonte com facilidade.  
Para tanto, com o eclipse aberto, siga os passos abaixo.
  - Clique com o botão direito do mouse no projeto que deseja fazer o deploy e selecione `Export > WAR file`. Caso esta opção não apareça selecione `Export > Export` e busque pelo termo `WAR file`.
  - Será aberta uma janela onde deve-se selecionar o destino onde salvar o arquivo. Não faz diferença onde foi salvo mas, para exemplificar, assuma que o arquivo foi salvo em `/home/user/projeto.war`.

## Transferência do arquivo
Para transferir a aplicação para o servidor pode-se usar a ferramenta de linha de comando `scp`. Outras podem ser usadas desde que cumpram o seu objetivo. O seguinte comando ilustra a transferência do arquivo para sua pasta pessoal no servidor: `$ scp /home/user/projeto.war seu_usuario@ip_servidor:~`.

## Entrega do projeto
Os projetos já em execução no servidor ficam hospedados em `/root/nu3/apache-tomcat-8.0.20/webapps`. Para evitar corromper dados dos projetos em execução é necessário desligar o Tomcat antes de fazermos alterações. Para fazê-lo execute `# /root/nu3/apache-tomcat-8.0.20/bin/shutdown.sh`.  
Se o projeto que esta sendo entregue já tem uma versão em produção será necessário trocá-la pela versão que esta sendo entregue. Neste caso remova os arquivos relativos ao projeto com o comando:  
`# rm -r /root/nu3/apache-tomcat-8.0.20/webapps/projeto.war /root/nu3/apache-tomcat-8.0.20/webapps/projeto/`  
(**tenha uma cópia do arquivo _war_ antigo caso algo dê errado e seja necessário voltar para a versão anterior**).  
Copie o arquivo _war_ para dentro da pasta de webapps com o comando, por exemplo:  
`# cp /home/user/projeto.war /root/nu3/apache-tomcat-8.0.20/webapps/`  
e inicie o servidor executando:  
`# /root/nu3/apache-tomcat-8.0.20/bin/startup.sh`.