
A imagem a seguir apresenta o diagrama de classes do sistema desenvolvido.

![image](https://github.com/pedro137/teste/assets/92043367/f16ef67b-0e43-4cfc-bae9-aa5719a37c86)

## Pacotes

### CalculoCombustivel
Agrupa as classes de todo o projeto.

## Classes

### Program
Classe responsável pela inicialização do sistema

### Métodos

### static void Main(string[] args)

Ponto de entrada do sistema


***


### static void inicoPrograma(float proporcao)

Metodo que exibe o menu de opções iniciais.

**Entrada**

* proporcao: real, valor da proporção do consumo.


***


### static int validaOpcao()

Método que valida as opções digitadas pelo usuário.

**Retorno**

opcao: inteiro, caso o valor seja válido, irá retornar a opção.


***


### static void verificaTipoCarro(float proporcao)

Método responsável para verificar o tipo do carro.

**Entrada**

* proporcao: real, valor da proporção do consumo.


***


### static float calculaProporcao()

Método responsável por calcular a proporção caso o usuário queira editar a proporção inicial.

**Retorno**

**proporcaoTemp: real, resultado do calculo da proporção.**


***


### static void calculaCombustivel(float proporcao)

Método responsável por exibir o combustível com melhor custo beneficio. 

**Entrada**

* proporcao: real, valor da proporção do consumo.