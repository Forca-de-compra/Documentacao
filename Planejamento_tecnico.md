# PLANEJAMENTO TÉCNICO & ROADMAP
**Stack:** Java (Spring Boot 3) + Angular 17 + PostgreSQL

---

## 1. Arquitetura de Dados e Integração

### Banco de Dados (Postgres)
Precisaremos de tabelas espelho para performance (evitar rate-limit da API Omie).
* `tb_produto`: id_omie, nome, estoque_atual, giro_dia, giro_semana, giro_mes, ultimo_preco, data_ultima_compra, is_recorrente (bool).
* `tb_fornecedor`: id_omie, nome, cnpj.
* `tb_pedido_log`: id, data, json_enviado_omie, status.

### Jobs (Spring Scheduler)
1.  **Job Sincronização (Diário - 03:00 AM):**
    * Busca Produtos (API `ListarProdutos`).
    * Busca Estoque (API `ListarEstoque`).
2.  **Job Inteligência (Semanal):**
    * Analisa vendas dos últimos 90 dias.
    * Calcula e atualiza os campos `giro_dia`, `giro_semana`, `giro_mes` na `tb_produto`.

---

## 2. Backlog de Desenvolvimento

Organizado por prioridade.

### Épico 1: Core Backend & Integração (Sprints 1-2)
* **Story 1.1:** Criar projeto Spring Boot e configurar conexão Omie (Feign Client).
* **Story 1.2:** Implementar Job de importação de Produtos e Fornecedores.
* **Story 1.3:** Implementar lógica de cálculo de Giro (Médias de venda).
* **Story 1.4:** Criar endpoint `POST /api/pedidos` que monta o JSON e envia para Omie.

### Épico 2: Frontend Estrutural & Dashboard (Sprint 3-4)
* **Story 2.1:** Setup Angular + Tailwind/CSS Grid.
* **Story 2.2:** Tela Home: Cards de Atalho e Botão de Sync Manual.
* **Story 2.3:** Grid de Alertas: Consumir API filtrando produtos com `(estoque / giro) < 30`.

### Épico 3: O Pedido de Compra (Sprint 5-7) - *A parte mais complexa*
* **Story 3.1:** Tela de Pedido: Header com inputs de Prazos e Select de Fornecedor.
* **Story 3.2:** Super Grid: Implementar Virtual Scroll (CDK Virtual Scroll) para suportar 600+ linhas.
* **Story 3.3:** Colunas Inteligentes: Exibir Giro Dia/Sem/Mês e input de Qtd.
* **Story 3.4:** Lógica JS: Calcular "Nova Cobertura" em tempo real ao digitar.
* **Story 3.5:** Botão Sugestão IA: Lógica no front/back para preencher quantidades em massa.
* **Story 3.6:** Modal Invoice: Resumo visual e chamada final para API.

### Épico 4: Link de Preços (Sprint 8)
* **Story 4.1:** Gerar UUID para link temporário.
* **Story 4.2:** Tela pública (sem login) para fornecedor digitar preços.

---

## 3. Cronograma Estimado (12h/semana)

Considerando sua disponibilidade de 2h/dia (Seg-Sáb).

| Sprint (15 dias) | Foco Principal | Entregáveis |
| :--- | :--- | :--- |
| **Sprint 1** | Backend Base | Conexão Omie, Banco de Dados, Job de Produtos rodando. |
| **Sprint 2** | Backend Inteligência | Cálculo de Giro implementado. Endpoint de criação de pedido pronto (testado via Postman). |
| **Sprint 3** | Frontend Home | Dashboard visual e Grid de Alertas de Estoque Baixo. |
| **Sprint 4** | Frontend Pedido (Grid) | Tela de pedido abrindo, carregando produtos do banco e Virtual Scroll funcionando. |
| **Sprint 5** | Frontend Pedido (Lógica) | Inputs de cabeçalho, Lógica de Cobertura em tempo real e Sugestão IA. |
| **Sprint 6** | Integração Final & Testes | Modal Invoice, Envio real para Omie, Ajustes de UX (Link de Preço). |

**Previsão de Término do MVP:** Final de Abril/2026.