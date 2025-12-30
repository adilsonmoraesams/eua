# Dia 13: LINQ High-Performance - Processamento Paralelo e Memória

Performance não é apenas sobre quanto tempo demora, mas sobre quantos recursos consome. Hoje vamos aprender a processar milhões de dados sem fritar o servidor.

---

## 1. PLINQ (Parallel LINQ)

Se você tem uma coleção em memória com 1 milhão de itens e precisa fazer um cálculo pesado, por que usar apenas 1 núcleo da CPU?
O `.AsParallel()` divide o trabalho em todos os núcleos disponíveis.

```csharp
var results = hugeList.AsParallel()
    .WithDegreeOfParallelism(4) // Controle total sobre o consumo
    .Where(x => ExpensiveCalculation(x))
    .ToList();
```

---

## 2. SIMD e Vetorização (O Limite do Hardware)

O .NET moderno consegue usar instruções de hardware (SIMD) para processar múltiplos números em um único ciclo de clock. Embora o LINQ nem sempre use isso automaticamente, entender o conceito é vital para otimizações de nível sênior.

---

## 3. Alocação de Memória: O Custo Oculto

O LINQ gera alocações no **Heap**. Cada `.Where` e `.Select` cria um pequeno objeto temporário. Em loops de alta frequência, isso causa fragmentação de memória e paradas do Garbage Collector (GC).

### Dica Sênior:

Para alta performance extrema (ex: games ou sistemas de trading), às vezes é melhor usar um `for` tradicional com `Span<T>` em vez de LINQ.

---

## 4. Benchmark: A Hora da Verdade

Sempre que alguém disser "LINQ é lento", peça um benchmark.

- Use a biblioteca **BenchmarkDotNet**.
- Compare: `foreach` simples vs `LINQ` vs `Parallel LINQ`.
- **Desafio**: Descubra em qual tamanho de lista o `Parallel LINQ` começa a ser mais rápido que o `LINQ` comum (existe um custo de overhead para iniciar as threads!).

---

---

## 5. Microsoft Academy / Learn (Oficial)

- [🎓 Introduction- [🎓 Introduction to PLINQ](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/introduction-to-plinq)
- [🎓 Efficient querying with LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/standard-query-operators-overview)
- [🎓 BenchmarkDotNet official site](https://benchmarkdotnet.org/)
- [🎓 Memory management in .NET](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)

---

_Status: [ ] Concluído_
