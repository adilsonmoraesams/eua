# Dia 11: LINQ Internals - O Poder do Yield e Deferred Execution

Hoje vamos abrir a "caixa preta" do LINQ. O segredo da performance do .NET não está no que o LINQ faz, mas no que ele **não faz** até o último segundo.

---

## 1. O Padrão Iterator e a Máquina de Estados

Quando você usa o LINQ, você está usando o padrão **Iterator**. O compilador do C# transforma seus métodos que usam `yield return` em uma classe privada que implementa uma máquina de estados complexa.

### Por que isso importa?

Diferente de uma lista comum, um iterador LINQ não precisa armazenar todos os itens na memória. Ele "cospe" um item por vez conforme você pede.

```csharp
public IEnumerable<int> GetNumbers() {
    yield return 1; // O código PAUSA aqui até o próximo MoveNext()
    yield return 2;
}
```

---

## 2. Deferred Execution (Execução Adiada) v2.0

A maioria dos operadores LINQ (`Where`, `Select`, `Take`) não executa nada. Eles apenas "carimbam" uma intenção de filtro.

### Exemplo de "Pilha" de Comandos:

```csharp
var query = list
    .Where(x => x > 10)  // Camada 1: Filtro
    .Select(x => x * 2); // Camada 2: Projeção
```

Nesse momento, `query` é apenas uma estrutura de dados aninhada. O código interno só rodará quando você chamar um operador de **Materialização** (`ToList`, `ToArray`, `First`, `Count`).

---

## 3. Os Perigos da "Materialização Precoce"

Se você coloca um `.ToList()` no meio de uma cadeia LINQ, você força a criação de uma cópia em memória naquele ponto, perdendo toda a otimização de "streaming" de dados.

> [!IMPORTANT] > **Regra de Ouro**: Mantenha como `IEnumerable` ou `IQueryable` o máximo de tempo possível. Só converta para Lista na camada de saída ou quando precisar de múltiplos acessos aos mesmos dados.

---

## 4. Lab: Criando seu próprio Operador LINQ

1. Crie um método de extensão para `IEnumerable<T>` chamado `CustomFilter`.
2. Use `yield return` para filtrar a lista.
3. Adicione um `Console.WriteLine` dentro do filtro para ver exatamente quando ele é chamado.
4. **Desafio**: Chame o filtro, mas não use os dados. Veja que o `Console.WriteLine` nunca aparece!

---

---

## 5. Glossário para Entrevistas (Deep)

- **Streaming**: Processar dados um a um sem carregar o conjunto inteiro.
- **Lazy Evaluation**: Só calcular o valor quando ele é solicitado.
- **MoveNext / Current**: Os dois pilares da interface `IEnumerator`.

---

## 6. Microsoft Academy / Learn (Oficial)

- [🎓 LINQ overview](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/)
- [🎓 LINQ query syntax and method syntax](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/query-syntax-and-method-syntax-in-linq)
- [🎓 Standard query operators overview](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/standard-query-operators-overview)

---

_Status: [ ] Concluído_
