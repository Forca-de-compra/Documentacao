# API Omie: Listar Produtos (Sincronização de Catálogo)

**Contexto:** Utilizada pelo *Job de Sincronização Diário* (Spring Scheduler) para manter a base de produtos atualizada.
**Objetivo:** Atualizar cadastros (`tb_produto`), nomes, SKUs e vincular ao fornecedor (`tb_fornecedor`) via CNPJ do fabricante.

---

## 1. Dados da Requisição

Embora o objetivo seja buscar dados, a API Omie utiliza o verbo **POST** para trafegar os filtros dentro do corpo da requisição (Body).

*   **Endpoint:** `https://app.omie.com.br/api/v1/geral/produtos/`
*   **Verb:** `POST`
*   **Content-Type:** `application/json`

### Exemplo Curl (Validado)
```bash
curl -s https://app.omie.com.br/api/v1/geral/produtos/ \
 -H 'Content-type: application/json' \
 -d '{"call":"ListarProdutos","param":[{"pagina":1,"registros_por_pagina":50,"apenas_importado_api":"N","filtrar_apenas_omiepdv":"N","inativo":"N","exibir_caracteristicas":"N","exibir_obs":"N"}],"app_key":"#APP_KEY#","app_secret":"#APP_SECRET#"}'
```

### Payload de Request (JSON Body)
No Spring Boot (Feign Client ou RestTemplate), este é o objeto que deve ser enviado:

```json
{
  "call": "ListarProdutos",
  "app_key": "SUA_APP_KEY",
  "app_secret": "SUA_APP_SECRET",
  "param": [
    {
      "pagina": 1,
      "registros_por_pagina": 50,
      "apenas_importado_api": "N",
      "filtrar_apenas_omiepdv": "N",
      "inativo": "N",
      "exibir_caracteristicas": "N",
      "exibir_obs": "N"
    }
  ]
}
```

---

## 2. Estrutura de Resposta (Mapeamento DTO)

Baseado no JSON real retornado, estes são os campos que devem ser mapeados para popular a base de dados do SGCI.

### Campos Essenciais para o SGCI

| Campo JSON Omie | Coluna `tb_produto` | Tipo Java | Descrição |
| :--- | :--- | :--- | :--- |
| `codigo_produto` | `id_omie` | Long | ID único imutável (Chave Primária de vínculo). |
| `codigo` | `sku` | String | Código visual (ex: 1434). |
| `descricao` | `nome` | String | Nome do produto. |
| `unidade` | `unidade` | String | Unidade de medida (CX, UN, KG). |
| `valor_unitario` | `ultimo_preco` | BigDecimal | Preço de referência. |
| `ean` | `ean` | String | Código de barras (GTIN). |
| `ncm` | `ncm` | String | Classificação fiscal. |
| `codigo_familia` | `id_familia` | Long | ID da categoria (ex: MOLHOS). |
| `recomendacoes_fiscais.cnpj_fabricante` | `fk_fornecedor` | String | **Vital:** Vincula produto ao fornecedor na `tb_fornecedor`. |
| `info.dAlt` | - | String | Data de alteração (útil para lógica de sync incremental). |
| `info.hAlt` | - | String | Hora da alteração. |

### Exemplo de JSON de Resposta (Real)

Abaixo, um recorte do JSON real focado nos campos que serão utilizados pelo sistema.

```json
{
  "pagina": 1,
  "total_de_paginas": 47,
  "registros": 50,
  "total_de_registros": 2305,
  "produto_servico_cadastro": [
    {
      "codigo_produto": 2711062407,
      "codigo": "1434",
      "descricao": "KETCHUP - SACHE - CHAPADAO - 176UN",
      "unidade": "CX",
      "valor_unitario": 0,
      "ean": "7898911082504",
      "ncm": "2103.20.90",
      "codigo_familia": 2711059021,
      "recomendacoes_fiscais": {
        "cnpj_fabricante": "07.085.602/0001-38",
        "cupom_fiscal": "S",
        "market_place": "N"
      },
      "info": {
        "dAlt": "30/12/2025",
        "hAlt": "14:07:01",
        "uAlt": "SYNC"
      }
    },
    {
      "codigo_produto": 2712620981,
      "codigo": "2407",
      "descricao": "ACHOCOLATADO PIRAKIDS 12X1 LT",
      "unidade": "CX",
      "valor_unitario": 0,
      "ean": "17898215151811",
      "ncm": "2202.99.00",
      "recomendacoes_fiscais": {
        "cnpj_fabricante": "02.089.969/0005-30"
      },
      "info": {
        "dAlt": "30/12/2025",
        "hAlt": "13:58:38"
      }
    }
  ]
}
```

---

## 3. Atenção na Implementação Java

1.  **Paginação:** O JSON mostra `total_de_paginas: 47`. Seu Job deve ler este campo na primeira requisição e fazer um loop (`for i=2 to 47`) para buscar o restante.
2.  **CNPJ Fabricante:** Note que o campo está aninhado dentro de `recomendacoes_fiscais`. Seu DTO Java precisará de uma classe interna `RecomendacoesFiscais` ou usar `@JsonProperty("recomendacoes_fiscais") Map<String, Object> recomendacoes` para extrair o CNPJ.
3.  **Valor Unitário Zerado:** Nos exemplos reais, o `valor_unitario` veio `0`. Isso reforça a necessidade de ter a tabela de preços separada ou usar a api de `ListarEstoque` (que às vezes traz custo médio) como referência complementar, e não depender apenas deste endpoint para precificação.