# BACKLOG & ROADMAP DE DESENVOLVIMENTO - SGCI V3.0

**Estratégia:** Desenvolvimento incremental.
**Objetivo Imediato:** MVP 1 (Sincronização e Visualização).

---

## FASE 1: MVP de Dados (Sincronização e Dashboard)
*O objetivo é ter o sistema rodando, conectado ao banco e mostrando os alertas de estoque. Sem isso, nada mais funciona.*

### Sprint 1: Backend Foundation & Omie Sync
**Foco:** Java, Spring Boot, Banco de Dados.

*   [ ] **Setup do Projeto Spring Boot 3**
    *   Configurar dependências: Spring Web, Data JPA, PostgreSQL Driver, OpenFeign, Lombok.
    *   Configurar `application.properties` com credenciais do Banco e chaves de API Omie.
*   [ ] **Modelagem de Dados (Entity)**
    *   Criar entidade `Fornecedor` (`id_omie`, `nome`, `cnpj`, `tags`).
    *   Criar entidade `Produto` (`id_omie`, `sku`, `nome`, `unidade`, `preco`, `estoque`, `fornecedor_id`).
*   [ ] **Integração Omie (Feign Client)**
    *   Implementar Client para `ListarClientes` (Com filtro de Tag "Fornecedor"). **(Baseado no doc Omie_Api_Fornecedores.md)**
    *   Implementar Client para `ListarProdutos` (Paginado). **(Baseado no doc Omie_Api_Produtos.md)**
*   [ ] **Lógica de Jobs (Service)**
    *   Criar `FornecedorService.sync()`: Upsert de fornecedores.
    *   Criar `ProdutoService.sync()`: Upsert de produtos vinculando ao fornecedor pelo CNPJ.
    *   *(Nota: Por enquanto, `estoque` e `giro` ficarão zerados ou mockados até a api de Estoque/Vendas ser mapeada).*

### Sprint 2: Frontend Dashboard & Alertas
**Foco:** Angular 17, Tailwind, Consumo de API Local.
**Entrega:** RF001, RF002.

*   [ ] **Setup Angular + Tailwind**
    *   Estrutura base, Sidebar, Header.
*   [ ] **API Backend para Frontend**
    *   Criar endpoint `GET /api/dashboard/alertas`: Retornar produtos com estoque baixo (mockar lógica de giro por enquanto, ex: `estoque < 10`).
    *   Criar endpoint `POST /api/sync`: Disparar os Jobs manualmente **(RF002)**.
*   [ ] **Tela Home (Dashboard)**
    *   Card de Status (Última sincronização).
    *   Tabela de Alertas de Ruptura **(RF001)**.
    *   Botão "Sincronizar Agora" com feedback visual (loading).

---

## FASE 2: MVP Operacional (A Tela de Pedido)
*O "Coração" do sistema. O cliente precisa testar se a grid aguenta 600 produtos sem travar.*

### Sprint 3: Estrutura do Pedido (Backend & Front)
**Foco:** Listagem performática.
**Entrega:** RF004, RF006 (Parcial).

*   [ ] **Endpoint de Pedido**
    *   `GET /api/pedidos/preparacao/{idFornecedor}`: Retorna DTO com dados do fornecedor e lista completa de produtos dele.
*   [ ] **Tela de Pedido (UI)**
    *   Header com inputs: Prazo Pagamento, Data Entrega **(RF004)**.
    *   Implementar **Angular CDK Virtual Scroll**: Renderizar lista com 500+ itens sem travar o navegador.
    *   Colunas: SKU, Nome, Estoque, Giro (Mock), Preço, Input Qtd.

### Sprint 4: Lógica de Negócio no Frontend (JS)
**Foco:** UX e Cálculos em Tempo Real.
**Entrega:** RF006 (Completo), RF005.

*   [ ] **Matemática da Grid**
    *   Criar Signals/Observables no Angular.
    *   Ao alterar `Qtd Compra` -> Recalcular `Total Item` e `Nova Cobertura` instantaneamente.
*   [ ] **Totalizadores**
    *   Barra fixa no rodapé mostrando: Total R$, Total Volumes, Peso Total.
*   [ ] **Histórico**
    *   Exibir "Última Compra" no cabeçalho (Mockado ou campo novo no Banco) **(RF005)**.

---

## FASE 3: MVP Inteligente (Integração Real & IA)
*Onde a mágica acontece. Envio para o Omie e Sugestão automática.*

### Sprint 5: Integração de Escrita (Omie)
**Foco:** Enviar o pedido pronto.
**Entrega:** RF008.

*   [ ] **Mapeamento API Pedido Omie**
    *   Estudar API `IncluirPedidoCompra` (Ainda precisamos documentar essa).
*   [ ] **Endpoint de Finalização**
    *   `POST /api/pedidos`: Recebe o JSON do front, converte para o padrão Omie e envia.
*   [ ] **Modal de Invoice**
    *   Tela de confirmação estilo "Nota Fiscal" antes de enviar **(RF008)**.

### Sprint 6: A Inteligência (Giro & Sugestão)
**Foco:** Algoritmo de Compra.
**Entrega:** RF007, RN001, RN002.

*   [ ] **API de Vendas (Omie)**
    *   Mapear e Implementar Job para buscar histórico de vendas (90 dias).
    *   Calcular `giro_dia`, `giro_semana`, `giro_mes` no Java e salvar no banco **(RN001)**.
*   [ ] **Algoritmo de Sugestão**
    *   No Front ou Back: Lógica que preenche a coluna `Qtd` automaticamente baseada em `(Giro * Dias Desejados) - Estoque Atual`.
    *   Botão "Aplicar Sugestão Inteligente" na tela de pedido **(RF007)**.

---
