# Dia 28: FluentValidation Pro - Regras de Negócio e Banco de Dados

Validar se um e-mail é válido é fácil. Validar se esse e-mail **já existe no banco** sem deixar sua aplicação lenta é onde o sênior se destaca.

---

## 1. Validação Assíncrona com MustAsync

O método `.MustAsync()` permite que você chame serviços externos ou bancos de dados durante a validação.

```csharp
RuleFor(x => x.Email)
    .MustAsync(async (email, cancellation) => {
        bool exists = await _repository.AnyAsync(email);
        return !exists;
    })
    .WithMessage("Este e-mail já está em uso.");
```

---

## 2. Dependências no Validador

Como os validadores são registrados no DI, você pode injetar repositórios ou serviços diretamente no construtor do validador.

---

## 3. Regras Condicionais

Nem sempre uma regra deve rodar. Use o `.When()` ou `.Unless()`.

- Exemplo: "Se o frete é internacional, o campo `Passaporte` torna-se obrigatório".

---

## 4. Lab Avançado

1. Crie um validador para `CreateOrderRequest`.
2. Injete o `IProductRepository` para verificar se os produtos solicitados realmente existem.
3. **Desafio Sênior**: Implemente uma regra que valide se a soma dos produtos não ultrapassa o limite de crédito do cliente (injetando um `ICreditService`).

---

_Status: [ ] Concluído_
