# Missão 03 - Testes de Login

- **Data e Hora do Início:**  08/03/2026 - 15:45
- **Nome do Testador:** Celia Bruno  
- **Módulo:** Autenticação (Login)

---

# Test Charter

- **Explore** o formulário de login  
- **Com** foco na validação das credenciais e comportamento do sistema  
- **Para descobrir** falhas de validação, mensagens de erro inadequadas ou problemas no fluxo de autenticação.

---

# Tamanho da Sessão

15 minutos

---

# Condições de Teste Exploradas

| ID | Condição |
|----|----|
| CT16 | Login com credenciais válidas |
| CT17 | Login com senha incorreta |
| CT18 | Login com email inexistente |
| CT19 | Login com email inválido |
| CT20 | Login com campo email vazio |
| CT21 | Login com campo senha vazio |
| CT22 | Login com ambos campos vazios |

---

# Notas

- Foram realizados testes utilizando combinações válidas e inválidas de email e senha.
- Foi observado o comportamento do sistema ao submeter o formulário com campos inválidos.
- Foi verificada a exibição de mensagens de erro e o comportamento da navegação após o login.
- Login com **email correto e senha inválida** não é realizado, conforme esperado.
- Login com **email inexistente** não é realizado, conforme esperado.

---

# Defeitos Encontrados

- Ao realizar login com **credenciais válidas**, o login é realizado com sucesso, mas uma **mensagem de erro inesperado** é apresentada.  
  - Email: maria@email.com  
  - Senha: 12345678@

- Login com **email inválido** `"email"` é realizado com sucesso e **mensagem de erro inesperado** é apresentada.

- Login com **email vazio** é realizado com sucesso e **mensagem de erro inesperado** é apresentada.

- Login com **senha vazia** é realizado com sucesso e **mensagem de erro inesperado** é apresentada.

- Login com **email e senha vazios** é realizado com sucesso e **mensagem de erro inesperado** é apresentada.

---

# Perguntas

- Qual deve ser o comportamento esperado quando o usuário inserir **credenciais inválidas**: mensagem genérica ou mensagem específica para email e senha?