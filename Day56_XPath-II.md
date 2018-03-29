Como foi dito no wiki "Day44_XPath Básico", o XPath é um completo mecanismo de pesquisa em arquivos baseados em XML, além dos comando básicos de pesquisa, há uma série de métodos e axes que permitem navegar em elementos QUE ESTÃO AO REDOR DE UM DETERMINADO ELEMENTO. 

Neste Wiki, abordaremos um pouco sobre o uso de axes, mais especificamente sobre os axes following e preceding.

Para explicar, será utilizada a seguinte situação:
Queremos que o selenium clique em uma ação de editar em um elemento, por exemplo, na grid:

`Produto -------------- Ação `<br>
`-----------------------------`<br>
`Caneta  -------------- Editar`<br>
`Lápis   -------------- Editar`<br>

Precisamos inspecionar o elemento, "Editar" do item Lápis.
O html correspondente à linha da grid onde está o produto "Lápis" e sua respectiva ação "Editar" é:

`<li class="collection-xpz">...</li>` 
`<li class="collection-xpz">`<br>
`<span class="produto">Lápis</span>` <br>
`<a class="primary-content button" onclick="edit" type="produto">` <br>
	`<i class="material-icons grey-text">Editar</i>` <br>
`</a>` <br>


E através da inspeção, pode-se verificar que o trecho de código que se refere ao "Editar" é:
	`<i class="material-icons grey-text">Editar</i>`

É observado que no código acima não há nenhum identificador conhecido, como id, name, class, etc.
Porém, pode-se utilizar a tag "span" que se refere a "Lápis". E através de "Lápis", localizar a ação "Editar", dele.

Para isso, é necessário utilizar o "span" como referência, para encontrar o próximo "a" que é onde está o "Editar".

Então faz-se da seguinte forma:
<br>
`//span[text()="Lápis"]`

Obs: Dentro do colchete, ao invés de utilizar um parâmetro (que é precedido de um @), é utilizado o método text(), ou seja, pegar o texto contido em span, que é "Lápis".

Complementando....
<br>
`//span[text()="Lápis"]/following-sibling::a`

O "/following-sibling::a" significa: Encontre o elemento span com o texto Lápis, e localize o "a" imediatemente posterior.

Obs: Se o elemento estivesse posicionado antes, ficaria:<br>
`//span[text()="Lápis"]/preceding-sibling::a`

No código selenium, fica:<br>
`driver.findElement(By.xpath("//span[text()="Lápis"]/following-sibling::a")).click();`

Pronto! Podemos identificar um elemento utilizando outros como referência.

Para conhecer outras formas disponíveis de axes para xpath, acesse o link abaixo:<br>
https://www.w3schools.com/xml/xpath_axes.asp

Por enquanto é isso!

By Carlos Peçanha (Tendo como fonte, o mestre Júlio de Lima)











