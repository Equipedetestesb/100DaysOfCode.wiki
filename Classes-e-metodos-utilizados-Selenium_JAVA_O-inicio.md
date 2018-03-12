Por que,

O nosso maior desafio quando nos propomos a aprender algo novo é entender, então muitos por que e porque estarão presentes no cotidiano de quem quer aprender Automação, por que implementar, por que utilizar determinados localizadores, por que utilizar determinadas classes ou métodos, enfim, a curiosidade tem que estar presente a todo momento: 


Cada um aprende de um jeito, mas a base geralmente iniciada com um exemplo, uma demonstração e ai a cada passo vamos evoluindo.

Gosto de pensar que aprender sobre automação de teste é como montar um quebra cabeça, primeiro com poucas peças para que seja possível identificarmos e pegarmos a prática, depois aumentamos a dificuldade partindo para um quebra cabeça médio e quando chegarmos a de complexidade alta, já teremos identificado um padrão, a forma de organizar.
Não é simplesmente tirar as peças da caixa e começar a montar. Facilitará se houver o planejamento, para identificar como o quebra cabeça pode ser montado mais rápido.
Assim é a automação de teste, não é saber escrever scripts vai além, de forma que não é o bastante apenas copiar uma classe e inserir no seu código, é importante ter uma base do por que desta classe ou método.

logo, o nosso desafio começa, identificando todas as classes e métodos utilizados até o presente momento nos códigos do nosso desafio, por que? Essa é fácil, porque você quer ir além, quer compreender,quer melhorar cada vez mais, você quer construir seu quebra cabeça sem ausências de peças.


Autor: Adriana Santos de Jesus

Atualização 06/03/2018

Vamos começar com um dos principal pacote da automação de teste  org.openqa.selenium onde temos a nossa principal estrela
a Interface WebDriver e com ela teremos acesso a vários métodos.

Partindo do básico da compreensão: 

Quando escrevemos o driver WebDriver = new FirefoxDriver (); ou driver WebDriver = new ChromeDriver () estamos implementando regras de interface do WebDriver sobre os arquivos de classe de navegador de terceiros exemplo: Firefox e Chrome. Os métodos FirefoxDriver () e ChromeDriver () são definidos nos arquivos da classe FirefoxDriver e ChromeDriver, respectivamente. Esta é uma das maneiras mais simples de explicar por que o WebDriver é uma interface e não uma classe.

Com a classe Webdriver podemos ter recursos na palma da nossa mão para navegar para um site e realizar algumas operações:

WebDriver.ImeHandler
WebDriver.Navigation
WebDriver.Options
WebDriver.TargetLocator
WebDriver.Timeouts
WebDriver.Window
WebDriverBackedSelenium
WebDriverBackedSeleniumServlet
WebDriverCommandProcessor
WebDriverEventListener
WebDriverException
WebDriverHandler
WebDriverServlet
WebDriverTestContext
WebDriverWait
WebElement
WebElementHandler 

