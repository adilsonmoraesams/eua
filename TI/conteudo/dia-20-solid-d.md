# Dia 20: SOLID - Inversão de Dependência (D)

Chegamos ao "D" que amarra tudo. Sem ele, a Clean Architecture e o .NET DI Container nem existiriam.

---

## 1. O Conceito Fundamental

> "Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações."

- **Alto Nível**: Sua Regra de Negócio (ex: `OrderService`).
- **Baixo Nível**: Detalhes técnicos (ex: `SqlConnection`, `FileLogger`).

### O mundo invertido

Tradicionalmente, o `OrderService` criaria um `SqlRepository` com `new`. No SOLID, o `OrderService` pede um `IOrderRepository`. Ele não sabe (e não quer saber) se é SQL, Oracle ou um arquivo TXT.

---

## 2. Dependência vs. Injeção

- **Inversão de Dependência (Princípio)**: A teoria de que devemos usar abstrações.
- **Injeção de Dependência (Padrão/Técnica)**: O ato de passar a implementação pelo construtor.

---

## 3. Benefícios para sua Carreira

Saber explicar e aplicar o "D" do SOLID é o que distingue um desenvolvedor que apenas "usa o framework" de um verdadeiro Engenheiro de Software. Isso torna seu código:

1. **Desacoplado**: Mudanças na Infra não afetam o Domínio.
2. **Mockable**: Testes unitários tornam-se simples e rápidos.

---

## 4. Lab Final SOLID

1. Crie um `PaymentProcessor` que depende de uma classe concreta `PayPalService`.
2. Inverta a dependência criando a interface `IPaymentGateway`.
3. **Desafio**: Implemente um `FakePaymentGateway` para seus testes e veja como é fácil simular um pagamento aprovado ou rejeitado sem gastar 1 centavo no PayPal.

---

_Status: [ ] Concluído_
