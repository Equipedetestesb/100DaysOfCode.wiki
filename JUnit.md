Como implementar o JUnit
Exemplo de como você pode codificar em Java, classes de testes:
Crie uma classe que estenda junit.framework.TestCase para cada classe a ser testada:

import junit.framework.*;
class SuaClasseTest extends TestCase {...
}

Para cada método a ser testado defina um método public void test???() no test case SuaClasse:

public int Soma(Object o...) {...
}
SuaClasseTest: public void testSoma()
Analisando o resultado no JUnit

Fonte: https://www.devmedia.com.br/junit-tutorial/1432