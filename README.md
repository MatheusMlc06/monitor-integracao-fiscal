# 🧾 Monitor de Integração Fiscal

Demo de um **monitor de integração de notas fiscais entre dois ERPs** (o corporativo e o da fábrica): mostra o que integrou, o que deu erro e por quê, e permite reprocessar sem abrir chamado.

**[▶ Abrir demo online](https://matheusmlc06.github.io/monitor-integracao-fiscal/)**

> Recriação de portfólio, feita do zero com dados fictícios. A versão que desenvolvi em produção rodava em **ColdFusion + Oracle** e monitorava a integração de notas fiscais entre **SAP** e **Protheus/TOTVS**.

## Funcionalidades

- **Atualização automática**: novas notas chegam sozinhas (com pausa)
- **Indicadores clicáveis**: total, integradas, com erro, pendentes e reprocessando; clique para filtrar
- **Mensagens de erro reais de integração fiscal**: CFOP inválido, produto sem cadastro, fornecedor bloqueado, divergência de valor, timeout
- **Reprocessar** nota com erro, com contador de tentativas
- **Alerta** quando chega uma nota nova com erro
- **Filtro** por tipo (entrada, saída, devolução, transferência) e busca por NF, CNPJ, parceiro ou erro
- **Exportação** das notas com erro para CSV/Excel

## Como rodar

Abra o index.html no navegador (ou use o link da demo).

## Tecnologias

HTML · CSS · JavaScript
*(original: ColdFusion 2023 · Oracle · SAP · Protheus/TOTVS)*

---
Feito por [Matheus Lima](https://github.com/MatheusMlc06)
