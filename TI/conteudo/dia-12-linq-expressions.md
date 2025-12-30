# Dia 12: Expression Trees - O Tradutor SQL do LINQ

Ontem vimos como o LINQ funciona em memória. Hoje veremos como ele funciona no Banco de Dados. Como diabos o C# transforma `u => u.Name == "Adilson"` em `SELECT * FROM Users WHERE Name = 'Adilson'`?

---

## 1. Func<T> vs. Expression<Func<T>>

Esta é a pergunta que separa os juniores dos seniores em entrevistas americanas.

- **`Func<T>`**: É um **delegado**. É código compilado (binário) que o processador executa.
- **`Expression<Func<T>>`**: É uma **árvore de dados**. É uma estrutura que descreve a lógica. O .NET pode ler essa estrutura como se fosse um arquivo e decidir o que fazer com ela.

### Por que o EF Core usa Expressions?

Porque ele não pode executar o código C# dentro do SQL Server. Ele precisa ler o "desenho" da sua lógica e escrever o SQL equivalente.

---

## 2. Anatomia de uma Expression Tree

Uma expressão como `x > 5` é quebrada em:

1. **Parameter**: `x`
2. **Binary Operator**: `Greater Than`
3. **Constant**: `5`

O EF Core percorre essa árvore (Visitor Pattern) e gera a string SQL.

---

## 3. O Dilema do IQueryable

Quando você usa um `IQueryable`, você está enviando `Expressions` para o provedor do banco de dados.

> [!WARNING]
> Se você tentar usar uma função C# que o SQL não conhece (ex: `Where(u => MinhaFuncaoCustomizada(u.Name))`), o EF Core vai dar erro ou, pior, vai baixar todos os dados para a memória para tentar rodar a função lá.

---

## 4. Lab: Construindo uma Expressão Manualmente

1. Use o namespace `System.Linq.Expressions`.
2. Tente criar a expressão `x => x + 1` usando código (Expression.Parameter, Expression.Add, etc).
3. Compile a expressão usando `.Compile()` e execute-a.
4. **Desafio Sênior**: Explique por que filtros dinâmicos em telas de busca avançada são muito mais performáticos quando feitos com `Expression Trees`.

---

---

## 5. Microsoft Academy / Learn (Oficial)

- [🎓 Expression Trees in C#](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/expression-trees/)
- [🎓 IQueryable Interface](https://learn.microsoft.com/en-us/dotnet/api/system.linq.iqueryable)
- [🎓 How to use expression trees to build dynamic queries](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/expression-trees/expression-trees-execution)
- [🎓 Execute expression trees](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/expression-trees/how-to-execute-expression-trees)

---

_Status: [ ] Concluído_
