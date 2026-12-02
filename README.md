# 🐾 Clínica Veterinária Pet Feliz

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-100%25-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-concluído-success?style=for-the-badge)

Projeto de **modelagem de banco de dados relacional** e **operações CRUD** em SQL para o gerenciamento de uma clínica veterinária, desenvolvido em **PostgreSQL** por meio da plataforma **Supabase**.

---

## 📖 Sobre o projeto

A **Clínica Veterinária Pet Feliz** é um projeto **100% em SQL** que simula a estrutura de dados de uma clínica veterinária real. Ele cobre o ciclo completo de informações necessárias para o dia a dia do negócio:

- cadastro de **tutores** (donos) e seus **animais**;
- cadastro dos **veterinários** responsáveis pelos atendimentos;
- registro de **consultas** e seus respectivos diagnósticos;
- controle de **vacinação**, incluindo a data da próxima dose.

O projeto não possui interface gráfica nem back-end: o foco é exclusivamente a **camada de dados**, demonstrando como estruturar, relacionar, popular e manipular informações de forma organizada, consistente e segura.

---

## 🎯 Objetivos

- Aplicar os conceitos de **modelagem relacional** (entidades, atributos e relacionamentos).
- Garantir a **integridade dos dados** por meio de chaves primárias, chaves estrangeiras e restrições (`NOT NULL`, `UNIQUE`, `CHECK`).
- Implementar as quatro operações fundamentais de manipulação de dados: **Create, Read, Update e Delete (CRUD)**.
- Documentar o projeto de forma clara, facilitando a leitura e a reprodução por qualquer pessoa.

---

## 🛠 Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| **SQL** | Linguagem utilizada em todo o projeto |
| **PostgreSQL** | Sistema gerenciador de banco de dados relacional |
| **Supabase** | Plataforma que hospeda o PostgreSQL e fornece o *SQL Editor* para execução dos scripts |
| **Mermaid** | Geração do diagrama de entidade e relacionamento presente neste README |

---

## 🗂 Modelagem do banco de dados

O banco é composto por **6 tabelas** relacionadas entre si:

### Regras de relacionamento

- Um **tutor** pode ter **vários animais**; cada animal pertence a **um único tutor**.
- Um **animal** pode ter **várias consultas** e **várias vacinações**.
- Um **veterinário** pode realizar **várias consultas** e **aplicar várias vacinas**.
- A tabela **vacinacoes** resolve o relacionamento entre animais e vacinas, registrando cada aplicação individualmente.

---

## 📚 Dicionário de dados

### `tutores`
Armazena os responsáveis pelos animais.

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `bigint` | PK, identity | Identificador único |
| `nome` | `varchar(100)` | NOT NULL | Nome completo |
| `cpf` | `varchar(14)` | NOT NULL, UNIQUE | CPF do tutor |
| `telefone` | `varchar(20)` | — | Telefone de contato |
| `email` | `varchar(120)` | UNIQUE | E-mail de contato |
| `criado_em` | `timestamptz` | DEFAULT `now()` | Data de cadastro |

### `animais`
Armazena os pacientes da clínica.

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `bigint` | PK, identity | Identificador único |
| `tutor_id` | `bigint` | FK → `tutores.id`, NOT NULL | Tutor responsável |
| `nome` | `varchar(60)` | NOT NULL | Nome do animal |
| `especie` | `varchar(30)` | NOT NULL | Ex.: cão, gato, ave |
| `raca` | `varchar(60)` | — | Raça do animal |
| `data_nascimento` | `date` | — | Data de nascimento |
| `peso_kg` | `numeric(5,2)` | CHECK (> 0) | Peso em quilogramas |

### `veterinarios`
Armazena os profissionais da clínica.

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `bigint` | PK, identity | Identificador único |
| `nome` | `varchar(100)` | NOT NULL | Nome completo |
| `crmv` | `varchar(20)` | NOT NULL, UNIQUE | Registro profissional |
| `especialidade` | `varchar(60)` | — | Área de atuação |

### `consultas`
Armazena os atendimentos realizados ou agendados.

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `bigint` | PK, identity | Identificador único |
| `animal_id` | `bigint` | FK → `animais.id`, NOT NULL | Animal atendido |
| `veterinario_id` | `bigint` | FK → `veterinarios.id`, NOT NULL | Veterinário responsável |
| `data_hora` | `timestamptz` | NOT NULL | Data e hora do atendimento |
| `motivo` | `text` | NOT NULL | Motivo da consulta |
| `diagnostico` | `text` | — | Diagnóstico registrado |
| `status` | `varchar(20)` | CHECK (`agendada`, `realizada`, `cancelada`) | Situação da consulta |
| `valor` | `numeric(10,2)` | CHECK (>= 0) | Valor cobrado |

### `vacinas`
Catálogo de vacinas disponíveis.

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `bigint` | PK, identity | Identificador único |
| `nome` | `varchar(80)` | NOT NULL, UNIQUE | Nome da vacina |
| `descricao` | `text` | — | Descrição / finalidade |

### `vacinacoes`
Histórico de aplicações de vacinas.

| Coluna | Tipo | Restrições | Descrição |
|---|---|---|---|
| `id` | `bigint` | PK, identity | Identificador único |
| `animal_id` | `bigint` | FK → `animais.id`, NOT NULL | Animal vacinado |
| `vacina_id` | `bigint` | FK → `vacinas.id`, NOT NULL | Vacina aplicada |
| `veterinario_id` | `bigint` | FK → `veterinarios.id`, NOT NULL | Profissional que aplicou |
| `data_aplicacao` | `date` | NOT NULL | Data da aplicação |
| `proxima_dose` | `date` | — | Data prevista do reforço |

---

## 🚀 Como executar o projeto

Não é necessário instalar nada na máquina local. Basta uma conta gratuita no Supabase.

1. **Crie uma conta** em [supabase.com](https://supabase.com) e inicie um **novo projeto**.
2. No menu lateral, acesse o **SQL Editor**.
3. Execute os scripts **na ordem abaixo**, copiando o conteúdo de cada arquivo e clicando em **Run**:

| Ordem | Arquivo | Função |
|---|---|---|
| 1 | `sql/01_create_tables.sql` | Cria as tabelas, chaves e restrições |
| 2 | `sql/02_insert_data.sql` | Popula o banco com dados de exemplo |
| 3 | `sql/03_select.sql` | Consultas de leitura |
| 4 | `sql/04_update.sql` | Exemplos de atualização |
| 5 | `sql/05_delete.sql` | Exemplos de exclusão |

4. Confira os resultados na aba **Table Editor** para visualizar as tabelas e os dados.

> 💡 A ordem importa: as tabelas dependentes (`animais`, `consultas`, `vacinacoes`) só podem ser criadas e populadas depois das tabelas das quais dependem (`tutores`, `veterinarios`, `vacinas`).

---

## 💼 Competências demonstradas

- Modelagem de dados relacional e normalização
- Criação de diagrama de entidade e relacionamento (DER)
- **DDL** — `CREATE TABLE`, definição de tipos, chaves primárias e estrangeiras
- **DML** — `INSERT`, `SELECT`, `UPDATE` e `DELETE`
- Integridade referencial e restrições de domínio (`CHECK`, `UNIQUE`, `NOT NULL`)
- Consultas com `JOIN`, filtros, ordenação e funções de data
- Uso do PostgreSQL por meio do Supabase
- Documentação técnica clara e organizada

---

## 👤 Autor

**[Seu Nome]**

- 💼 LinkedIn: [linkedin.com/in/seu-usuario](https://linkedin.com/in/seu-usuario)
- 🐙 GitHub: [github.com/seu-usuario](https://github.com/seu-usuario)
- 📧 E-mail: seu-email@exemplo.com

---

<p align="center">Feito com 💙 e muito SQL.</p>
