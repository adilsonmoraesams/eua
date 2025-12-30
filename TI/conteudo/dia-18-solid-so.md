# Dia 18: SOLID - Responsabilidade Única (S) e Aberto/Fechado (O)

Hoje vamos focar nos dois primeiros pilares do SOLID. Eles são a diferença entre um código que você tem medo de mexer e um código que aceita mudanças com naturalidade.

---

## 1. Single Responsibility Principle (SRP)

> "Uma classe deve ter apenas um motivo para mudar."

### O Alvo: "God Classes"

Se sua classe salva o usuário, envia e-mail, gera log e valida CPF, ela é um problema. Se a regra de e-mail mudar, você tem que mexer na classe que salva no banco.

- **Dica**: Se você usa "e" para descrever a classe (ex: "Ela valida **e** salva"), quebrou o SRP.

---

## 2. Open/Closed Principle (OCP)

> "Aberto para extensão, fechado para modificação."

A ideia é que você nunca deve precisar abrir um arquivo `.cs` já testado e em produção para adicionar uma nova funcionalidade. Você deve estender o comportamento através de **Herança** ou **Composição** (Interfaces).

### Exemplo Prático: Calculadora de Desconto

- **Ruim**: Usar um `switch` que você precisa alterar toda vez que surge um desconto novo.
- **Masterclass**: Criar uma interface `IDiscountStrategy`. Cada novo desconto é uma classe nova. O código original continua intacto.

---

## 3. Lab de Refatoração

1. Veja um código que usa `if/else` para tratar diferentes tipos de log (Console, Arquivo, Banco).
2. Refatore criando uma interface `ILogger`.
3. **Desafio**: Implemente um `MultiLogger` que envia o log para todos os loggers registrados sem que o chamador saiba quantos são.

---

_Status: [ ] Concluído_
