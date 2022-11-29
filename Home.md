#  Introdução

O material disponibilizado foi testado em ambiente virtualizado com sistema operacional Linux. Para estes testes, usamos a distro do Linux Mint, que atualmente se encontra na versão 21. Por ser derivada do Debian, é possível que que esta aplicação funcione também com sistemas da mesma familia.
O intuito da aplicação é facilitar a vida de qualquer usuário que precise de forma remota, configurar um laboratório com multiplos gateways. 
Isso é possível usando alias, que será brevemente explicada. É importante mecionar que, entendemos que  o usuário que usar essa ferramenta tem conhecimento mínimo de internet e rede de computadores.

# Dependências

 Bom, após instalar o seu servidor, a primeira coisa a se fazer é clonar ou fazer o download deste respositório. Mas, para que tudo fucione como previsto, devemos instalar alguns pacotes que foram utilizados neste laboratório.

1- **Precisamos instalar o pacote dotnet, que para esta ferramenta usamos a versão 6.0.**

1. _sudo apt-get install dotnet-runtime-6.0 -y_
1. _sudo apt-get install aspnetcore-runtime-6.0 -y_
1. _sudo apt-get install dotnet6 -t_


**2- Instale o editor de texto de sua prefência.**
1. _sudo apt-get install vim -y_

**3- Baixe e instale o editor de códigos [Visual Studio Code](https://code.visualstudio.com/Download)**. No meu caso, baixei para a pasta Downloads. Para instalar digite:

1. _sudo dpkg -i e o "nome do pacote.deb"_

**4- Organizando o diretório**

Neste laboratório, nós movemos a pasta projetoPUC para  /home/projeto/.

![image](https://user-images.githubusercontent.com/30876148/204548237-c6c366cd-34da-412e-8f90-54ff0bbb52cc.png)

Dentro do diretório **projetoPUC** temos os diretórios que fazem parte da aplicação, cada um com sua devida importância.

![image](https://user-images.githubusercontent.com/30876148/204548485-eced073d-a510-434f-9ea5-8d7c9bd91299.png)





Dentro do arquivo "projetoPuc/scripts/**java.js**", podemos obter um parâmetro muito importante a respeito de como funciona a estrutura do sistema.