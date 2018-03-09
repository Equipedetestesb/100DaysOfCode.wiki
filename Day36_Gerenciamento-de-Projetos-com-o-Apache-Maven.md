Neste tópico será apresentada uma ferramenta capaz de gerir a compilação, o relatório e a documentação de um projeto de uma informação central. Tal ferramenta é o Apache Maven, que tem como objetivo auxiliar no processo de gerenciamento de dependências e no de build. Para inciar a utilização do Maven basta realizar a sua instalação através do site maven.apache.org/download.cgi, depois de ter feito isso, é só digitar mvn [target] na linha de comando. Alguns sistemas operacionais já te oferecem essa instalação através do macport ou apt-get. 
A unidade básica de configuração do Maven é um arquivo chamado pom.xml, que deve ficar na raiz do projeto. Ele é um arquivo conhecido como Project Object Model: lá serão declaradas a estrutura, dependências e características do projeto. O pom.xml deve estar localizado na raiz do projeto para poder chamar as targets de build do mesmo. O menor arquivo pom.xml válido é o seguinte:

< project >

  < modelVersion >4.0.0< /modelVersion >

  < groupId >br.com.equipebope< /groupId >

  < artifactId >teste< /artifactId > 

  < version >1.0< /version >

< /project >

Que contém apenas a identificação do projeto, e uma informação a mais: modelVersion, que é a identificação da versão do arquivo pom.xml e deve ser sempre 4.0.0. A identificação do projeto consiste em três informações:

groupId: um identificador da empresa/grupo ao qual o projeto pertence. Geralmente o nome do site da empresa/grupo ao contrário. Ex: br.com.grupobope.
artifactId: o nome do projeto. Ex: teste.
version: a versão atual do projeto. Ex: 1.0-SNAPSHOT.

O gerenciamento de dependências é feito através da manipulação do arquivo pom, onde ao dizer que bope1j 1.2.15 é uma dependência da sua aplicação é só acrescentar no seu pom as linhas:

< project >

...

  < dependencies >

    < dependency >

      < groupId >bope1j< /groupId >

      < artifactId >bope1j< /artifactId >

      < version >1.2.15< /version >

    < /dependency >

  < /dependencies >

...

< /project >

Quando necessário, o Maven vai baixar pra você o jar do bope1j 1.2.15, e todas as suas dependências, e vai colocá-las no classpath da sua aplicação durante os builds, testes, etc. Ou seja, você não precisa mais entrar no site do bope1j, baixar um zip com vários jars e ter que procurar quais jars devem ser colocados no classpath!

No Repositório de Bibliotecas do Maven (mvnrepository.com) você encontra os jars que pode colocar como dependência do seu projeto, e o pedaço de xml que deve copiar e colar dentro da tag dependencies do seu pom para incluir essas bibliotecas.
Todos os jars baixados pelo Maven são guardados na pasta repository dentro da M2_HOME que você configurou quando instalou o Maven. Assim, se mais de um projeto seu depende do mesmo jar, ele não é baixado de novo. Além dos principais targets do Maven, você pode executar targets de plugins, só precisa digitar na linha de comando:

mvn [nomedoplugin]:[target]

E então o Maven baixa o plugin, se necessário, e executa a target pra você. Existe uma lista bem grande de plugins do Maven (maven.apache.org/plugins/index.html) e uma boa parte desses plugins podem ser usados sem nenhuma configuração adicional no seu pom. O jeito mais fácil de usar esse plugin é digitando na linha de comando:

mvn archetype:create

E então o Archetype vai perguntar qual é o tipo de projeto que você deseja, o groupID, artifactID, version e o pacote referentes ao seu projeto. Depois disso você terá uma estrutura de projeto pronta para ser usada. E então é só continuar o seu projeto a partir daí. O código de teste já vem separado do código principal, e o JUnit já vem como dependência da aplicação. Você também pode criar as pastas src/main/resources e src/test/resources para colocar os recursos (arquivos de configuração, de teste, e etc) do código principal e do de testes, respectivamente.


