# Dia 11-14: LINQ Masterclass - Performance e Engenharia de Dados

O LINQ (Language Integrated Query) é uma das maiores inovações do C#. No entanto, mal utilizado, ele pode destruir a performance do seu servidor. Hoje vamos entender como ele funciona sob o capô.

---

## 1. Deferred Execution (Execução Adiada)

Este é o conceito mais importante. O LINQ não executa a consulta quando você a define, mas sim quando você **itera** sobre ela (um `foreach` ou um `.ToList()`).

```csharp
var query = users.Where(u => u.IsActive); // Nada aconteceu no banco aqui.
var list = query.ToList(); // AGORA a consulta foi executada.
```

> [!WARNING]
> Cuidado com o **Multiple Enumeration**. Se você usar a mesma variável `query` em dois `foreach`, você rodará a consulta no banco de dados duas vezes. Use `.ToList()` para "materializar" os dados se for usá-los mais de uma vez.

---

## 2. IQueryable vs. IEnumerable: O Diferencial Sênior

- **`IEnumerable<T>`**: Ideal para coleções em memória (Lists, Arrays). O filtro acontece no C#.
- **`IQueryable<T>`**: Ideal para Bancos de Dados (EF Core). O filtro acontece **dentro do SQL**.

### O Erro Fatal:

```csharp
IEnumerable<User> query = _context.Users; // Trás TODOS do banco para a memória
var filter = query.Where(u => u.Id == 1); // Filtra na memória (Lento!)
```

### A Forma Correta:

```csharp
IQueryable<User> query = _context.Users; // Prepara o SQL
var filter = query.Where(u => u.Id == 1).ToList(); // SQL: SELECT ... WHERE Id = 1 (Rápido!)
```

---

## 3. Expression Trees: O Tradutor de C# para SQL

Por que o EF Core consegue entender um `u => u.Name == "Adilson"` e transformar em `WHERE Name = 'Adilson'`?
Porque o `IQueryable` usa **Expression Trees**. Ele não recebe uma função compilada, mas sim uma "árvore de dados" que descreve a lógica. O Provider do EF lê essa árvore e escreve o SQL correspondente.

---

## 4. Projeções: Economizando Tráfego

Nunca peça todas as colunas se você só precisa do nome. Use `.Select()` para gerar o SQL exato:

```csharp
var names = _context.Users
    .Select(u => new { u.FirstName, u.LastName }) // SELECT FirstName, LastName ...
    .ToList();
```

---

## 5. PLINQ (Parallel LINQ)

Para cálculos pesados em coleções enormes **em memória**, você pode usar múltiplos núcleos do processador:

```csharp
var result = largeList.AsParallel()
    .Where(x => ComplexCalculation(x))
    .ToList();
```

---

## 6. Lab de Performance: O Desafio dos 100k

1. Crie uma lista com 100.000 números aleatórios.
2. Compare o tempo de execução de um `.Where()` seguido de `.First()` vs um `.FirstOrDefault()`.
3. Experimente o `.AsParallel()` e veja o uso de CPU disparar enquanto o tempo de execução cai.
4. **Desafio Sênior**: Implemente um método que receba um `IQueryable` e adicione filtros dinâmicos baseados em uma string de busca.

---

## 📚 Glossário para Entrevistas (Ultra-Detail)

- **Predicado**: Uma função que retorna verdadeiro ou falso (usada no `.Where`).
- **Materialização**: O ato de transformar uma consulta (IQueryable/IEnumerable) em uma coleção real na memória (List, Array).
- **Closure**: Como as variáveis externas são "capturadas" dentro de uma expressão LINQ.

---

## 🔗 Referências

- [📘 LINQ (Language Integrated Query) - Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/)
- [📗 LINQ Secrets and Performance - Nick Chapsas](https://www.youtube.com/results?search_query=nick+chapsas+linq)

---

_Status: [ ] Concluído_
