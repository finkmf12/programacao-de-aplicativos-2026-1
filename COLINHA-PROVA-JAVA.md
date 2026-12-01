Avaliação 2 – Prática
Você foi contratado pela JAVACAR, uma revendedora que precisa de um sistema para auxiliar seus vendedores a encontrarem rapidamente carros com características desejadas pelos compradores.
Implemente um programa para auxiliar a revendedora JAVACAR a localizar em seu pátio os carros com características desejadas pelos compradores.
Para testar a classe Carro a partir da classe principal, sugere-se o armazenamento do seguinte conjunto de carros. Cada carro possui as informações abaixo:
Marca Modelo Placa Ano Preço Data de Aquisição
Volkswagen
Gol
FTX2A45
2010
R$ 21.000
14/03/2025
Chevrolet
Onix
JKM9B12
2015
R$ 38.000
29/11/2025
Honda
Civic
LPR4C67
2010
R$ 34.000
07/06/2024
Chevrolet
Cruze
QWE7D89
2019
R$ 79.000
18/01/2026
Volkswagen
Polo
ZTR1F23
2019
R$ 58.000
25/08/2025
Sinta-se livre para remover ou adicionar outros carros, se desejar.
Na classe Revendedora:
Faça métodos para obter:
•
Um carro a partir de sua placa, retornando null caso o carro não exista
•
O carro mais caro de um determinado ano
•
Todos os carros de uma determinada marca, cujo preço esteja entre um intervalo de X e Y
Na classe Carro:
Assumindo que os preços informados correspondem ao valor dos carros no ano de 2026, implemente um método para calcular a depreciação do preço de um carro até um ano futuro.
A depreciação deve ser calculada utilizando a fórmula de juros compostos: https://brasilescola.uol.com.br/matematica/juros-compostos.htm
Considerando que:
•
Carros fabricados antes de 2016: depreciação de 7% ao ano
•
Carros fabricados a partir de 2016: depreciação de 5% ao ano
Atenção: lance uma exceção caso o ano informado seja anterior ou igual ao ano atual
Para tanto, faz-se necessário o desenvolvimento dos seguintes conceitos:
•
Encapsulamento
•
Métodos getters e setters dos atributos da classe (com validações)
•
Método construtor
•
Método toString
•
Tratamento de exceção
•
Relacionamento entre objetos
•
Array List
•
LocalDate# Colinha de Revisão — Programação de Aplicativos (Java)

> Material de consulta e revisão das atividades realizadas entre agosto e novembro. Use os exemplos para entender a lógica e adapte os nomes das classes e variáveis conforme cada exercício.

## 1. Estrutura básica de um programa Java

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Olá, mundo!");
    }
}
```

- `class`: declara uma classe.
- `main`: ponto de entrada do programa.
- `System.out.println()`: mostra uma informação e pula linha.
- `System.out.print()`: mostra uma informação sem pular linha.
- `//`: comentário de uma linha.

## 2. Variáveis e tipos de dados

| Tipo | Uso | Exemplo |
|---|---|---|
| `int` | números inteiros | `int idade = 20;` |
| `double` | números com casas decimais | `double preco = 19.90;` |
| `String` | textos | `String nome = "Ana";` |
| `char` | um caractere | `char letra = 'A';` |
| `boolean` | verdadeiro ou falso | `boolean ativo = true;` |
| `long` | inteiros grandes | `long total = 100000L;` |

**Atenção:** String começa com S maiúsculo. Tipos primitivos como `int`, `double` e `boolean` começam com letra minúscula.

## 3. Entrada de dados com Scanner

```java
import java.util.Scanner;

Scanner sc = new Scanner(System.in);

System.out.print("Digite seu nome: ");
String nome = sc.nextLine();

System.out.print("Digite sua idade: ");
int idade = sc.nextInt();

System.out.println(nome + " tem " + idade + " anos.");
sc.close();
```

Métodos mais usados:
- `nextLine()`: lê uma linha de texto.
- `next()`: lê uma palavra.
- `nextInt()`: lê um inteiro.
- `nextDouble()`: lê um número decimal.
- `nextBoolean()`: lê true ou false.

**Problema comum:** depois de `nextInt()` ou `nextDouble()`, pode sobrar uma quebra de linha. Antes de ler um texto com `nextLine()`, use um `sc.nextLine();` extra para consumir essa quebra.

## 4. Operadores

- Aritméticos: `+` soma, `-` subtração, `*` multiplicação, `/` divisão, `%` resto da divisão.
- Comparação: `==` igual, `!=` diferente, `>` maior, `<` menor, `>=` maior ou igual, `<=` menor ou igual.
- Lógicos: `&&` E, `||` OU, `!` NÃO.
- Atribuição: `=` atribui um valor. Não confundir com `==`, que compara.

## 5. Condicionais: if, else if e else

Usamos condicionais para tomar decisões.

```java
if (nota >= 7) {
    System.out.println("Aprovado");
} else if (nota >= 5) {
    System.out.println("Recuperação");
} else {
    System.out.println("Reprovado");
}
```

- `if`: testa a primeira condição.
- `else if`: testa outra condição se a anterior for falsa.
- `else`: executa quando nenhuma condição anterior for verdadeira.

## 6. switch

Usado quando queremos escolher entre várias opções.

```java
switch (opcao) {
    case 1:
        System.out.println("Cadastrar");
        break;
    case 2:
        System.out.println("Consultar");
        break;
    default:
        System.out.println("Opção inválida");
}
```

- `case`: uma opção possível.
- `break`: encerra aquele caso.
- `default`: executa se nenhum caso corresponder.

## 7. Laços de repetição

### for
Usado quando geralmente sabemos quantas vezes repetir.

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}
```

### while
Repete enquanto a condição for verdadeira.

```java
int contador = 0;
while (contador < 5) {
    System.out.println(contador);
    contador++;
}
```

### do-while
Executa pelo menos uma vez e depois verifica a condição.

```java
int opcao;
do {
    System.out.println("Menu");
    opcao = sc.nextInt();
} while (opcao != 0);
```

- `i++`: aumenta 1.
- `i--`: diminui 1.
- Cuidado com laço infinito: confira se a condição pode se tornar falsa.

## 8. Vetores (arrays)

Um vetor guarda vários valores do mesmo tipo. A posição começa em zero.

```java
int[] numeros = new int[3];
numeros[0] = 10;
numeros[1] = 20;
numeros[2] = 30;

System.out.println(numeros[0]); // 10

for (int i = 0; i < numeros.length; i++) {
    System.out.println(numeros[i]);
}
```

Também é possível inicializar diretamente:

```java
String[] nomes = {"Ana", "João", "Maria"};
```

- `.length`: quantidade de posições do array.
- Primeiro índice: `0`.
- Último índice: `array.length - 1`.
- Acessar uma posição inexistente causa `ArrayIndexOutOfBoundsException`.

## 9. Métodos

Métodos agrupam instruções para realizar uma tarefa.

```java
public static int somar(int a, int b) {
    return a + b;
}

// chamada:
int resultado = somar(5, 3);
```

- `public`: permite acesso conforme as regras de visibilidade.
- `static`: pertence à classe, não exige criar um objeto.
- `int`: tipo do valor que o método retorna.
- `void`: método não retorna valor.
- Parâmetros: informações recebidas pelo método.
- `return`: devolve o resultado.

## 10. Programação Orientada a Objetos (POO)

POO organiza o programa em classes e objetos.

- **Classe:** modelo ou estrutura, como `Pessoa`.
- **Objeto:** instância criada a partir da classe, como uma pessoa específica.
- **Atributo:** dado/característica do objeto, como nome e idade.
- **Método:** ação/comportamento, como apresentar ou calcular.
- **Construtor:** método especial chamado ao criar o objeto; tem o mesmo nome da classe e não possui tipo de retorno.

Exemplo:

```java
public class Pessoa {
    private String nome;
    private int idade;

    public Pessoa(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }

    public void apresentar() {
        System.out.println("Olá, sou " + nome);
    }
}

// em outra classe:
Pessoa pessoa = new Pessoa("Ana", 20);
pessoa.apresentar();
```

## 11. Encapsulamento: private, getters e setters

Encapsulamento protege os atributos, evitando acesso direto de outras classes.

```java
public class Produto {
    private String nome;
    private double preco;

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public double getPreco() {
        return preco;
    }

    public void setPreco(double preco) {
        if (preco >= 0) {
            this.preco = preco;
        }
    }
}
```

- `private`: acesso somente dentro da própria classe.
- `public`: acesso permitido de outras classes.
- Getter (`get`): consulta/devolve o valor.
- Setter (`set`): altera o valor.
- `this`: representa o próprio objeto.
- `this.nome = nome`: atributo do objeto recebe o parâmetro.

**Dica:** `private String nome;` declara um atributo de texto chamado nome, que só pode ser acessado diretamente dentro da classe.

## 12. toString()

O método `toString()` define como o objeto será representado em texto.

```java
@Override
public String toString() {
    return "Nome: " + nome + ", idade: " + idade;
}
```

Quando usamos `System.out.println(objeto);`, o Java chama o `toString()` do objeto automaticamente.

- `@Override`: indica que estamos sobrescrevendo um método herdado.
- `return`: devolve a representação em texto.

## 13. ArrayList

`ArrayList` é uma lista que pode aumentar ou diminuir de tamanho.

```java
import java.util.ArrayList;

ArrayList<String> nomes = new ArrayList<>();

nomes.add("Ana");          // adiciona
nomes.add("João");
nomes.get(0);              // consulta posição 0
nomes.set(0, "Maria");     // altera posição 0
nomes.remove(1);           // remove posição 1
nomes.size();              // quantidade de elementos
nomes.isEmpty();           // verifica se está vazia
```

Diferença importante:
- Array: tamanho definido na criação; usa `.length`.
- ArrayList: tamanho dinâmico; usa `.size()`.

## 14. Strings e validação

Métodos comuns de String:

- `.length()`: quantidade de caracteres.
- `.equals(outraString)`: compara o conteúdo de textos.
- `.equalsIgnoreCase(outraString)`: compara ignorando maiúsculas/minúsculas.
- `.isEmpty()`: verifica se o texto tem tamanho zero.
- `.isBlank()`: verifica se está vazio ou contém apenas espaços em branco.
- `.toUpperCase()`: transforma em maiúsculas.
- `.toLowerCase()`: transforma em minúsculas.
- `.trim()`: remove espaços no começo e no final.

**Atenção:** para comparar o conteúdo de Strings, prefira `.equals()`. Não use `==` para comparar textos.

Exemplo:

```java
if (nome == null || nome.isBlank()) {
    System.out.println("Nome obrigatório");
}
```

## 15. Datas com LocalDate

`LocalDate` representa uma data sem horário.

```java
import java.time.LocalDate;

LocalDate hoje = LocalDate.now();
LocalDate nascimento = LocalDate.of(2000, 5, 10);

System.out.println(hoje);
System.out.println(nascimento.getDayOfMonth());
System.out.println(nascimento.getMonthValue());
System.out.println(nascimento.getYear());
```

Métodos importantes:
- `LocalDate.now()`: data atual.
- `LocalDate.of(ano, mes, dia)`: cria uma data.
- `.getDayOfMonth()`: dia do mês.
- `.getMonthValue()`: número do mês.
- `.getYear()`: ano.
- `.plusDays(5)`: adiciona dias.
- `.minusMonths(1)`: subtrai meses.
- `.isBefore(data)`: verifica se é anterior.
- `.isAfter(data)`: verifica se é posterior.
- `.isEqual(data)`: verifica se é igual.

## 16. Tratamento de exceções

Exceções são situações que podem interromper a execução normal do programa.

```java
try {
    int numero = Integer.parseInt("abc");
} catch (NumberFormatException e) {
    System.out.println("Digite um número válido.");
}
```

- `try`: código que pode gerar erro.
- `catch`: trata o erro caso aconteça.
- `finally`: bloco opcional executado ocorrendo erro ou não.
- `throw`: lança uma exceção manualmente.
- `throws`: informa que um método pode lançar uma exceção.

Exemplo de validação:

```java
if (idade < 0) {
    throw new IllegalArgumentException("Idade inválida");
}
```

## 17. Modificadores e palavras importantes

| Palavra | Significado |
|---|---|
| `public` | acesso público |
| `private` | acesso restrito à classe |
| `protected` | acesso no pacote e em subclasses |
| `static` | pertence à classe |
| `final` | impede alteração, sobrescrita ou herança, conforme o uso |
| `void` | não retorna valor |
| `return` | devolve um valor e encerra o método |
| `new` | cria um objeto |
| `this` | referencia o objeto atual |
| `null` | ausência de referência a um objeto |

## 18. Erros comuns na prova

1. Escrever `string` em vez de `String`.
2. Esquecer ponto e vírgula `;`.
3. Usar `=` no lugar de `==` em uma comparação.
4. Comparar Strings com `==` em vez de `.equals()`.
5. Esquecer que o primeiro índice de um vetor é zero.
6. Usar `.length` em ArrayList; o correto é `.size()`.
7. Esquecer o `return` em método que não é `void`.
8. Esquecer de inicializar um objeto antes de usar seus métodos.
9. Confundir atributo com parâmetro do construtor.
10. Esquecer de importar classes como `Scanner`, `ArrayList` e `LocalDate`.

## 19. Modelo rápido para montar uma classe

```java
public class Exemplo {
    private String nome;

    public Exemplo(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    @Override
    public String toString() {
        return "Nome: " + nome;
    }
}
```

## 20. Como pensar em uma questão de programação

1. Leia o enunciado e identifique o que precisa ser informado.
2. Identifique os dados e seus tipos (`int`, `String`, `double` etc.).
3. Veja se precisa de condição (`if`), repetição (`for`, `while`) ou lista (`ArrayList`).
4. Se o enunciado falar em objetos, identifique classe, atributos, construtor e métodos.
5. Escreva o código em partes e teste com valores simples.
6. Confira nomes, tipos, chaves `{}`, parênteses `()` e ponto e vírgula.

---

**Lembrete:** esta é uma revisão organizada dos principais assuntos de Java associados às atividades e dúvidas trabalhadas no período. Confira também os códigos das aulas no repositório, pois o enunciado da prova pode cobrar detalhes específicos deles.
