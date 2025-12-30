# Dia 24: CQRS Theory - O Poder da Segregação

Hoje vamos quebrar um dos maiores mitos do desenvolvimento: a ideia de que o mesmo modelo que salva dados deve ser o mesmo que lê dados.

---

## 1. O que é CQRS?

**Command Query Responsibility Segregation**.

- **Command**: Eu ordeno que o sistema mude. (Ex: `FazerPedido`).
- **Query**: Eu pergunto algo ao sistema. (Ex: `ListarMeusPedidos`).

### Por que separar?

Em sistemas grandes, as consultas de leitura são 100x mais frequentes que as escritas. Se você usa o mesmo modelo complexo de Domínio para ler, sua performance sofre.

---

## 2. A Evolução do Banco de Dados

No CQRS avançado, você pode ter:

- **Write Database**: Um SQL Server normalizado para garantir a integridade.
- **Read Database**: Um banco NoSQL ou Redis com dados já "mastigados" e prontos para a tela, sem precisar de Joins complexos.

---

## 3. Benefícios Arquiteturais

1. **Escalabilidade Independente**: Você pode escalar apenas o servidor de leitura.
2. **Segurança**: Comandos podem ter validações pesadas; Queries podem ser ultra-rápidas.
3. **Foco no Negócio**: Seus comandos representam ações de negócio reais, não apenas "updates de tabela".

---

## 4. Lab Conceitual

1. Pense em um sistema de E-commerce.
2. Desenhe como seria o modelo de escrita de um `Produto` (com estoque, custo, fornecedor).
3. Desenhe como seria o modelo de leitura do mesmo `Produto` para a home do site (apenas Nome, Preço e Imagem).
4. **Desafio**: No seu projeto atual, identifique uma consulta que faz muitos `Joins`. Como ela poderia ser simplificada para uma única tabela de leitura?

---

_Status: [ ] Concluído_
