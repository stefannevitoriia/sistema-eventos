# Sistema de Gerenciamento de Eventos

## Sobre o projeto

Sistema web desenvolvido como projeto acadêmico, com o objetivo de facilitar o gerenciamento e a organização de eventos por meio de uma aplicação web.

A aplicação reúne autenticação de usuários, cadastro e listagem de eventos e agendamento de participação. Os dados são armazenados em arquivos JSON, sem necessidade de banco de dados.

## Funcionalidades

- Cadastro de novos usuários, login e logout.
- Página inicial com mensagem de boas-vindas, menu de navegação e resumo dos próximos eventos.
- Cadastro de novos eventos, com validação no navegador e no servidor.
- Listagem de eventos e visualização dos detalhes de cada um.
- Agendamento em eventos, sem permitir que o mesmo usuário agende o mesmo evento duas vezes.
- Tela "Meus agendamentos", que exibe somente os agendamentos do usuário conectado.
- Cancelamento de agendamentos, com tela de confirmação.
- Proteção das páginas internas (é necessário estar logado) e proteção CSRF nos formulários que gravam dados.

## Tecnologias utilizadas

- PHP (armazenamento em arquivos JSON)
- JavaScript
- CSS
- HTML

## Estrutura do projeto

```text
sistema-eventos/
├── css/
│   └── estilo.css            # identidade visual do sistema
├── dados/
│   ├── agendamentos.json     # agendamentos dos usuários
│   ├── eventos.json          # eventos cadastrados
│   └── usuarios.json         # usuários cadastrados
├── js/
│   ├── auth.js               # validações de login e cadastro, mostrar/ocultar senha
│   ├── criar-evento.js       # validação do formulário de evento
│   └── scripts.js            # JavaScript compartilhado das páginas internas
├── agendar.php               # registra o agendamento em um evento
├── cadastro.php              # criação de conta
├── cancelar.php              # confirmação e cancelamento de agendamento
├── criar-evento.php          # cadastro de eventos
├── detalhes.php              # detalhes de um evento
├── eventos.php               # lista de eventos
├── funcoes.php               # funções compartilhadas (JSON, sessão, mensagens, CSRF)
├── index.php                 # redireciona para o início ou para o login
├── inicio.php                # página inicial
├── login.php                 # login
├── logout.php                # encerra a sessão
├── menu.php                  # menu de navegação reutilizado nas páginas
├── meus-agendamentos.php     # agendamentos do usuário conectado
└── README.md
```

## Como executar

### Requisitos

- PHP 7.4 ou superior (recomendado PHP 8+).
- Não é necessário banco de dados.

### Opção 1: servidor embutido do PHP

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/stefannevitoriia/sistema-eventos.git
   cd sistema-eventos
   ```
2. Confirme que a pasta `dados/` contém `usuarios.json`, `eventos.json` e `agendamentos.json`, cada um com pelo menos `[]`.
3. Garanta que o PHP tenha permissão de escrita na pasta `dados/`.
4. Inicie o servidor na pasta do projeto:
   ```bash
   php -S localhost:8000
   ```
5. Acesse <http://localhost:8000> no navegador.

### Opção 2: XAMPP

1. Copie a pasta `sistema-eventos` para `C:\xampp\htdocs\`.
2. No painel do XAMPP, inicie o **Apache**.
3. Acesse <http://localhost/sistema-eventos>.

### Primeiro acesso

1. Em **Cadastre-se**, crie uma conta e faça login.
2. Use **Cadastrar evento** no menu para criar eventos (ou preencha o `eventos.json`).
3. Agende eventos e acompanhe-os em **Meus agendamentos**.

## Formato dos dados

**eventos.json**
```json
[
  {
    "id": 1,
    "nome": "Workshop de PHP",
    "descricao": "Introdução prática ao PHP.",
    "data": "2026-12-10",
    "horario": "19:00",
    "local": "Auditório A",
    "criado_por": 1
  }
]
```

**agendamentos.json** (gerado pelo sistema)
```json
[
  { "id": 1, "usuario_id": 1, "evento_id": 1, "agendado_em": "2026-11-30 14:30:00" }
]
```

**usuarios.json** (gerado pelo sistema; as senhas são guardadas com hash)

## Objetivo acadêmico

O projeto tem como finalidade aplicar conhecimentos de desenvolvimento web, organização de código, autenticação de usuários e implementação de funcionalidades para gerenciamento de eventos.

## Divisão de tarefas

- **Agendamentos:** agendar, cancelar e "Meus agendamentos".
- **Página inicial e integração visual:** página inicial, menu, CSS, JavaScript compartilhado e README.
- **Autenticação:** login, cadastro e logout.
- **Eventos:** cadastro, listagem e detalhes.

## Colaboradores

Projeto desenvolvido em equipe.

- Stefanne Dias
- Lívia Borges
- Anne Teixeira
- Fernando Gomes
- Pedro Augusto

## Repositório

[GitHub – Sistema de Gerenciamento de Eventos](https://github.com/stefannevitoriia/sistema-eventos)
