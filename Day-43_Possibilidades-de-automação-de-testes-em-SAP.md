Neste post, será exibida uma rápida explanação a respeito da existência das possíveis maneiras de automatizar os testes em SAP, fazendo com que o leitor vislumbre esta realidade em um dos seus ambientes ou até mesmo em seus estudos. 
Em implantações SAP, os testes são uma etapa muito importante pois muitas vezes respondem por cerca de 40% do tempo e esforço para uma nova implantação ou uma atualização. É de suma importância garantir que os processos de negócio estão bem implementados. Para que o tempo e esforço sejam reduzidos na etapa de testes, várias ferramentas auxiliam com os testes automatizados, a exemplo tem-se o Worksoft Certify que é uma ferramenta que já nasceu como uma ferramenta de automação sem scripts e poderosa o suficiente para atender aos processos de negócio, suportando todas as aplicações e plataformas SAP. Outra ferramenta paga que suporta o SAP é a Silk Test, que possibilita uma automação de testes poderosa e rápida que ajuda a identificar problemas de qualidade no início do ciclo de vida de desenvolvimento.
Mas só podemos automatizar através de ferramentas prontas?
A resposta é não. Sendo que existe a possibilidade de ter-se o SAP na web tem-se a possibilidade também da utilização do Selenium Web Driver, por exemplo. Para ter o SAP na Web os passos são os seguintes:

Entrar na transação SICF

Ativar o serviço do WEB GUI

Instalar o Web Dispatcher na DMZ

Fazer redirect do Web Dispatcher para o ECC

Liberar a porta http para o Web Dispatcher enxergar o SAP

Feito isto, a manipulação poderá ser feita através do Selenium Web Driver.