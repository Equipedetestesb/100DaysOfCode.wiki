

XPath é um completo mecanismo de pesquisa em arquivos baseados em XML, além dos comando básicos de pesquisa, há uma série de métodos e axes que permitem navegar em elementos que estão ao redor de um determinado elemento.

Por exemplo, precisamos identificar o botão "Enviar" em uma página e verificamos o trecho de código abaixo:

`<div id="grupo" class="col s3" style>`

`<div class="row center">`

	`<button class="both event green 2" data-blaster="teste">Enviar</button>`

Inicialmente precisamos acessar as ferramentas de desenvolvimento do nosso navegador, neste caso o Chrome, para isso clicamos em [F12].
Precisamos agora identificar o referido botão, de forma que ele possua uma identificação única na página.

Como o elemento não possui um identificador conhecido, tipo id, name, className,... fazemos o seguinte...
Utilizar as teclas [Ctrl+F]
Será exibido um campo de busca que possibilita procurar por string, cssselector ou xpath
Vamos utilizar xpath, que é o nosso objetivo, neste post....

Digite no referido campo:
// (barra barra). Este "//" significa: procure em todo o contexto
Se você digitar, por exemplo: //button (o sistema vai procurar em toda a página, uma tag "button", e vai indicar à direita do referido campo, quantas foram encontradas na página)
Então digitamos //button[@data-blaster="teste"] (O que está dentro dos colchetes, significa que é um atributo do elemento button)
Ou seja, localize uma tag "button" que possua um atributo (@) "data-blaster" igual a "teste".
Agora verifique quantas ocorrências do button com este atributo, foram encontradas.

Caso apenas uma, podemos utilizar o seguinte xpath para localizar o button nesta página: //button[@data-blaster="teste"]

Ou seja, utilizamos o xpath quando queremos identificar um elemento através de atributos que não são os comuns utilizados pelo selenium como id, name, className, etc
Quanto mais descritiva a query, melhor para facilitar a localização do elemento pelo selenium

Porém há outras formas de fazer a busca, como por exemplo, substituíndo o button por *:
//*[@data-blaster="teste"]
(Significa: Encontre qualquer elemento na página que tenha o atributo "data-blaster=teste"

Por enquanto é isso!

By Carlos Peçanha
(Tendo como fonte, o mestre Júlio de Lima)