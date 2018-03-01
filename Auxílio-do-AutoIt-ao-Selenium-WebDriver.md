O AutoIt é uma linguagem de script de BASIC semelhante ao freeware, projetada para automatizar a GUI do Windows e scripts gerais. Ele usa uma combinação de teclas simuladas, movimento do mouse e manipulação de janela / controle para automatizar tarefas de forma não possível ou confiável com outros idiomas (por exemplo, VBScript e SendKeys). AutoIt também é muito pequeno, autônomo e será executado em todas as versões do Windows fora de linha.
O AutoIt foi projetado inicialmente para situações de "implantação" de PC para automatizar e configurar de forma confiável milhares de PCs. Com o tempo, tornou-se um poderoso idioma que suporta expressões complexas, funções de usuário, loops e tudo mais que os scripts veteranos esperariam.
Características:
- Fácil de aprender tendo sintaxe do tipo BASIC
- Simular batidas de teclas e movimentos do mouse
- Manipular janelas e processos
- Interagir com todos os controles padrão do Windows
- Scripts podem ser compilados em executáveis ​​autônomos
- Criar interfaces gráficas de usuário (GUIs)
- Suporte COM
- Expressões regulares
- Liga diretamente para funções externas da API DLL e Windows
- Funções Scriptable RunAs
- Arquivo de ajuda detalhado e grandes fóruns de suporte baseados na comunidade
- Compatível com Windows XP / 2003 / Vista / 2008 / Windows 7/2008 R2 / Windows 8/2012 R2
- Suporte Unicode e x64
- Funciona com o Controle de Conta de Usuário do Windows Vista (UAC)

Tendo este conhecimento prévio, podemos vislumbrar em qual momento o AutoIt será útil para automação de testes com o Selenium WebDriver. Um bom exemplo seria de como poderíamos anexar um arquivo em determinado site ou e-mail que nos permite manipular os "pop-ups" do windows, já que o Selenium WebDriver não consegue realizar este feito. Para resolver este problema o AutoIt gera um script que pode ser utilizado pelo Selenium WebDriver.
Ao baixar o AutoIt através https://www.autoitscript.com/site/autoit/downloads/ no botão "Download AutoIt", será disponibilizado o Scite que é utilizado para programar o script. Segue um exemplo de script:
ControlFocus("Abrir", "", "Edit1") --> Este comando põe o foco no campo "Edit1" do pup-up "Abrir"
ControlSetText("Abrir", "", "Edit1", "C:\Users\Lilo\Desktop\natureza.jpg") --> insere o caminho do arquivo no campo "Edit1"

ControlClick("Abrir", "", "Button1") --> Clica no botão "Button1"

Pronto. Temos um script que pode ser utilizado no Selenium WebDriver. O próximo "post" terá as informações necessárias de como realizar a chamada deste script em uma automatização de testes.
