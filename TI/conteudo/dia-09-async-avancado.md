# Dia 9: Async/Await Engineering - A Anatomia da Escalabilidade

Muitos desenvolvedores acham que `async` é apenas colocar uma palavra mágica no método. Hoje vamos entender a engenharia pesada por trás do assincronismo no .NET 8 e como ele permite que um único servidor processe milhares de conexões simultâneas.

---

## 1. A State Machine (O que o compilador faz)

Quando você marca um método como `async`, o compilador C# (Roslyn) transforma seu código em uma **Máquina de Estados (State Machine)**.

- O seu método é "picotado" em várias partes.
- Toda vez que encontra um `await`, o estado é salvo, a thread é liberada para o sistema e o compilador cria um "callback" (Continuation) para quando a tarefa terminar.

---

## 2. Thread Pool: Worker vs. IOCP

O .NET gerencia dois tipos de threads principais:

1. **Worker Threads**: Usadas para processamento pesado (CPU).
2. **I/O Completion Ports (IOCP)**: Usadas para esperar o banco de dados, rede ou disco.

> [!IMPORTANT]
> O segredo do `async` é que ele **não usa thread nenhuma** enquanto espera o banco de dados. Ele libera a thread worker para atender outro usuário, e quando o dado volta do banco, uma thread da IOCP avisa o .NET para retomar o trabalho.

---

## 3. ValueTask: Performance sem Garbage Collection

Se você tem um método assíncrono que na maioria das vezes retorna um valor que já está pronto (ex: um cache), use `ValueTask`.

- **Task**: É um objeto (Class) alocado no Heap. Gera trabalho para o GC.
- **ValueTask**: É uma estrutura (Struct). Fica na Stack. Custo de alocação zero.

---

## 4. O Perigo do Bloqueio: Thread Starvation

Se você rodar código síncrono pesado dentro de muitas tarefas, você pode "sequestrar" todas as threads do pool. O servidor vai começar a demorar para responder até travar completamente.

- **A Solução**: Nunca use `Task.Run` para tarefas que esperam o banco (I/O). Use apenas para tarefas que processam dados (CPU).

---

## 5. Parallel.ForEachAsync (.NET 6+)

Se você tem uma lista de 1000 IDs e quer buscar na API, não use um `foreach` normal com `await` (que seria sequencial). Use o processamento paralelo moderno:

```csharp
await Parallel.ForEachAsync(items, new ParallelOptions { MaxDegreeOfParallelism = 10 },
    async (item, ct) => {
        await ProcessItemAsync(item, ct);
    });
```

---

## 6. Lab Avançado: Debug de Threads

1. Crie um app que rode 100 tarefas simultâneas usando `Task.Delay`.
2. Use `ThreadPool.GetAvailableThreads` para imprimir no console quantas threads estão sendo usadas.
3. Compare o uso de threads ao usar `await Task.Delay` vs `Thread.Sleep`.
   - Observe: Com `Sleep`, o número de threads vai disparar. Com `Delay`, ele vai ficar quase intacto!

---

## 7. Glossário para Entrevistas (Ultra-Detail)

- **Execution Context**: O "balão" que carrega informações (como o usuário logado) entre as threads durante o await.
- **Deadlock**: Quando um código síncrono espera por um assíncrono que precisa da mesma thread para terminar.
- **SynchronizationContext**: O cara que decide em qual thread retomar. No ASP.NET Core ele foi removido para dar mais performance.

---

## 8. Referências Técnicas

- [📘 Async in depth (Stephen Cleary)](https://blog.stephencleary.com/2012/02/async-and-await.html)
- [📗 Threading in .NET (Microsoft)](https://learn.microsoft.com/en-us/dotnet/standard/threading/)
- [📙 Understanding ValueTask](https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/)

---

## 9. Microsoft Academy / Learn (Oficial)

- [🎓 Asynchronous programming in C#](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
- [🎓 Task-based Asynchronous Pattern (TAP)](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap)
- [🎓 Parallel.ForEachAsync in .NET 6+](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.foreachasync)

---

_Status do dia: [ ] Concluído_
