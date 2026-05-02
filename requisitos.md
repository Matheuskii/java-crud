# Especificação Técnica: Sistema de Gestão de Clientes (CRUD)

Este documento detalha as regras de negócio, modelagem de dados e a arquitetura de implementação para o módulo de Clientes, seguindo padrões de desenvolvimento de nível sênior.

---

## 1. Regras de Negócio e Modelagem de Dados

### 1.1. Campos Obrigatórios e Constraints (Database Level)
Para garantir a integridade dos dados antes mesmo de chegarem à aplicação, as seguintes restrições devem ser aplicadas diretamente no banco de dados:

* **Nome:** `VARCHAR(100) NOT NULL`. (Mínimo de 3 e máximo de 100 caracteres).
* **Email:** `VARCHAR(150) NOT NULL UNIQUE`. A unicidade previne *race conditions* no cadastro de e-mails duplicados.
* **CPF:** `VARCHAR(11) NOT NULL UNIQUE`. Deve conter exatamente 11 caracteres numéricos.

### 1.2. Campos Opcionais e Auditoria
* **Telefone:** `VARCHAR(20) DEFAULT NULL`.
* **Data de Criação:** `TIMESTAMP`. Campo não editável (`UPDATABLE = FALSE`), gerado automaticamente no momento da inserção.
* **Última Atualização:** `TIMESTAMP`. Atualizado automaticamente a cada modificação no registro.

### 1.3. Mecanismo de Controle (Soft Delete)
> **💡 Regra de Ouro:** Entidades relacionadas a transações financeiras ou pedidos jamais sofrem DELETE físico.
* **Campo `Ativo`:** Representado por um booleano (ou `TINYINT(1)`) no banco.
* **Lógica:** O status inativo apenas oculta o dado das listagens gerais, preservando a integridade referencial histórica.

---

## 2. Fluxo de Implementação (Arquitetura em 5 Camadas)

### Passo 1: Migrações de Banco (Database Migrations)
Não utilize o Hibernate para criar tabelas automaticamente. Crie scripts SQL (ex: `V1__create_table_clientes.sql`) com:
* Estrutura de constraints (`UNIQUE`, `NOT NULL`).
* Criação de índices **B-Tree** nas colunas de busca frequente (`CPF`, `Email`) para garantir performance em tabelas com milhões de registros.

### Passo 2: Camada de Transferência (DTOs com Records)
Isole a Entidade JPA. Utilize `Records` para as seguintes finalidades:
1.  **DadosCadastroCliente:** Aceita todos os campos exceto ID e flag Ativo. Possui validações rigorosas.
2.  **DadosAtualizacaoCliente:** ID obrigatório. Permite alterações restritas (proíbe mudar CPF, ID ou Status).
3.  **DadosListagemCliente:** Retorna apenas o essencial (`ID`, `Nome`, `Email`) para otimizar o tráfego de rede.
4.  **DadosDetalhamentoCliente:** Exibição completa dos dados para consultas específicas.

### Passo 3: Camada de Domínio (Entidade JPA)
Mapeamento direto com o SGBD usando anotações `@Entity` e `@Table`.
* **Encapsulamento:** A entidade deve ser responsável por mudar seu próprio estado através de métodos como `inativar()` e `atualizarInformacoes(DadosAtualizacaoCliente dados)`.

### Passo 4: Camada de Persistência (Repository)
Interface estendendo `JpaRepository`.
* **Paginação:** Utilize `Pageable` em métodos como `findAllByAtivoTrue`.
* *Atenção:* Nunca retorne listas completas (`List<>`) para evitar erros de `OutOfMemoryError` em bases de dados grandes.

### Passo 5: Camada de Regras de Negócio (Service Layer)
A peça central do sistema. O `ClienteService` deve:
* Validar a existência de CPF ou E-mail antes do salvamento (lançar `RegraDeNegocioException` em caso de duplicidade).
* Verificar se o cliente está ativo antes de qualquer operação de busca ou atualização.

### Passo 6: Camada Web e Tratamento de Erros (Controller & Advice)
Exposição de 5 endpoints REST com semântica correta:
* **POST:** `201 Created` (com Header Location).
* **PUT:** `200 OK`.
* **DELETE (Lógico):** `204 No Content`.
* **Tratamento Global:** Uso de `@RestControllerAdvice` para capturar exceções e retornar JSONs formatados conforme a **RFC 7807**.

---

## 3. Checklist de Qualidade (Nível Sênior)

| Status | Tarefa Técnica | Impacto |
| :---: | :--- | :--- |
| [ ] | **Script de Migração SQL** | Garante ambientes idênticos (Dev/Prod). |
| [ ] | **Implementação de Records** | Protege contra ataques de *Mass Assignment*. |
| [ ] | **Modelagem da Entidade** | Define as regras lógicas no nível do código. |
| [ ] | **Paginação no Repository** | Previne gargalos de memória e quedas de sistema. |
| [ ] | **Service Layer** | Centraliza validações de unicidade e fluxo de negócio. |
| [ ] | **Controller REST** | Garante comunicação padronizada via HTTP Status Codes. |
| [ ] | **ControllerAdvice** | Padroniza erros para integração com o Front-end. |
| [ ] | **Testes Automatizados** | Valida caminhos felizes e fluxos de erro. |

---

## 4. Dicionário de Validações e Semântica HTTP

| Anotação | Aplicação no Domínio | Retorno HTTP (Falha) |
| :--- | :--- | :--- |
| `@NotBlank` | Nome. Impede strings vazias ou espaços. | `400 Bad Request` |
| `@Email` | Valida estrutura `usuario@dominio.com`. | `400 Bad Request` |
| `@CPF` | Valida dígito verificador do documento. | `400 Bad Request` |
| `@Size(min, max)` | Limita caracteres de Nome e Telefone. | `400 Bad Request` |
| `UNIQUE` | Impede duplicação de CPF/Email. | `409 Conflict` |

---
*Documento gerado para padronização de arquitetura backend.*
