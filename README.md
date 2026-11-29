# Aula Prática de TDD

Reprodução do exemplo de **Test-Driven Development** do livro de Kent Beck (capítulos 1 a 11), seguindo o roteiro adaptado do livro *Engenharia de Software Moderna* (Prof. Marco Tulio Valente).

O objetivo é praticar o ciclo de TDD:

1. **Vermelho:** escrever um teste que falha.
2. **Verde:** escrever o código mínimo para ele passar.
3. **Refactor:** eliminar duplicação sem quebrar os testes.

## Estrutura

```
src/Money.java        Classe final (Dollar e Franc foram removidas no último passo)
test/MoneyTest.java   Testes: multiplicação, igualdade e moeda
```

## Como rodar os testes

Requer Java e os jars `junit-4.13.2.jar` e `hamcrest-core-1.3.jar` (em uma pasta `lib`).

```powershell
mkdir out
javac -cp "lib/*" -d out src/*.java test/*.java
java -cp "out;lib/*" org.junit.runner.JUnitCore MoneyTest
```

No Linux ou macOS, o separador do classpath é `:` em vez de `;`.

Resultado esperado: `OK (3 tests)`.

## Histórico de commits

| Commit | Conteúdo |
|--------|----------|
| 1 | Classe `Dollar` (stub) e `testMultiplication` |
| 2 | `Dollar` imutável, `equals`, classe `Franc` e superclasse `Money` |
| 3 | Métodos fábrica `Money.dollar` e `Money.franc` |
| 4 | `currency()`, e atributo e construtor movidos para `Money` |
| 5 | `Money` concreta; `Dollar` e `Franc` removidas |

## Reflexão sobre TDD

- **Passos pequenos:** cada mudança foi validada com testes antes de continuar, o que dá confiança para refatorar.
- **Duplicação intencional:** `Franc` nasceu como cópia de `Dollar`. Primeiro faz-se funcionar e depois limpa-se, com os testes como rede de segurança.
- **Design guiado pelos testes:** as fábricas e `currency()` surgiram porque os testes as pediam. No final, as subclasses deixaram de ser necessárias.
- **Desafio:** exige disciplina para não se adiantar e escrever mais código do que o teste requer.
