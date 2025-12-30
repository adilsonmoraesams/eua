# Dia 3: Minimal APIs - O Motor de Alta Performance

Por que as Minimal APIs são o futuro? Hoje vamos olhar "sob o capô" do motor de roteamento do .NET 8 e entender como ele elimina o overhead das Controllers tradicionais.

---

## 1. O Request Delegate: A Mágica sem Reflexão

Nas Controllers, o .NET usa **Reflection** para descobrir métodos e atributos em tempo de execução. Nas Minimal APIs, o `WebApplication` compila as rotas em **Request Delegates** no momento do boot.

- **Resultado**: A primeira requisição é muito mais rápida (Cold Start reduzido).
- **Consumo**: Menos memória RAM, pois não precisa carregar centenas de metadados de classes de Controller.

---

## 2. Parameter Binding: Quem manda em quem?

Como o .NET decide de onde vem o dado? O motor de binding segue esta prioridade automática nas Minimal APIs:

1. **Route Values**: Se o nome coincide com `{id}` na URL.
2. **Query String**: Se está na URL após o `?`.
3. **Header**: Se você injetar o atributo `[FromHeader]`.
4. **Services**: Se o tipo está registrado no Container de DI (Injeção automática!).
5. **Body (JSON)**: Se for um objeto complexo, o .NET assume que vem do corpo da requisição.

> [!TIP]
> Você pode forçar a origem usando atributos: `([FromQuery] string name)` ou `([FromBody] User user)`.

---

## 3. Route Constraints e Defaults

Você pode criar rotas ultra-específicas que já fazem validação básica no momento do roteamento:

```csharp
// Aceita apenas inteiros entre 1 e 999
app.MapGet("/product/{id:int:range(1,999)}", (int id) => ...);

// Valor padrão se não for enviado
app.MapGet("/search/{term=all}", (string term) => ...);
```

---

## 4. Metadata e Documentação (Swagger/OpenAPI)

Embora não usem classes, as Minimal APIs são totalmente documentáveis. Você pode adicionar metadados encadeando métodos:

```csharp
app.MapGet("/users", () => ...)
   .WithName("GetUsers")
   .WithOpenApi(operation => {
       operation.Summary = "Retorna lista de usuários";
       return operation;
   });
```

---

## 5. Lab Avançado: Debug de Binding

1. Crie uma rota que receba um `int id` da rota, uma `string name` da query e um serviço `ITimeService`.
2. Tente chamar a rota invertendo as fontes de dados e veja o erro de 400 (Bad Request) que o .NET gera automaticamente com detalhes.
3. **Desafio**: Crie um tipo customizado e implemente o método `TryParse` ou `BindAsync`. Veja como o .NET usa esses métodos para injetar seu objeto complexo automaticamente na rota!

---

## 6. Glossário para Entrevistas (Ultra-Detail)

- **MapGroup**: Permite agrupar rotas (ex: `/api/v1/users`) e aplicar filtros ou autenticação em todas de uma vez.
- **Problem Details**: O padrão de resposta de erro que as Minimal APIs usam por padrão quando algo dá errado no binding.
- **IResult**: A interface que define o contrato de resposta. Você pode criar seu próprio `MyCustomResult`.

---

---

## 7. Referências Técnicas

- [📘 Minimal APIs Overview (Microsoft)](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis)
- [📗 Parameter Binding in Minimal APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/parameter-binding)
- [📙 Benchmarks: Minimal APIs vs Controllers](https://www.techempower.com/benchmarks/)

---

## 8. Microsoft Academy / Learn (Oficial)

- [🎓 Minimal APIs overview](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis)
- [🎓 Tutorial: Create a minimal API](https://learn.microsoft.com/en-us/aspnet/core/tutorials/minimal-web-api)
- [🎓 Quick reference for Minimal APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis/quick-reference)
  (Para comparação)

---

_Status do dia: [ ] Concluído_
