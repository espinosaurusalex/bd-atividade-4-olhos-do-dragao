Visão Geral do Projeto

Este repositório contém o modelo relacional (esquema e dados) para o sistema de gerenciamento de um RPG/Jogo online, seguindo as melhores práticas de normalização (1FN, 2FN, 3FN).

O projeto está organizado em scripts SQL, permitindo a criação e manipulação rápida do banco de dados em qualquer ambiente MySQL/PostgreSQL.

---

 Pré-requisitos

Para configurar e executar este banco de dados, você precisará de:

1.  Um Servidor **MySQL** (ou outro SGBD como PostgreSQL).
2.  Um Cliente SQL (Ex: **MySQL Workbench**, **DBeaver** ou **pgAdmin**) para executar os scripts.

---

Guia de Execução

Siga os passos abaixo na ordem para configurar o banco de dados e popular os dados de teste.

 Passo 1: Configuração Inicial

1.  **Criar o Banco de Dados:** Conecte-se ao seu SGBD e execute o seguinte comando para criar o ambiente vazio:
    ```sql
    CREATE DATABASE olhos_do_dragao;
    USE olhos_do_dragao;
    ```
2.  **Verificar o Arquivo de Estrutura:** O script principal de criação está em `01_schema/02_create_tables.sql`. Ele já contém comandos `DROP TABLE` para permitir que você o execute várias vezes sem erros.

 Passo 2: Criar o Esquema e Estrutura

1.  **Abrir o Script:** Abra o arquivo `01_schema/02_create_tables.sql` no seu cliente SQL.
2.  **Executar:** Execute todos os comandos contidos no arquivo.
    * **Resultado:** Todas as 12 tabelas (Jogador, Personagem, Inventario, etc.) serão criadas, com suas Chaves Primárias e Estrangeiras.

 Inserir Dados de Teste

1.  **Abrir o Script:** Abra o arquivo `02_data/01_insert_data_inicial.sql`.
2.  **Executar:** Execute todos os comandos `INSERT INTO`.
    * **Resultado:** O banco de dados será populado com dados de exemplo (Alice, Kael, missões, itens, etc.).

---

 Como Usar o Banco de Dados

Os scripts na pasta `03_queries` demonstram as principais operações que você pode fazer.

| Arquivo | Comando Principal | Objetivo |
| :--- | :--- | :--- |
| `03_queries/01_select_consultas.sql` | `SELECT` | Executar consultas complexas (JOINs, GROUP BY) para extrair dados. |
| `03_queries/02_dml_operacoes.sql` | `UPDATE`, `DELETE` | Testar a manipulação e modificação de dados (atualizar níveis, deletar jogadores, etc.). |

 Exemplo de Uso:
Para listar todos os personagens e seus níveis, abra o arquivo `01_select_consultas.sql` e execute a primeira consulta `SELECT`.

---