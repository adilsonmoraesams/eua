# Dia 14: Operadores Complexos - O "Cinto de Utilidades" do .NET

Para fechar o módulo de LINQ, vamos além dos básicos `Where` e `Select`. Vamos dominar as ferramentas que resolvem problemas de manipulação de dados em uma única linha.

---

## 1. SelectMany (Achatando Listas)

Se você tem uma lista de `Clientes` e cada um tem uma lista de `Pedidos`, como pegar todos os pedidos de todos os clientes em uma única lista?

- **O jeito errado**: Dois `foreach`.
- **O jeito Masterclass**: `clientes.SelectMany(c => c.Pedidos)`.

---

## 2. Aggregate (A "Mandíbula" do LINQ)

O `Aggregate` permite acumular um valor através de uma coleção. É ideal para criar strings complexas, calcular fatoriais ou saldos de conta.

```csharp
string csv = names.Aggregate((current, next) => current + ", " + next);
```

---

## 3. Zip e SequenceEqual

- **Zip**: Une duas listas como um zíper de jaqueta. Útil para combinar nomes com idades que vêm de fontes diferentes.
- **SequenceEqual**: Verifica se duas listas são idênticas em conteúdo e ordem (muito útil em Unit Tests).

---

## 4. GroupBy e ToLookup

Agrupar dados é uma tarefa diária.

- `GroupBy`: Retorna um iterador de grupos.
- `ToLookup`: Útil quando você quer um dicionário de grupos para acesso rápido e repetido.

---

## 5. Lab: O Processador de Logs

1. Crie uma lista de strings simulando um arquivo de log (ex: "ERROR: 10:00", "INFO: 10:05").
2. Use LINQ para contar quantos erros existem.
3. Use `GroupBy` para ver a quantidade de mensagens por tipo.
4. **Desafio Sênior**: Use `SelectMany` para extrair palavras únicas de um conjunto de parágrafos e ordene-as por frequência.

---

---

## 6. Microsoft Academy / Learn (Oficial)

- [🎓 Standard Query Operators](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/standard-query-operators-overview)
- [🎓 Grouping Data with LINQ](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/grouping-data)
- [🎓 Projections and Transformations](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/projections-and-transformations)

---

_Status: [ ] Concluído_
