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

**6- Colocando a aplicação para rodar - donet run**

Com o nosso projeto aberto no visual studio code, clicamos em Terminal > Novo Terminal

![image](https://user-images.githubusercontent.com/30876148/204798982-83bc07f5-afe1-4a88-9606-79fa4625185a.png)

![image](https://user-images.githubusercontent.com/30876148/204799071-ffd7ead3-8510-48da-94fe-68dde5499151.png)

Neste terminal iremos entrar dentro do diretório **server**.

1. _cd server_

Agora, colocaremos nossa aplicação para rodar com o comando dotnet run.

1. _donet run_
ou
1. _sudo donet run_

![image](https://user-images.githubusercontent.com/30876148/204799588-d54eb2bf-5c99-4c8a-a612-1e5090fd91bb.png)

Será montado um servidor web temporário (enquanto a aplicação estiver rodando).
Note que foram gerados duas formas de acesso, https e http e com portas diferentes.

![image](https://user-images.githubusercontent.com/30876148/204800258-25b0cb0e-679c-4129-b002-e7bc761ddbcc.png)

Se colocarmos o endereço ip do servidor com a porta, não teremos nenhum resultado, pois, a aplicação em c#, precisa dos parametros para aplicar a alteração do ifconfig do servidor. Vamos ao exemplo.

Bom, na imagem podemos ver que temos uma interface (eth0) , um endereço ip (192.168.0.218) e uma mascara (255.255.255.0).
A ferramenta abordada atenderá de forma simples um modo de criarmos alias para interface que escolhermos (de acordo com o servidor) no frontend.

![image](https://user-images.githubusercontent.com/30876148/204800892-02321f8f-2313-44a3-9c9d-be1d81f62a19.png)

Para saber se está funcionando nossa ferramenta, vamos adicionar uma alias através de uma URL, segue:

**http://192.168.0.218:5235/configura/eth0/10/10.1.1.254/255.255.255.0**
 
Para clarear o entendimento:

* Host do servidor: http://192.168.0.218:5235/configura/
* Interface: eth0
* Alias: 10
* Endreço IP:10.1.1.254
* Mascara: 255.255.255.0

No navegador o resultado será este:

![image](https://user-images.githubusercontent.com/30876148/204804026-71589505-d1f7-4590-8c82-05e3c47aac19.png)

Neste momento já teremos os valores que o script citado no item 4.4 precisa para ser executado. Este é o resultado quando verificamos no terminal com o comando:

1._sudo ifconfig_

![image](https://user-images.githubusercontent.com/30876148/204804625-0a0508c6-8e4f-4969-8cba-1ae9c38c5541.png)

Até aqui, estamos testando tudo localmente.
Lembrando que para funcionar tudo funcionar, precisamos:

* Colocar diretórios sem seus lugares;
* Rodar a aplicação com o comando _sudo dotnet run_;
* Testar a url citada acima (Neste material, estamos considerando a porta http);
* Verificar no terminal do linux se o script foi executado e adicionado o alias configurado com o comando _ifconfig_

Se até aqui, tudo estiver certo, iremos partir para o configuração do Heroku, que nos permitirá fazer essa configuração de qualquer lugar.


**6 - Configurando o Heruko**

Para configurações do Heruko, usamos este material de referência [Integrando Heroku e GitHub](https://github.com/fabianocostateixeira/eletricalc/wiki/INTEGRANDO-HEROKU-E-GITHUB). 
No Heroku, apontaremos o nosso respositório do github que contem apenas a parte do frontend da nossa aplicação, **a pasta Web**.
Em nosso servidor, permanecerá **a pasta Server**.
Uma observação importante é que, toda vez que fizermos alguma alteração em nosso repositório no git que impacte na aplicação, precisaremos fazer um novo deploy no heroku:

![image](https://user-images.githubusercontent.com/30876148/204808069-0c46c4d3-27f9-43d7-bdce-2e524dcfb7ea.png)

Acima, podemos ver o campo **Choose a branch to deploy**, este campo vai de acordo com o repositório git. Podendo ser Main, Master.. Neste caso, Master.

Para este laboratório foi gerado a url: [https://configura-lab.herokuapp.com/](https://configura-lab.herokuapp.com/) e, abrindo ela teremos acesso ao frontend da aplicação.

**7 - Alterando o arquivo java no GitHub**

Dentro do arquivo "projetoPuc/scripts/**java.js**", podemos obter um parâmetro muito importante a respeito de como funciona a estrutura do sistema.
Logo na primeira linha: 
* **var url = "http://seu_endreço_up_público:8585"**;

![image](https://user-images.githubusercontent.com/30876148/204809940-4ad34459-2119-4a9a-ac7f-a17c8aa9865e.png)

É neste campo que devemos alterar o endereço ip, seja ele fixo (o que é o melhor dos mundos); ou outras soluções como dyndns ou no-ip. Verificar o endereço ip em: [https://meuip.com.br/](https://meuip.com.br/)
**É muito importante dizer que, após fazer essa alterações você precisará voltar no Heroku e fazer um novo deploy, como já mencionado anteriormente.**

**8 - Redirecionamento de Portas**

Por fim, isso tudo feito acima, não irá funcionar sem um redirecionamento de portas. Parceba que, no arquivo java estamos usando a porta 8585. No seu roteador deve ser feito um redicionamento conforme leitura. Isso pode mudar de roteador para roteador, então, busque na internet como fazer este procedimento em seu router.

**A solicitação que vier na porta 8585, deve ser redirecionada para a porta 5235 (que é a porta da aplicação).**

Novamente para clarear o entendimento, o resultado seria algo assim, caso tudo esteja certo:

**http://seu_ip_publico:5235/configura/eth0/20/192.168.20.254/255.255.255.0**
 
* Host do servidor: http://seu_ip_publico:5235/configura/
* Interface: eth0
* Alias: 20
* Endreço IP: 192.168.20.254
* Mascara: 255.255.255.0

Então teremos resultado:

![image](https://user-images.githubusercontent.com/30876148/204814978-eb4d9035-6b1a-4a4e-b441-9f13b8aebae6.png)


![image](https://user-images.githubusercontent.com/30876148/204814767-e6537a7a-323c-43df-bda1-86e87769d844.png)

# **9- Testando a aplicação com URL do Heroku**

Acessamos a url [https://configura-lab.herokuapp.com/](https://configura-lab.herokuapp.com/) para configuramos um novo gateway através de uma interface amigável, o frontend.

Vamos aplicar o seguinte cenário:

![image](https://user-images.githubusercontent.com/30876148/204816807-7b2855d8-b236-467a-9dee-09e4ee18f96f.png)

![image](https://user-images.githubusercontent.com/30876148/204816947-54f15549-af53-414e-a365-379728b2350b.png)

Por fim, segue o resultado no servidor:

![image](https://user-images.githubusercontent.com/30876148/204817164-be308c09-fd12-4d01-b9a4-4b500bbbaf4c.png)


É isso. Esperamos que este material consiga ajudar a todos de alguma maneira.
