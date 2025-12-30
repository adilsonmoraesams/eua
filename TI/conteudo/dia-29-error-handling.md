# Dia 29: Global Error Handling - Resiliência no .NET 8

Middlewares de erro gigantes acabaram. Hoje vamos usar o novo padrão oficial do .NET 8 para lidar com o caos de forma elegante.

---

## 1. A Interface IExceptionHandler

Esta interface permite capturar qualquer erro não tratado na sua API e transformá-lo em uma resposta amigável para o cliente, enquanto você gera logs detalhados internamente.

---

## 2. Por que usar?

1. **Performance**: Mais eficiente que o `UseExceptionHandler` antigo.
2. **Organização**: Você pode ter múltiplos handlers (um para erros de Banco, outro para erros de Negócio).
3. **Segurança**: Nunca mostre o erro real do SQL para o usuário. Mostre uma mensagem genérica e guarde o erro real no seu log.

---

## 3. O Fluxo do Erro

1. Algo explode no Handler.
2. O .NET busca o `IExceptionHandler` registrado.
3. Você formata a resposta e retorna `true` (indicando que o erro foi tratado).

---

## 4. Lab de Estabilidade

1. Implemente uma classe `GlobalExceptionHandler`.
2. Configure-a no `Program.cs` usando `AddExceptionHandler`.
3. **Desafio**: Capture exceções do tipo `ValidationException` (do MediatR) e retorne o status code `400 (Bad Request)` com a lista de erros. Se for outro erro, retorne `500`.

---

_Status: [ ] Concluído_
