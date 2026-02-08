# ![STO Wallet Icon](https://img.icons8.com/fluency/48/000000/wallet.png) Documentação da API STO Wallet

> [!NOTE]
> **Versão:** 1.0.0 | **Autor:** [ム] Menezes | **Data:** 08 de Fevereiro de 2026

## 1. Visão Geral

A API da **STO Wallet** é um sistema de carteira digital individual por usuário, projetado para gerenciar saldos e transações de forma segura e eficiente. Ela se integra com gateways de pagamento externos, como o Mercado Pago, para processar depósitos e saques, enquanto mantém um controle interno rigoroso do saldo e histórico de transações de cada usuário. O foco principal é fornecer uma base sólida, segura e escalável para o crescimento futuro.

## 2. Arquitetura e Tecnologias

A API foi construída com tecnologias modernas e princípios arquitetônicos que garantem alta performance, segurança e escalabilidade.

```mermaid
graph TD
    Client[Cliente / Frontend] -->|HTTPS/JSON| API[FastAPI Backend]
    API -->|SQLAlchemy| DB[(PostgreSQL)]
    API -->|JWT| Auth[Sistema de Autenticação]
    API -->|REST API| MP[Mercado Pago Gateway]
    MP -->|Webhooks| API
```

| Categoria           | Tecnologia/Princípio                                      |
| :------------------ | :-------------------------------------------------------- |
| **Framework**       | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) (Python 3.11) |
| **Banco de Dados**  | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white) & SQLAlchemy ORM |
| **Autenticação**    | ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white) (JSON Web Tokens) |
| **Comunicação**     | HTTPS & JSON                                              |
| **Integração**      | API do Mercado Pago                                       |
| **Estrutura**       | Separação de Responsabilidades (SoC)                      |

## 3. Estrutura do Banco de Dados

O esquema do banco de dados é fundamental para a integridade e rastreabilidade das operações. Abaixo estão as tabelas principais.

```mermaid
erDiagram
    USERS ||--|| WALLETS : "possui"
    WALLETS ||--o{ TRANSACTIONS : "origem"
    WALLETS ||--o{ TRANSACTIONS : "destino"
    WEBHOOK_LOGS {
        uuid id
        string provider
        json payload
        boolean processed
    }
    USERS {
        uuid id
        string email
        string hashed_password
        string full_name
    }
    WALLETS {
        uuid id
        uuid user_id
        float balance
        float available_balance
        float blocked_balance
    }
    TRANSACTIONS {
        uuid id
        uuid wallet_id
        uuid destination_wallet_id
        enum type
        float amount
        enum status
        string external_reference
    }
```

### Tabela: `users`
Armazena informações dos usuários.

| Campo           | Tipo          | Descrição                               |
| :-------------- | :------------ | :-------------------------------------- |
| `id`            | `String` (UUID) | Chave primária, identificador único.    |
| `email`         | `String`      | E-mail do usuário (único, indexado).    |
| `hashed_password` | `String`      | Senha do usuário (hash bcrypt).         |
| `full_name`     | `String`      | Nome completo do usuário.               |
| `created_at`    | `DateTime`    | Data e hora de criação do registro.     |

### Tabela: `wallets`
Armazena os dados da carteira de cada usuário.

| Campo             | Tipo          | Descrição                                       |
| :---------------- | :------------ | :---------------------------------------------- |
| `id`              | `String` (UUID) | Chave primária, identificador único da carteira. |
| `user_id`         | `String` (FK) | Chave estrangeira para `users.id` (única).      |
| `balance`         | `Float`       | Saldo total da carteira.                        |
| `available_balance` | `Float`       | Saldo disponível para uso.                      |
| `blocked_balance` | `Float`       | Saldo bloqueado (ex: para saques pendentes).    |
| `created_at`      | `DateTime`    | Data e hora de criação da carteira.             |
| `updated_at`      | `DateTime`    | Última atualização da carteira.                 |

### Tabela: `transactions`
Registra todas as movimentações de saldo.

| Campo                 | Tipo          | Descrição                                       |
| :-------------------- | :------------ | :---------------------------------------------- |
| `id`                  | `String` (UUID) | Chave primária, identificador único da transação. |
| `wallet_id`           | `String` (FK) | Carteira de origem/destino da transação.        |
| `destination_wallet_id` | `String` (FK) | Carteira de destino (opcional, para transferências). |
| `type`                | `Enum`        | Tipo da transação (Depósito, Saque, Transferência, etc.). |
| `amount`              | `Float`       | Valor da transação.                             |
| `status`              | `Enum`        | Status da transação (Pendente, Concluída, Cancelada, Falha). |
| `external_reference`  | `String`      | Referência externa (ex: ID do Mercado Pago).    |
| `description`         | `String`      | Descrição da transação.                         |
| `created_at`          | `DateTime`    | Data e hora de criação da transação.            |

### Tabela: `webhook_logs`
Armazena logs de notificações de webhooks recebidas.

| Campo         | Tipo          | Descrição                               |
| :------------ | :------------ | :-------------------------------------- |
| `id`          | `String` (UUID) | Chave primária, identificador único do log. |
| `provider`    | `String`      | Provedor do webhook (ex: "mercadopago"). |
| `payload`     | `JSON`        | Conteúdo completo do payload do webhook. |
| `processed`   | `Boolean`     | Indica se o webhook foi processado.     |
| `created_at`  | `DateTime`    | Data e hora de recebimento do webhook.  |

## 4. Autenticação (JWT)

A API utiliza **JSON Web Tokens (JWT)** para um fluxo de autenticação seguro e padronizado.

1.  **Registro:** Um novo usuário é criado com e-mail e senha. Uma carteira é automaticamente associada a este usuário.
2.  **Login:** O usuário envia suas credenciais (e-mail e senha) para o endpoint de login.
3.  **Token:** Em caso de sucesso, a API retorna um `access_token` (JWT).
4.  **Autorização:** O token deve ser incluído no cabeçalho `Authorization: Bearer <token>` de todas as requisições subsequentes que exigem autenticação.

## 5. Endpoints da API

<details>
<summary><strong>5.1. Autenticação (`/auth`)</strong></summary>

-   `POST /auth/register`
    -   **Descrição:** Registra um novo usuário e cria uma carteira associada.
    -   **Corpo da Requisição:** `email`, `password`, `full_name` (opcional).
    -   **Resposta:** Dados do usuário recém-criado.

-   `POST /auth/login`
    -   **Descrição:** Autentica um usuário e retorna um token de acesso JWT.
    -   **Corpo da Requisição:** `username` (e-mail), `password`.
    -   **Resposta:** `access_token`, `token_type`.

</details>

<details>
<summary><strong>5.2. Carteira (`/wallet`)</strong></summary>

-   `GET /wallet/summary`
    -   **Descrição:** Retorna o resumo do saldo da carteira do usuário autenticado.
    -   **Resposta:** `balance`, `available_balance`, `blocked_balance`.

-   `GET /wallet/transactions`
    -   **Descrição:** Retorna o histórico de transações do usuário autenticado.
    -   **Resposta:** Lista de objetos `Transaction`.

-   `POST /wallet/transfer`
    -   **Descrição:** Realiza uma transferência interna de fundos para outro usuário da plataforma.
    -   **Corpo da Requisição:** `destination_user_email`, `amount`, `description` (opcional).
    -   **Resposta:** Mensagem de sucesso ou erro.

</details>

<details>
<summary><strong>5.3. Pagamentos (`/payments`)</strong></summary>

-   `POST /payments/deposit/pix`
    -   **Descrição:** Inicia um processo de depósito via PIX, gerando um QR Code/PIX para o usuário.
    -   **Corpo da Requisição:** `amount`, `description` (opcional).
    -   **Resposta:** `transaction_id` (interno), `mp_id` (Mercado Pago), `status`, `qr_code`, `qr_code_base64`, `ticket_url`.

</details>

<details>
<summary><strong>5.4. Webhooks (`/webhooks`)</strong></summary>

-   `POST /webhooks/mercadopago`
    -   **Descrição:** Endpoint para receber notificações (webhooks) do Mercado Pago sobre o status dos pagamentos.
    -   **Corpo da Requisição:** Payload JSON enviado pelo Mercado Pago.
    -   **Resposta:** `{"status": "received"}`.
    > [!WARNING]
    > A validação da assinatura (`x-signature`) do webhook é crucial para a segurança e deve ser implementada em produção.

</details>

## 6. Fluxos de Operação

### 6.1. Depósito via PIX (Mercado Pago)

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant A as API Sto Wallet
    participant MP as Mercado Pago

    U->>F: Solicita Depósito (R$)
    F->>A: POST /payments/deposit/pix
    A->>A: Cria Transação PENDING
    A->>MP: Cria Cobrança PIX
    MP-->>A: Retorna QR Code / Link
    A-->>F: Retorna Dados do PIX
    F-->>U: Exibe QR Code
    U->>MP: Realiza Pagamento
    MP->>A: Webhook (Notificação de Pagamento)
    A->>A: Valida Webhook
    A->>A: Atualiza Transação (COMPLETED)
    A->>A: Atualiza Saldo da Carteira
    A-->>MP: HTTP 200 OK
```

1.  **Usuário Solicita:** O usuário inicia um depósito no frontend.
2.  **Frontend Chama API:** O frontend envia `POST /payments/deposit/pix` com o valor.
3.  **API Cria Transação:** A API cria uma transação `PENDING` e gera uma cobrança PIX no Mercado Pago.
4.  **API Retorna PIX:** A API retorna os dados do PIX (QR Code, etc.) para o frontend.
5.  **Usuário Paga:** O usuário realiza o pagamento do PIX.
6.  **Mercado Pago Notifica:** O Mercado Pago envia um webhook para `POST /webhooks/mercadopago`.
7.  **API Atualiza Saldo:** A API valida o webhook, atualiza a transação para `COMPLETED` e credita o saldo na carteira.

### 6.2. Saques (Fluxo Futuro)

1.  **Usuário Solicita Saque:** O usuário inicia um saque no frontend.
2.  **API Valida Saldo:** A API verifica o `available_balance`.
3.  **API Bloqueia Saldo:** O valor é movido para `blocked_balance` e uma transação `PENDING` é criada.
4.  **API Envia ao Gateway:** A solicitação de saque é enviada ao gateway de pagamento.
5.  **Gateway Confirma:** Após a confirmação, a transação é `COMPLETED` e o `blocked_balance` é ajustado.
6.  **Tratamento de Falha:** Em caso de erro, o valor é desbloqueado e a transação é marcada como `FAILED`.

### 6.3. Transferência entre Usuários

1.  **Usuário Solicita Transferência:** O usuário inicia uma transferência no frontend.
2.  **Frontend Chama API:** O frontend envia `POST /wallet/transfer` com destinatário e valor.
3.  **API Valida Saldo:** A API verifica o `available_balance` do remetente.
4.  **API Cria Transações:** Duas transações `COMPLETED` são criadas: `TRANSFER_OUT` (débito) e `TRANSFER_IN` (crédito).
5.  **API Atualiza Saldos:** Os saldos de ambas as carteiras são atualizados atomicamente.

## 7. Segurança

> [!IMPORTANT]
> A segurança é um pilar fundamental desta API. As seguintes medidas são essenciais.

-   **Tokens e Chaves:** Todas as chaves de API e tokens sensíveis são armazenados exclusivamente no backend, utilizando variáveis de ambiente (`.env`).
-   **HTTPS:** Todas as comunicações devem ocorrer via HTTPS.
-   **Validação de Entrada:** Rigorosa validação de todos os dados de entrada para prevenir ataques de injeção.
-   **Rate Limiting:** Implementação de limites de requisição para proteger contra ataques de força bruta e DoS.
-   **Logs:** Registro detalhado de eventos para auditoria e detecção de anomalias.
-   **Webhooks:** Validação da assinatura dos webhooks para garantir a autenticidade das notificações.

## 8. Configuração e Execução

### 8.1. Pré-requisitos

- Python 3.11+
- `pip` (gerenciador de pacotes Python)
- PostgreSQL (ou SQLite para desenvolvimento)

### 8.2. Instalação

1.  **Clonar o repositório:**
    ```bash
    git clone <URL_DO_REPOSITORIO>
    cd sto_wallet_api
    ```
2.  **Criar e ativar ambiente virtual:**
    ```bash
    python3.11 -m venv venv
    source venv/bin/activate
    ```
3.  **Instalar dependências:**
    ```bash
    pip install -r requirements.txt
    ```

### 8.3. Configuração do Ambiente (`.env`)

Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```ini
SECRET_KEY="sua_chave_secreta_aqui_para_jwt"
DATABASE_URL="postgresql://user:password@host:port/dbname"
MP_ACCESS_TOKEN="seu_access_token_do_mercado_pago"
MP_WEBHOOK_SECRET="seu_segredo_de_webhook_do_mercado_pago"
```

### 8.4. Execução

Para iniciar a API em modo de desenvolvimento:

```bash
cd sto_wallet_api/app
uvicorn main:app --reload
```

> [!TIP]
> A API estará disponível em `http://127.0.0.1:8000`. A documentação interativa (Swagger UI) pode ser acessada em `http://127.0.0.1:8000/docs`.

## 9. Observações Finais

Esta documentação cobre a base da API da STO Wallet. A arquitetura modular permite a fácil integração de novas regras de negócio (como taxas) e a substituição de gateways de pagamento, garantindo flexibilidade a longo prazo.
