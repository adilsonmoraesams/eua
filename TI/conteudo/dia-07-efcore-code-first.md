# Dia 7: EF Core Internals - O Motor de Rastreamento e Estado

Não basta saber usar Migrations. Um engenheiro sênior entende como o EF Core gerencia os objetos na memória e decide o que enviar para o banco de dados. Hoje vamos abrir a "caixa preta" do **Change Tracker**.

---

## 1. O Ciclo de Vida da Entidade (EntityState)

Toda vez que você mexe em um objeto vindo do banco, o EF atribui um `State` a ele:

- **Detached**: O EF não conhece o objeto (ex: um `new User()`).
- **Unchanged**: O objeto foi lido do banco e não sofreu nenhuma alteração.
- **Modified**: Você alterou uma propriedade. O EF marca para dar o `UPDATE`.
- **Added**: Marcado para `INSERT`.
- **Deleted**: Marcado para `DELETE`.

> [!IMPORTANT]
> O método `SaveChanges()` percorre todos os objetos no Change Tracker e gera os comandos SQL baseados nesses estados dentro de uma **transação automática**.

---

## 2. Shadow Properties (Propriedades Sombra)

E se você quiser ter uma coluna `LastUpdated` no banco de dados, mas não quer sujar sua classe de modelo C# com essa propriedade? O EF permite criar propriedades que só existem no banco e no Change Tracker.

```csharp
modelBuilder.Entity<Blog>().Property<DateTime>("LastUpdated");
```

Como ler/escrever?

```csharp
context.Entry(myBlog).Property("LastUpdated").CurrentValue = DateTime.UtcNow;
```

---

## 3. Value Converters: Flexibilidade de Tipos

Imagine que você tem uma lista de strings `Tags` ou um `Enum` e quer guardar como texto simples no banco de dados para facilitar a leitura manual.

```csharp
modelBuilder.Entity<Task>()
    .Property(e => e.Status)
    .HasConversion(
        v => v.ToString(), // Para o Banco
        v => (StatusEnum)Enum.Parse(typeof(StatusEnum), v) // Para o C#
    );
```

---

## 4. Backing Fields: Encapsulamento Real

O EF Core pode escrever dados diretamente em campos privados (`_name`), ignorando os métodos `set` públicos. Isso permite que você tenha lógica de validação pesada no `set` sem quebrar o carregamento dos dados vindos do banco.

---

## 5. Lab Avançado: O Auditor de Estado

1. Crie um `DbContext` com uma entidade `Customer`.
2. Busque um Customer do banco.
3. Altere o nome dele.
4. **Desafio**: Antes de dar `SaveChanges`, imprima no console o estado da entidade usando `_context.Entry(customer).State`.
5. Tente mudar o estado manualmente para `EntityState.Unchanged` e dê `SaveChanges`. O que acontece com o banco de dados? (Dica: Nada será alterado!)

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **Snapshot Change Tracking**: O EF guarda uma cópia do objeto original na memória para comparar com o atual e saber o que mudou.
- **Concurrency Token**: O uso de `[Timestamp]` para evitar que dois usuários sobrescrevam o mesmo dado ao mesmo tempo (Optimistic Concurrency).
- **Identity Map**: Se você pedir o usuário ID 5 duas vezes na mesma request, o EF retorna a mesma instância de memória.

---

---

## 7. Referências Técnicas

- [📘 Change Tracking in EF Core](https://learn.microsoft.com/en-us/ef/core/change-tracking/)
- [📗 Shadow and Indexer Properties](https://learn.microsoft.com/en-us/ef/core/modeling/shadow-properties)
- [📙 Value Converters](https://learn.microsoft.com/en-us/ef/core/modeling/value-conversions)

---

## 8. Microsoft Academy / Learn (Oficial)

- [🎓 EF Core Documentation](https://learn.microsoft.com/en-us/ef/core/)
- [🎓 Creating a model with EF Core](https://learn.microsoft.com/en-us/ef/core/modeling/)
- [🎓 EF Core - Change Tracking](https://learn.microsoft.com/en-us/ef/core/change-tracking/)

---

_Status do dia: [ ] Concluído_
