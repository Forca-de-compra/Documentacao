# PLANEJAMENTO DE PROJETO DE SOFTWARE
**Sistema de Gestão de Compras Inteligente (SGCI) - Versão 3.0**

**Cliente:** Realli Distribuidora  
**Responsável:** Pedro  
**Data:** 26 de Janeiro de 2026

---

## 1. Escopo do Projeto

Desenvolver uma plataforma web integrada ao ERP Omie que centralize e automatize a reposição de estoque. O sistema foca em agilidade (grid de alta performance) e inteligência (sugestão de compra baseada em giro histórico).

A aplicação terá dois grandes módulos visuais:
1.  **Dashboard de Controle:** Monitoramento de estoque crítico e gestão de cadastros.
2.  **Central de Pedidos:** Interface otimizada para criação rápida de pedidos de compra.

---

## 2. Requisitos Funcionais (RF)

### Módulo 1: Dashboard (Home)
* **[RF001] Listagem de Alertas:** O sistema deve exibir uma grid com produtos cujo estoque atual cubra menos de 30 dias de vendas (Cálculo: `Estoque / Giro Diário < 30`).
* **[RF002] Execução Manual de Job:** Botão para forçar a sincronização de estoque e produtos com o Omie imediatamente.
* **[RF003] Gerador de Link de Preço:** Funcionalidade que permite selecionar um fornecedor e gerar um link público (tokenizado) para atualização de tabela de preços externa.

### Módulo 2: Pedido de Compra
* **[RF004] Cabeçalho de Negociação:** Permitir inserção de "Prazo de Pagamento" e "Data de Entrega" previstos.
* **[RF005] Exibição de Histórico:** Mostrar data da última compra realizada com aquele fornecedor.
* **[RF006] Grid de Itens:** Exibir todos os produtos do fornecedor com as colunas:
    * *Giro:* Detalhado em Dia, Semana e Mês.
    * *Preços:* Último preço pago e Preço Atual (Cadastro).
    * *Cobertura:* Cálculo dinâmico da nova cobertura em dias.
* **[RF007] Sugestão Inteligente:**
    * Input para definir dias desejados (ex: 30).
    * Botão "Aplicar": O sistema preenche a quantidade de compra **apenas** para produtos que sejam recorrentes (histórico de compra regular) E estejam abaixo do nível de estoque desejado.
* **[RF008] Confirmação e Integração:**
    * Ao finalizar, exibir popup "Estilo Nota Fiscal" com totais.
    * Ao confirmar, enviar requisição para API Omie criando o pedido com status "Pedido de Compra Aceito".

---

## 3. Regras de Negócio (RN)

1.  **Cálculo de Giro:** O giro diário deve ser uma média ponderada dos últimos 90 dias de vendas (extraídos do Omie).
2.  **Produto Recorrente:** A sugestão automática só se aplica a produtos que tiveram saída nos últimos 30 dias ou compra nos últimos 90 dias. Produtos parados não entram na sugestão automática.
3.  **Input Vazio:** Itens com quantidade "0" ou vazios são ignorados na integração com o Omie.
4.  **Atualização de Preço:** O preço editado na Grid do pedido atualiza o valor unitário deste pedido específico, mas não altera a tabela de preços global (isso é feito pelo Link de Preço).

---