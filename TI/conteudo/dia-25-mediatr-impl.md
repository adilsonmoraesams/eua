# Dia 25: MediatR - Desacoplando através de Mensagens

O MediatR é a biblioteca que torna o CQRS e a Clean Architecture divertidos de implementar no C#. Hoje vamos aprender a acabar com as controllers de 500 linhas.

---

## 1. O Padrão Mediator

Em vez de um objeto conhecer o outro diretamente, eles conversam através de um "Mediador".

- **O Request**: "Mediador, alguém aí sabe processar este `CreateUserCommand`?"
- **O Handler**: "Eu sei! Deixa comigo."

### Vantagem:

Sua controller injeta apenas `IMediator`. Ela não precisa saber quem salva no banco, quem envia e-mail ou quem valida o CPF.

---

## 2. Request e Response (Contratos)

No MediatR, tudo é baseado em contratos:

1. `IRequest<TResponse>`: Define o comando ou query e o que ele retorna.
2. `IRequestHandler<TRequest, TResponse>`: Contém a lógica de execução.

```csharp
public class GetUserQuery : IRequest<UserDto> {
    public Guid Id { get; set; }
}
```

---

## 3. Organização de Arquivos

Em projetos americanos, é comum organizar por **Features** em vez de por tipo de arquivo.

- Feature: `CreateProduct`
  - `CreateProductCommand.cs`
  - `CreateProductHandler.cs`
  - `CreateProductResponse.cs`

---

## 4. Lab Prático

1. Instale o pacote NuGet `MediatR`.
2. Crie uma Query simples para buscar um produto pelo ID.
3. Implemente o Handler que busca no seu repositório.
4. **Desafio**: Envie a Query pela Controller e note como o código ficou limpo e focado apenas no protocolo HTTP.

---

## 5. Referências Técnicas

- [📘 MediatR on GitHub](https://github.com/jbogard/MediatR)

---

_Status: [ ] Concluído_
