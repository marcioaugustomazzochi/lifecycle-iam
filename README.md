# LifeCycle IAM — Gestão do Ciclo de Vida de Identidades com Python

---

## 📌 Descrição do Projeto

O **LifeCycle IAM** é um projeto desenvolvido em Python com foco em **Identity and Access Management (IAM)**, gerenciamento de identidades digitais e controle de acesso.

A solução simula processos do ciclo de vida de colaboradores em um ambiente organizacional, contemplando admissão (Joiner), movimentação (Mover) e desligamento (Leaver), associados à autenticação de operadores, controle de acesso baseado em funções (RBAC) e registro de auditoria.

O projeto utiliza SQLite para persistência dos dados e demonstra a aplicação de controles de segurança, segregação de responsabilidades e rastreabilidade das operações.

---

## ⚙️ Funcionalidades Implementadas

### 1. Gestão do Ciclo de Vida — Joiner, Mover e Leaver

#### Admissão (Joiner)

- Cadastro de novos colaboradores.
- Validação de informações obrigatórias.
- Verificação de e-mails duplicados.
- Registro da admissão no histórico de auditoria.
- Controle de autorização para executar a operação.

#### Movimentação (Mover)

- Atualização de departamento e cargo.
- Registro das informações anteriores e atualizadas.
- Histórico das movimentações para auditoria.
- Verificação de permissões antes da alteração.

#### Desligamento (Leaver)

- Alteração do status do colaborador para INATIVO.
- Impedimento de novo desligamento de colaborador já inativo.
- Desativação de conta de usuário vinculada, quando existente.
- Registro do evento de desligamento na auditoria.

### 2. Autenticação e Gerenciamento de Usuários

- Autenticação individual por e-mail e senha.
- Proteção de senhas utilizando PBKDF2-HMAC-SHA256, com salt aleatório.
- Controle de contas de operadores ativos e inativos.
- Associação opcional entre uma conta de operador e um colaborador.
- Provisionamento inicial seguro do administrador, sem credenciais padrão.
- Cadastro de novos usuários por operadores autorizados.
- Consulta das contas cadastradas, situação e perfis associados.
- Desativação administrativa de contas de usuários, sem exclusão dos registros.

#### Controles de Desativação de Usuários

- Operação restrita a operadores ativos com permissão administrativa.
- Confirmação antes da execução da desativação.
- Bloqueio da desativação da própria conta.
- Proteção contra a desativação do último Administrador ativo.
- Alteração do estado da conta para INATIVO.
- Preservação do cadastro e dos vínculos de perfil para fins de histórico.
- Registro automático do evento `USUARIO_DESATIVADO` na auditoria.

Contas inativas não podem realizar autenticação no sistema.

### 3. Controle de Acesso — RBAC

Implementação do modelo **Role-Based Access Control (RBAC)**, com permissões associadas aos perfis de acesso.

#### Perfis Implementados

| Perfil | Responsabilidades |
|---|---|
| RH | Admissão, movimentação, desligamento e consulta de colaboradores |
| TI | Consulta de colaboradores e auditoria |
| Auditor | Consulta de colaboradores e auditoria |
| Administrador | Acesso administrativo e gerenciamento de permissões |

O sistema realiza verificações de autorização no backend antes da execução das operações.

#### Controles Adicionais

- Atribuição e revogação de perfis.
- Suporte a múltiplos perfis por usuário.
- Proteção contra a revogação do último perfil de Administrador ativo.
- Proteção contra a desativação do último Administrador ativo.
- Registro de alterações de perfis na auditoria.
- Verificação das permissões do operador durante a execução das operações.

### 4. Auditoria e Rastreabilidade

- Registro das operações realizadas.
- Identificação do operador responsável.
- Histórico de eventos relacionados aos colaboradores.
- Registro de operações administrativas e alterações de perfis.
- Registro da criação de usuários.
- Registro automático da desativação de usuários.
- Identificação da conta desativada por ID e e-mail.
- Registro da data e hora dos eventos.
- Persistência dos registros em banco de dados SQLite.

#### Exemplos de Eventos Registrados

| Evento | Descrição |
|---|---|
| `ADMISSAO` | Registro de admissão de colaborador |
| `MOVIMENTACAO` | Alteração de departamento e cargo |
| `DESLIGAMENTO` | Desligamento de colaborador |
| `USUARIO_CRIADO` | Criação de conta de acesso |
| `PERFIL_ATRIBUIDO` | Atribuição de perfil |
| `PERFIL_REVOGADO` | Revogação de perfil |
| `USUARIO_DESATIVADO` | Desativação administrativa de conta |

---

## 🛠️ Tecnologias Utilizadas

- **Python 3** — desenvolvimento da aplicação.
- **SQLite** — persistência dos dados.
- **SQL** — consultas e operações no banco de dados.
- **PBKDF2-HMAC-SHA256** — derivação criptográfica para proteção de senhas.
- **Git** — controle de versão.
- **GitHub** — hospedagem e documentação do projeto.

---

## 📁 Estrutura do Projeto

```text
lifecycle-iam/
├── docs/
│   └── evidencias/
│       ├── 01-menu-principal.png
│       ├── 02-consulta-colaboradores.png
│       ├── 03-historico-auditoria-parte1 a 4.png
│       ├── 04-historico-auditoria-parte 2 - 5 a 7.png
│       ├── 05-validacao-protecao-administrador.md
│       ├── 06-auditoria-desativacao-usuario.png
│       └── DESCRICAO.md
│
├── modules/
│   ├── __init__.py
│   ├── admission.py
│   ├── auth.py
│   ├── bootstrap.py
│   ├── database.py
│   ├── movement.py
│   ├── rbac.py
│   └── termination.py
│
├── main.py
├── README.md
├── LICENSE
└── .gitignore
```

---

## 📸 Evidências de Funcionamento

A pasta `docs/evidencias/` contém registros dos testes realizados em ambiente local.

As evidências incluem:

- **01 — Menu Principal:** opções disponíveis no sistema.
- **02 — Consulta de Colaboradores:** visualização dos colaboradores cadastrados.
- **03 e 04 — Histórico de Auditoria:** registros das operações realizadas.
- **05 — Proteção do Administrador:** documentação do teste que confirmou o bloqueio da revogação do último perfil de Administrador ativo.
- **06 — Auditoria de Desativação de Usuário:** captura do registro de criação e posterior desativação de uma conta temporária, demonstrando o evento `USUARIO_DESATIVADO`, com identificação do operador responsável e data da operação.

### Registro de Auditoria — Desativação de Usuário

A imagem abaixo demonstra o registro da criação e posterior desativação da conta temporária, incluindo a identificação do operador responsável.

![Auditoria de Desativação de Usuário](docs/evidencias/06-auditoria-desativacao-usuario.png)

---

## 🔐 Ambiente de Desenvolvimento e Segurança

O projeto utiliza um ambiente local de simulação, com dados fictícios.

O banco de dados SQLite é armazenado localmente e não faz parte dos arquivos publicados no repositório.

As senhas dos usuários são protegidas por derivação criptográfica com PBKDF2-HMAC-SHA256 e salt aleatório.

As operações de gerenciamento de usuários e permissões são submetidas a verificações de autorização. A desativação de contas preserva os registros históricos e gera um evento de auditoria, permitindo identificar o operador responsável pela operação.

O sistema não realiza criação, alteração ou desativação de contas corporativas reais, nem possui integração com serviços externos de identidade.

Possíveis integrações com serviços de diretório e plataformas IAM poderão ser consideradas em etapas futuras, exclusivamente em ambientes de teste autorizados.

---

## 🎯 Objetivo

Aplicar conceitos de Identity and Access Management, segurança da informação, autenticação, autorização, RBAC, gestão de identidades e automação de processos.

O projeto busca demonstrar, de maneira prática, como controles de acesso e processos de gerenciamento de identidades podem contribuir para a governança e a segurança em ambientes organizacionais.

---

## 🔗 Repositório no GitHub

[LifeCycle IAM — Acessar projeto](https://github.com/marcioaugustomazzochi/lifecycle-iam)

---

## 📄 Licença

Este projeto está disponibilizado sob a licença MIT.

---

## 🚧 Status do Projeto

Projeto em desenvolvimento contínuo, com implementação de funcionalidades de gestão do ciclo de vida de identidades, autenticação, controle de acesso RBAC, gerenciamento de usuários e auditoria.
