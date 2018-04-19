GERENCIANDO MELHOR A DOCUMENTAÇÃO DO PROJETO - Parte 2

Continuando o nosso post sobre a documentação de projeto, porém agora de uma forma menos teórica...

Primeiro crio a minha pasta de trabalho no VSCode. Neste exemplo: C:\Estudo

Abro o terminal (CMD) e dentro da pasta criada, executo o comando: <br>
bundle init <br>
que iniciará um projeto Ruby, e criará o arquivo Gemfile. <br>
Dentro do arquivo Gemfile, utilizar apenas: <br>
source "https://rubygems.org" <br>
gem "cucumber" <br>

Agora criar um projeto cucumber: <br>
Dentro da pasta "Estudo", executar o comando: <br>
cucumber --init

É criada uma estrutura de projeto cucumber.

Crio então um arquivo ".feature", onde ficará o meu Gherkin, que foi mostrado no post anterior.

Dentro do arquivo, por exemplo, "cadastro.feature", é criado o seguinte código:

-------------------------------------------

#language: pt

Funcionalidade: Cadastro de clientes

Cenário: Cadastro simplificado

Dado que meu nome é "Janete Souza" <br>
E sou do sexo "Feminino"  <br>
E meu email é "jana@uol.com.br" <br>
Quando realizo o meu cadastro <br>
Então sou autenticado automaticamente <br>

-------------------------------------------

Agora testo manualmente o cenário acima, no sistema criado pelo desenvolvedor.

Bacana! Teste realizado com sucesso!

Agora sim, eu posso automatizar o referido cenário.

Na pasta "Estudo", executo o comando: <br>
cucumber

O sistema executará o arquivo feature acima, e identificará que o mesmo possui 1 cenário e 5 steps (passos), que não foram implementados. E ainda, listará os "steps snipets", que são os steps em Ruby que representam os steps do texto Gherkin.

Dado('que meu nome é {string}') do |string| <br>
pending <br>
end 

Dado('sou do sexo {string}') do |string| <br>
pending <br>
end 

Dado('meu email é {string}') do |string| <br>
pending <br>
end 

Quando('realizo o meu cadastro') do <br>
pending <br>
end

Então('sou autenticado automaticamente') do <br>
pending <br>
end

Eu crio dentro da pasta "step_definitions", um arquivo rupy, como por exemplo, "cadastro.rb" e colo os steps snipets criados pelo cucumber.

Para facilitar a identificação, renomeio os parâmetros, ficando o código desta forma:

Dado('que meu nome é {string}') do |nome| <br>
pending <br>
end

Dado('sou do sexo {string}') do |sexo| <br>
pending <br>
end

Dado('meu email é {string}') do |email| <br>
pending <br>
end

Quando('realizo o meu cadastro') do <br>
pending <br>
end

Então('sou autenticado automaticamente') do  <br>
pending <br>
end


No próximo post, faremos a automatização do teste referente ao cenário criado, utilizando o Capybara.

By Carlos Peçanha <br>
Fonte: Curso Automação do Zero / mestre Fernando Papito