# Missão 02 - Testes de Criação de Conta

- **Data e Hora do Início:**  08/03/2026 - 15:00
- **Nome do Testador:** Celia Bruno  
- **Módulo:** Cadastro de Usuário

---

# Test Charter

- **Explore** o formulário de criação de conta  
- **Com** foco na validação dos campos e comportamento do formulário  
- **Para descobrir** falhas de validação, mensagens de erro e problemas no fluxo de cadastro.

---

# Tamanho da Sessão

45 minutos

---

# Condições de Teste Exploradas

| ID | Condição |
|----|----|
| CT04 | Cadastro com dados válidos |
| CT05 | Campo nome vazio |
| CT06 | Nome inválido |
| CT07 | Campo telefone vazio |
| CT08 | Telefone em formato inválido |
| CT09 | Email em formato inválido |
| CT10 | Campo email vazio |
| CT11 | Senha com menos de 8 caracteres |
| CT12 | Senha sem caractere especial |
| CT13 | Campo senha vazio |
| CT14 | Confirmação de senha diferente da senha |
| CT15 | Submissão do formulário com campos inválidos |

---

# Notas

Cadastro com dados válidos foi concluído com sucesso:

- Nome: Maria Silva  
- Telefone: 99999999999  
- Email: maria@email.com  
- Senha: 12345678@

---

# Defeitos Encontrados

- Foi possível criar conta com **todos os campos vazios**.

- Cadastro com **nome inválido** foi concluído com sucesso:
  - Maria 1234  
  - Maria #$%&  
  - " " (vazio)

- Cadastro com **telefone inválido** foi concluído com sucesso:
  - aaaaaaaaaa (letras)  
  - !"#$%&/() (caractere especial)  
  - " " (vazio)

- Cadastro com **email inválido** "email" foi concluído com sucesso.

- Cadastro com **email vazio** foi concluído com sucesso.

- Cadastro com **senhas inválidas** foi concluído com sucesso:
  - 1234@ (menos de 8 caracteres)  
  - 123456789 (sem caractere especial)  
  - " " (vazio)

- Cadastro com **senha e confirmação de senha diferentes** foi concluído com sucesso.

- Submissão do formulário com **todos os dados inválidos** foi concluída com sucesso.

---

# Perguntas

- Quais são as **regras de validação esperadas** para os campos de nome, telefone, email e senha (formato, caracteres permitidos e tamanho)?
- O sistema deveria **impedir a criação de conta quando houver campos vazios, dados inválidos ou confirmação de senha diferente**?