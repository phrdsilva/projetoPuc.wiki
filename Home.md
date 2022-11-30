#  Introdução

O material disponibilizado foi testado em ambiente virtualizado com sistema operacional Linux. Para estes testes, usamos a distro do Linux Mint, que atualmente se encontra na versão 21. Por ser derivada do Debian, é possível que que esta aplicação funcione também com sistemas da mesma familia.
O intuito da aplicação é facilitar a vida de qualquer usuário que precise de forma remota, configurar um laboratório com multiplos gateways. 
Isso é possível usando alias, que será brevemente explicada. É importante mecionar que, entendemos que  o usuário que usar essa ferramenta tem conhecimento mínimo de internet e rede de computadores.

# Dependências

 Bom, após instalar o seu servidor, a primeira coisa a se fazer é clonar ou fazer o download deste respositório. Mas, para que tudo fucione como previsto, devemos instalar alguns pacotes que foram utilizados neste laboratório.

**1- Precisamos instalar o pacote dotnet, que para esta ferramenta usamos a versão 6.0.**

1. _sudo apt-get install dotnet-runtime-6.0 -y_
1. _sudo apt-get install aspnetcore-runtime-6.0 -y_
1. _sudo apt-get install dotnet6 -t_


**2- Instale o editor de texto de sua prefência.**
1. _sudo apt-get install vim -y_

**3- Baixe e instale o editor de códigos [Visual Studio Code](https://code.visualstudio.com/Download)**. No meu caso, baixei para a pasta Downloads. Para instalar digite:

1. _cd /home/projeto/Downloads_
2. _sudo dpkg -i code_1.73.1-1667967334_amd64.deb_

# Diretórios

**4- Explicando e organizando os diretórios**

Neste laboratório, nós movemos a pasta projetoPUC para  /home/projeto/.

![image](https://user-images.githubusercontent.com/30876148/204548237-c6c366cd-34da-412e-8f90-54ff0bbb52cc.png)

Dentro do diretório **projetoPUC** temos os diretórios que fazem parte da aplicação, cada um com sua devida importância.

![image](https://user-images.githubusercontent.com/30876148/204548485-eced073d-a510-434f-9ea5-8d7c9bd91299.png)

**4.1- Pasta Server**

Nesta pasta encontra-se todo o funcionamento do programa, é ele o responsavel pelo resultado final da ferramenta:
![image](https://user-images.githubusercontent.com/30876148/204611077-b34a4d9e-9e79-4b3c-8d3e-e98afdd2220e.png)

É neste arquivo (program.cs) que podemos alterar os diretórios de funcionamento do programa! É nele que definimos de onde os scripts usados nesta aplicação serão executados.

**4.2- Pasta Scripts**

Neste diretório é armazenado o/ou scripts que serão usados durante o funcionamento da ferramenta.

**4.3- Pasta Web**

Nesta pasta está configurado a parte do frontend da aplicação, nós iremos subir este contúdo na plataforma Heroku, que nos dará a possibilidade de hospedagem gratuita e nos permitirá a configuração do servidor que estamos abordando de qualquer lugar. Isso será abordado mais adiante.

![image](https://user-images.githubusercontent.com/30876148/204789928-8bef36f1-8bfd-4414-98cd-e1ae81a440c5.png)


**4.4- Scripts exec.sh**

Este simples script é o responsável por capturar os valores digitamos no frontend da aplicação, armazenar seus valores nas variáveis e ainda executar o comando para adição de um novo gateway.

![image](https://user-images.githubusercontent.com/30876148/204796109-8d8a0247-9468-4a77-9138-f07c207be2d2.png)


Como podemos ver, temos duas frentes! Uma que ficará no servidor e outra que iremos hospedar gratuitamente na plataforma [Heroku](https://heroku.com/)

Segue o link para o download de todas as pastas: [ProjetoPuc - Configura Lab](https://drive.google.com/file/d/1UAe6p5OICqaibZLyNVvldxJlakpqdZLV/view?usp=sharing), é necessário fazer a solicitação de acesso.

# Mãos à obra
Uma vez, que tudo acima ficou entendido e todas os diretórios no seus respectivos lugares conforme este material, ao final, teremos o resultado esperado.

**5. - Configurando o Heruko**
Para configurações do Heruko, usamos este material de referência [Integrando Heroku e GitHub](https://github.com/fabianocostateixeira/eletricalc/wiki/INTEGRANDO-HEROKU-E-GITHUB). 
No Heroku, apontaremos o nosso respositório do github que contem apenas a parte do frontend da nossa aplicação, **a pasta Web**.
Em nosso servidor, permanecerá a pasta Server.

Dentro do arquivo "projetoPuc/scripts/**java.js**", podemos obter um parâmetro muito importante a respeito de como funciona a estrutura do sistema.