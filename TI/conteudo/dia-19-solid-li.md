# Dia 19: SOLID - Liskov Substitution (L) e Segregação de Interface (I)

Hoje vamos falar de **Contratos**. Como garantir que quem usa o seu código não seja surpreendido por comportamentos inesperados.

---

## 1. Liskov Substitution Principle (LSP)

> "Subclasses devem ser substituíveis pelas suas classes base."

Se o seu código espera uma `CestaDeFrutas`, e você passa uma `FrutaDePlastico` que lança uma exceção quando alguém tenta comer, você quebrou o LSP.

- **Resumo**: Não force uma herança se o comportamento da classe filha for "capado" ou diferente do esperado pela base.

---

## 2. Interface Segregation Principle (ISP)

> "Interfaces pequenas são melhores que interfaces gigantes."

Não force uma classe de `Usuario` a implementar um método `EnviarEmail()` se aquele usuário específico não tem e-mail.

- **Certo**: Crie `IAuthenticatable` e `IEmailable`. Use apenas o que precisar.

---

## 3. O Perigo do "NotImplementedException"

Sempre que você vir um método que lança `throw new NotImplementedException()`, ligue o radar. Quase sempre é uma quebra de ISP ou LSP. Sua interface está pedindo algo que o objeto não sabe fazer.

---

## 4. Lab de Contratos

1. Crie uma interface `IVehicle` com `StartEngine()` e `Fly()`.
2. Tente implementar em uma classe `Car`. Note o problema.
3. Segregue em `IGroundVehicle` e `IFlyingVehicle`.
4. **Desafio Sênior**: Explique como o ISP ajuda a reduzir a quantidade de Mocks necessários em Testes Unitários.

---

_Status: [ ] Concluído_
