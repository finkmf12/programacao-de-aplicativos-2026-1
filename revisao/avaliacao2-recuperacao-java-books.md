# Revisão – Avaliação 2 (Recuperação) | JAVA BOOKS

> Resumo de consulta para estudar os conceitos e conferir a estrutura da solução.

## 1. Estrutura das classes

- **Livro**: guarda os dados de um livro e calcula a depreciação.
- **Livraria**: mantém uma `ArrayList<Livro>` e faz as buscas.
- **Principal**: instancia os livros, adiciona à livraria e testa os métodos.

## 2. Classe Livro

```java
import java.time.LocalDate;

public class Livro {
    private String titulo;
    private String autor;
    private String isbn;
    private LocalDate dataPublicacao;
    private double preco;
    private LocalDate dataEmprestimo;

    public Livro(String titulo, String autor, String isbn,
                 LocalDate dataPublicacao, double preco,
                 LocalDate dataEmprestimo) {
        setTitulo(titulo);
        setAutor(autor);
        setIsbn(isbn);
        setDataPublicacao(dataPublicacao);
        setPreco(preco);
        setDataEmprestimo(dataEmprestimo);
    }

    public String getTitulo() { return titulo; }
    public void setTitulo(String titulo) {
        if (titulo == null || titulo.isBlank()) throw new IllegalArgumentException("Título inválido");
        this.titulo = titulo;
    }

    public String getAutor() { return autor; }
    public void setAutor(String autor) {
        if (autor == null || autor.isBlank()) throw new IllegalArgumentException("Autor inválido");
        this.autor = autor;
    }

    public String getIsbn() { return isbn; }
    public void setIsbn(String isbn) {
        if (isbn == null || isbn.isBlank()) throw new IllegalArgumentException("ISBN inválido");
        this.isbn = isbn;
    }

    public LocalDate getDataPublicacao() { return dataPublicacao; }
    public void setDataPublicacao(LocalDate dataPublicacao) {
        if (dataPublicacao == null) throw new IllegalArgumentException("Data de publicação inválida");
        this.dataPublicacao = dataPublicacao;
    }

    public double getPreco() { return preco; }
    public void setPreco(double preco) {
        if (preco <= 0) throw new IllegalArgumentException("Preço deve ser positivo");
        this.preco = preco;
    }

    public LocalDate getDataEmprestimo() { return dataEmprestimo; }
    public void setDataEmprestimo(LocalDate dataEmprestimo) {
        this.dataEmprestimo = dataEmprestimo; // pode ser null se não estiver emprestado
    }

    public double calcularDepreciacao(int anoFuturo) {
        int anoAtual = 2026;
        if (anoFuturo <= anoAtual) {
            throw new IllegalArgumentException("Informe um ano posterior a 2026");
        }
        int quantidadeAnos = anoFuturo - anoAtual;
        return preco * Math.pow(1 - 0.02, quantidadeAnos);
    }

    @Override
    public String toString() {
        return "Livro: " + titulo + " | Autor: " + autor
                + " | ISBN: " + isbn + " | Publicação: " + dataPublicacao
                + " | Preço: R$ " + preco + " | Empréstimo: " + dataEmprestimo;
    }
}
```

## 3. Classe Livraria

```java
import java.util.ArrayList;

public class Livraria {
    private ArrayList<Livro> livros = new ArrayList<>();

    public void adicionarLivro(Livro livro) {
        if (livro == null) throw new IllegalArgumentException("Livro inválido");
        livros.add(livro);
    }

    public Livro buscarPorIsbn(String isbn) {
        for (Livro livro : livros) {
            if (livro.getIsbn().equalsIgnoreCase(isbn)) return livro;
        }
        return null;
    }

    public Livro livroMaisCaroDoAno(int ano) {
        Livro maisCaro = null;
        for (Livro livro : livros) {
            if (livro.getDataPublicacao().getYear() == ano
                    && (maisCaro == null || livro.getPreco() > maisCaro.getPreco())) {
                maisCaro = livro;
            }
        }
        return maisCaro; // null se não houver livro publicado nesse ano
    }

    public ArrayList<Livro> buscarPorAutor(String autor) {
        ArrayList<Livro> encontrados = new ArrayList<>();
        for (Livro livro : livros) {
            if (livro.getAutor().equalsIgnoreCase(autor)) encontrados.add(livro);
        }
        return encontrados;
    }
}
```

## 4. Classe Principal – cadastro e testes

Use `LocalDate.of(ano, mês, dia)`. A tabela da atividade parece ter alguns campos desalinhados na cópia; confira especialmente ISBN, preço e datas no enunciado original.

```java
import java.time.LocalDate;

public class Principal {
    public static void main(String[] args) {
        Livraria livraria = new Livraria();

        Livro l1 = new Livro("Clean Code", "Robert C. Martin",
                "9780132350884", LocalDate.of(2008, 10, 5),
                210.0, LocalDate.of(2026, 8, 4));

        Livro l2 = new Livro("Effective Java", "Joshua Bloch",
                "JKM97801346859919B12", LocalDate.of(2018, 3, 9),
                380.0, LocalDate.of(2026, 8, 11));

        Livro l3 = new Livro("Head First JavaScript", "Eric Freeman",
                "9780321125217", LocalDate.of(2014, 1, 18),
                340.0, LocalDate.of(2026, 11, 9));

        Livro l4 = new Livro("Java Concurrency in Practice", "Brian Goetz",
                "9780321349606", LocalDate.of(2006, 6, 22),
                79.0, LocalDate.of(2026, 9, 10));

        Livro l5 = new Livro("Head First Design Patterns", "Eric Freeman",
                "9780596007126", LocalDate.of(2014, 5, 20),
                58.0, LocalDate.of(2026, 9, 24));

        livraria.adicionarLivro(l1);
        livraria.adicionarLivro(l2);
        livraria.adicionarLivro(l3);
        livraria.adicionarLivro(l4);
        livraria.adicionarLivro(l5);

        System.out.println(livraria.buscarPorIsbn("9780132350884"));
        System.out.println(livraria.livroMaisCaroDoAno(2014));
        System.out.println(livraria.buscarPorAutor("Eric Freeman"));

        try {
            System.out.println("Preço em 2030: R$ " + l1.calcularDepreciacao(2030));
        } catch (IllegalArgumentException e) {
            System.out.println("Erro: " + e.getMessage());
        }
    }
}
```

## 5. Fórmula e conceitos que podem cair

**Juros compostos com depreciação de 2% ao ano:**

`valorFuturo = precoInicial * (1 - 0.02) ^ quantidadeDeAnos`

Exemplo: preço R$ 210 em 2026, para 2027: `210 * 0.98 = R$ 205,80`.

| Conceito | O que lembrar |
|---|---|
| Encapsulamento | Atributos `private`; acesso por métodos |
| Getter | Retorna o valor do atributo |
| Setter | Altera o valor, aplicando validação |
| Construtor | Inicializa o objeto |
| toString | Define como o objeto aparece no `println` |
| Exceção | `throw` lança; `try/catch` trata |
| ArrayList | Lista que cresce conforme adiciona objetos |
| LocalDate | Armazena datas; `of(ano, mês, dia)` |
| Relacionamento | A Livraria possui vários objetos Livro |

**Atenção:** o ano-base do preço é 2026. O método deve lançar exceção para 2026 ou qualquer ano anterior.
