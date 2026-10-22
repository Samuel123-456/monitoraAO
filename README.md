## 1. Visão Geral do Sistema

O sistema consiste em uma plataforma SaaS (Multi-Tenant) focada em prover uma API de banco de dados e monitoramento de vendas para micro-SaaS ou softwares de gestão de terceiros. A plataforma permite isolamento de dados por espaços de trabalho, geração de relatórios baseados em IA e integração via API Key.

---

## 2. Requisitos do Sistema

### 2.1 Requisitos Funcionais (RF)

* **RF-001 (Autenticação):** Criar conta e iniciar sessão (Sign Up / Sign In).
* **RF-002 (Gestão de Espaços):** Criar e gerenciar espaços de trabalho independentes (Projetos/Tenants).
* **RF-003 (Gestão de Sócios/Membros):** Adicionar e gerenciar membros dentro de um Espaço com permissões distintas.
* **RF-004 (Integração):** Gerar e revogar chaves de acesso (API Keys) exclusivas por projeto.
* **RF-005 (Monitoramento):** Registrar e monitorar o fluxo de vendas recebidas via API.
* **RF-006 (Relatórios IA):** Gerar relatórios analíticos estruturados com suporte de Inteligência Artificial.
* **RF-007 (Exportação):** Enviar relatórios através de payloads JSON estruturados ou por links temporários públicos (HTML/Web).

### 2.2 Requisitos Não Funcionais (RNF)

* **RNF-001 (Escalabilidade):** Arquitetura projetada para suportar a volumetria inicial de **10.000 usuários ativos** simultâneos.
* **RNF-002 (Segurança - Auth):** Autenticação robusta (JWT) e Autorização baseada em papéis (RBAC - *Role-Based Access Control*).
* **RNF-003 (Segurança - Proteção):** Implementação obrigatória de *Rate Limiting* por API Key para evitar abusos e abusos de negação de serviço.
* **RNF-004 (Segurança - Compartilhamento):** Configuração estrita de políticas de CORS (*Cross-Origin Resource Sharing*) para consumo seguro da API.
* **RNF-005 (Disponibilidade):** Infraestrutura em nuvem resiliente com alta tolerância a falhas.
* **RNF-006 (Manutenibilidade):** Código limpo, desacoplado e documentado (ex: OpenAPI/Swagger).
* **RNF-007 (Usabilidade):** Interface administrativa responsiva seguindo a filosofia **Mobile-First**.

---

## 3. Arquitetura de Dados (Entidades)

### `Usuario` (Users)

Representa as contas globais que acessam a plataforma.

* `id` (UUID, PK)
* `nome_completo` (VARCHAR)
* `email` (VARCHAR, Unique)
* `senha_hash` (VARCHAR)
* `avatar_url` (VARCHAR, Nullable)
* `criado_em` (TIMESTAMP)
* `atualizado_em` (TIMESTAMP)

### `Espaco` (Workspaces/Tenants)

O ambiente isolado do projeto ou produto do cliente.

* `id` (UUID, PK)
* `dono_id` (UUID, FK -> `Usuario.id`)
* `nome_produto` (VARCHAR) 
* `descricao` (TEXT, Nullable)
* `api_key` (VARCHAR, Unique)
* `chave_monitoramento` (VARCHAR)
* `plano_id` (UUID, FK -> `Plano.id`)
* `data_expiracao` (TIMESTAMP)
* `criado_em` (TIMESTAMP)

### `MembroEspaco` (Workspace Members)

Tabela pivot que gerencia os sócios e permissões de acesso aos Espaços (RBAC).

* `id` (UUID, PK)
* `espaco_id` (UUID, FK -> `Espaco.id`)
* `usuario_id` (UUID, FK -> `Usuario.id`)
* `role` (ENUM: 'admin', 'editor', 'leitor')
* `criado_em` (TIMESTAMP)

### `Venda` (Sales)

Registros de transações enviados via API externa para monitoramento.

* `id` (UUID, PK)
* `espaco_id` (UUID, FK -> `Espaco.id`)
* `nome_produto` (VARCHAR)
* `preco` (DECIMAL(10,2))
* `quantidade` (INTEGER)
* `valor_total` (DECIMAL(10,2)) - *Preço x Quantidade*
* `status` (ENUM: 'pendente', 'concluida', 'cancelada')
* `descricao` (TEXT, Nullable)
* `dados_extra` (JSONB) - *Para customização flexível do cliente*
* `data_compra` (TIMESTAMP)
* `criado_em` (TIMESTAMP)

### `Relatorio` (Reports)

Dados consolidados e insights gerados por Inteligência Artificial.

* `id` (UUID, PK)
* `espaco_id` (UUID, FK -> `Espaco.id`)
* `periodo_inicio` (TIMESTAMP)
* `periodo_fim` (TIMESTAMP)
* `total_faturamento` (DECIMAL(10,2))
* `total_vendas_qtde` (INTEGER)
* `ia_insights` (TEXT / JSONB) - *Payload com a análise textual gerada pela IA*
* `token_acesso_publico` (VARCHAR, Unique) - *Para geração do link HTML temporário*
* `criado_em` (TIMESTAMP)

### `Plano` (Billing Plans)

Configurações de precificação do SaaS.

* `id` (UUID, PK)
* `nome` (VARCHAR) - *Ex: "Pay as you go", "Enterprise"*
* `tipo` (ENUM: 'pay_as_you_go', 'fixed_package')
* `limite_requisicoes` (INTEGER)
* `preco_base` (DECIMAL(10,2))

### `LogAuditoria` (Audit Logs)

Segurança e rastreabilidade interna das ações no painel.

* `id` (BIGINT, PK)
* `espaco_id` (UUID, FK -> `Espaco.id`)
* `usuario_id` (UUID, FK -> `Usuario.id`)
* `acao` (VARCHAR) - *Ex: "API_KEY_ROTATED", "MEMBER_ADDED"*
* `ip_address` (VARCHAR)
* `criado_em` (TIMESTAMP)

---

## 4. Matriz de Relacionamentos (Regras de Negócio)

| Entidade Origem | Entidade Destino | Tipo de Relação | Regra de Negócio |
| --- | --- | --- | --- |
| `Usuario` | `Espaco` | **1 : N** | Um usuário pode ser dono de múltiplos espaços (projetos). |
| `Espaco` | `MembroEspaco` | **1 : N** | Um espaço pode ter vários sócios/membros vinculados. |
| `Espaco` | `Venda` | **1 : N** | Um espaço armazena o histórico de N vendas enviadas pela API. |
| `Espaco` | `Relatorio` | **1 : N** | Um espaço gera múltiplos relatórios periódicos de IA. |
| `Plano` | `Espaco` | **1 : N** | Um plano de cobrança pode ser aplicado a vários espaços. |
