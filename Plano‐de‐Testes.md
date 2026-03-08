# Plano e Estratégia de Testes

Teste técnico para avaliação de **QA Tester**.

Sistema avaliado:  
https://qa-play-sim.lovable.app/

O sistema possui duas funcionalidades principais:

- **Criação de conta**
- **Login de usuário**

Após autenticação bem-sucedida, o usuário é redirecionado para uma **tela de sucesso**.

O objetivo dos testes é identificar:

- Bugs funcionais
- Problemas de validação de dados
- Problemas de experiência do usuário
- Possíveis falhas de segurança básica

---

# 1. Estratégia de Teste

Os testes foram conduzidos utilizando **testes exploratórios baseados em missões**.

Cada missão tem como objetivo explorar um aspecto específico do sistema.

| Missão | Objetivo |
|------|------|
| Missão 01 | Avaliar consistência visual e estrutura da interface |
| Missão 02 | Explorar fluxo de criação de conta |
| Missão 03 | Explorar fluxo de login |

---

# 2. Condições de Teste

## Missão 01 – Testes visuais e template

| ID | Condição | Resultado Esperado |
|----|----|----|
| CT01 | Layout da página carregando corretamente | Interface deve renderizar corretamente sem elementos quebrados |
| CT02 | Alinhamento de campos e botões | Elementos devem estar alinhados e organizados |
| CT03 | Consistência de labels e placeholders | Textos devem ser claros e corresponder aos campos apresentados |

---

# Missão 02 – Criação de Conta

O formulário de cadastro contém os seguintes campos:

- Nome completo
- Telefone
- Email
- Senha
- Confirmar senha

Também existe a regra informada na interface:

> A senha precisa ter no mínimo 8 caracteres e 1 caractere especial.

### Condições de teste

| ID | Condição | Resultado Esperado |
|----|----|----|
| CT04 | Criar conta com todos os campos válidos | Conta criada com sucesso |
| CT05 | Criar conta com todos os campos vazios | Sistema deve impedir cadastro |
| CT06 | Criar conta com nome inválido | Sistema deve exibir erro de validação |
| CT07 | Criar conta com telefone inválido | Sistema deve exibir erro de validação |
| CT08 | Criar conta com telefone vazio | Sistema deve impedir cadastro |
| CT09 | Criar conta com email inválido | Sistema deve exibir erro de validação |
| CT10 | Criar conta com email vazio | Sistema deve impedir cadastro |
| CT11 | Criar conta com senha menor que 8 caracteres | Sistema deve impedir cadastro |
| CT12 | Criar conta com senha sem caractere especial | Sistema deve impedir cadastro |
| CT13 | Criar conta com senha vazia | Sistema deve impedir cadastro |
| CT14 | Criar conta com senha e confirmação diferentes | Sistema deve exibir erro |
| CT15 | Criar conta com todos os dados inválidos | Sistema deve impedir cadastro |

---

# Missão 03 – Login

O formulário de login possui os campos:

- Email
- Senha

### Condições de teste

| ID | Condição | Resultado Esperado |
|----|----|----|
| CT16 | Login com credenciais válidas | Usuário deve acessar a tela de sucesso |
| CT17 | Login com senha incorreta | Sistema deve exibir mensagem de erro |
| CT18 | Login com email inexistente | Sistema deve impedir acesso |
| CT19 | Login com email inválido | Sistema deve validar formato do email |
| CT20 | Login com campo email vazio | Sistema deve impedir envio |
| CT21 | Login com campo senha vazio | Sistema deve impedir envio |
| CT22 | Login com ambos campos vazios | Sistema deve validar campos obrigatórios |

---

# 3. Severidade dos Bugs

| Severidade | Descrição |
|------|------|
| Crítico | Impede o funcionamento da funcionalidade principal |
| Alto | Impacta um fluxo importante do usuário |
| Médio | Afeta experiência do usuário |
| Baixo | Problema visual ou de baixo impacto |

---

# 4. Priorização

| Prioridade | Descrição |
|------|------|
| Alta | Deve ser corrigido imediatamente |
| Média | Importante, mas não bloqueia o uso |
| Baixa | Pode ser corrigido em versões futuras |