GERENCIANDO MELHOR A DOCUMENTAÇÃO DO PROJETO

Hoje vamos falar sobre documentação.

Vamos esclarecer primeiro o seguinte:
Desenvolvimento de software não começa com o desenvolvedor, quando ele inicia a codificação.
O Desenvolvimento inicia na especificação. Ou seja, no momento de definição do projeto.

Bom! Diante disto, pode-se afirmar que tudo, ou seja, todo o projeto depende primordialmente da qualidade da documentação.
Entretanto, e se ocorrer uma mudança no requisito? Toda a documentação deverá ser atualizada. Ou seja, deve-se ter o trabalhoso cuidado de atualizar diversos documentos. (No mínimo 2: Caso de Uso e Roteiro de Teste)<br>
Na prática, na maioria dos casos, isso não ocorre.
Muitas vezes, a informação de mudança de requisito não é compartilhada entre todos os envolvidos, e quando é, a atualização só ocorre na codificação, ficando a documentação desatualizada. 

Diante disto, é proposta uma nova forma de organização de um projeto de desenvolvimento, com o objetivo de diminuir a quantidade de documentos utilizados, no intuito de facilitar as atualizações decorrentes das mudanças que ocorrerão, possibilitando que todos os envolvidos tenham as mesmas informações em mãos, de maneira clara, para que atuem rapidamente e de forma consistente.
Ou seja, é ter um documento que funcione como uma única fonte atualizada de informações, compartilhada com todos os envolvidos no projeto (Cliente, Requisitos, Desenvolvimento e Teste)

É aí que entra o BDD. Behavior Driven Development - Desenvolvimento Guiado por Comportamento.<br>
É preciso ESPECIFICAR um COMPORTAMENTO, que deve ser usado como guia para o time de DESENVOLVIMENTO.<br>
O Objetivo do BDD não é documentação para guiar testes e sim, para guiar desenvolvimento.

BDD é uma técnica de DESENVOLVIMENTO, onde a comunicação é feita através de um vocabulário pequeno e comum, diminuindo a distância entre o negócio (cliente ou Product Owner) e a equipe de T.I. (Arquitetos, Desenvolvedores, Analistas de Testes).

O vocabulário comum em BDD é o Gherkin, que é uma linguagem criada especialmente para descrições de comportamento. Ela tem a capacidade de remover detalhes da lógica de programação e focar no comportamento que uma funcionalidade deve ter.

Principais palavras reservadas da Gherkin:<br>
- Dado. É a Preparação / É a Pré-condição <br>
- Quando. É a ação a ser realizada / É a Execução <br>
- Então. É o Resultado Esperado / É a Validação do Quando

Outras palavras reservadas auxiliares: <br>
- E. É um complemento do Dado, do Quando e/ou do Então <br>
- Mas. É uma exceção realizada por um outro sistema, por exemplo. É um desvio de fluxo. Algo não esperado.

E para facilitar o uso do BDD e da Gherkin, pode-se utilizar o Cucumber.
O Cucumber é uma ferramenta para AUTOMATIZAR ESPECIFICAÇÕES, que se baseia no comportamento.

Um Exemplo de uso de BDD, Gherkin e Cucumber:
------------------------

Solicitação do cliente:<br>
Quero que os meus clientes façam cadastro no meu sistema, informando nome, sexo e e-mail.

------------------------

A especificação da solicitação do cliente será:

Cenário: Cadastro Básico

Dado que eu preencho o campo nome com "Janete Souza"<br>
E seleciono no campo sexo a opção "Feminino" <br>
E preencho o campo email com "jana@uol.com.br" <br>
Quando clico em Cadastrar <br>
Então meu cadastro deve ocorrer com sucesso <br>
E é exibida a mensagem "Cadastro efetuado com sucesso!"

Simples?
Bom! Mas isso acima não é BDD. Isso é teste tradicional escrito em Gherkin. É o chamado BDT (Behavior Driven Test - Teste Guiado por Comportamento)
1-Como vou saber, por exemplo, que o nome do botão é "Cadastrar" se o design do sistema ainda nem desenhou a tela?<br>
2-Observe que estão sendo utilizados verbos de ações de teste (preenho, seleciono) no "Dado". "Dado" é pré-condição e não ação.
BDD é para especificação para algo que ainda não existe. E BDT é para testar algo que já existe.
Como BDD é desenvolvimento guiado por comportamento, a ideia é escrever o cenário voltado para o negócio e não para execução do teste.


Reescrevendo o cenário acima, usando a técnica BDD:
Obs: Tudo na primeira pessoa.

Dado que meu nome é "Janete Souza"<br>
E sou do sexo "Feminino" <br>
E meu email é "jana@uol.com.br" <br>
Quando realizo o meu cadastro <br>
Então sou autenticado automaticamente

Nesse momento o objetivo não é automatizar teste e sim especificar para o desenvolvedor o que deve acontecer no sistema.

Pronto! Agora temos um documento de especificação do sistema, muito simples, claro, rastreável e fácil de atualizar.
O cliente vê facilmente se é o que ele quer. Então aprova a documentação!
O desenvolvedor sabe facilmente o que fazer. Então desenvolve o sistema conforme a documentação!
E o testador sabe o que testar. Então cria seus testes automatizados!

Enquando o desenvolvedor cria o sistema, o tester desenvolve seus scripts de teste...

Entra em cena o Cucumber.
O Cucumber entende quais são as palavras reservadas do Gherkin e transforma isso em um método para automatizar a especificação.
Ao rodar o cumcumber a especificação escrita acima, em BDD, será gerado o seguinte código em Ruby:

Dado('que meu nome é {string}') do |nome|<br>
  pending<br>
end

Dado('sou do sexo {string}') do |sexo|<br>
  pending<br>
end

Dado('meu email é {string}') do |email|<br>
  pending<br>
end

Quando('realizo o meu cadastro') do <br>
  pending<br>
end

Então('sou autenticado automaticamente') do <br>
  pending<br>
end

Agora é identificar os elementos na tela e montar os scripts de teste.
Mas isso é um assunto para um próximo post.

By Carlos Peçanha<br>
Fonte: Curso Automação do Zero / mestre Fernando Papito