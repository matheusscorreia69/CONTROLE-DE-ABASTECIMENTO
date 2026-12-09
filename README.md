# CONTROLE DE ABASTECIMENTO TRIPOLONI

Painel de gestão de custos da obra, com três áreas no menu superior:

1. **Controle de Abastecimento**: lançamento e acompanhamento dos abastecimentos, inconsistências e notas fiscais pendentes de combustível.
2. **Controle de Agregados**: compras de agregados e materiais importadas da Planilha_Geral_Materiais.xlsx (obra padrão 419-SINOP) e notas fiscais pendentes desses materiais.
3. **Gestão de Pedidos e Saldos**: pedidos de compra do TOTVS com valores contratados, quantidades utilizadas e saldos (visão por quantidade ou financeira).

- Hospedagem: GitHub Pages (esta pasta).
- Dados: Firebase Firestore. Quem protege os dados são as regras do Firestore, configuradas no console do Firebase.
- Qualquer pessoa com o link vê os dados. Para lançar ou corrigir, é preciso entrar com Google usando um e-mail da lista de editores (aba Planilha → "Quem pode editar").

Arquivos:
- `index.html`: o site inteiro.
- `config.js`: configuração pública do projeto Firebase.

Agregados: cada importação grava um documento por obra e mês em `planilha/mat_<obra>_<aaaa-mm>` (linhas em JSON). Reimportar substitui esses meses, sem duplicar.

Gestão de Pedidos e Saldos (antes aba "Saldo dos pedidos" do Controle de agregados; o endereço #ag-saldo leva para #pedidos): a rotina de saldos envia os itens dos pedidos de compra do TOTVS (todos os materiais e produtos) para `entrada_saldo/<código>`; quando um editor abre o site, o envio mais novo é copiado para `planilha/saldo_geral`. Visão por quantidade ou financeira, e status UTILIZÁVEL / NÃO UTILIZÁVEL pelo valor unitário da NF (tolerância de 5% acima do pedido).

NF pendentes × pedidos (09/12/2026): a rotina de saldos (saldos_planilha.py) lê a NF_pendentes.xlsx e cruza cada nota com todos os itens dos pedidos (fornecedor pelo CNPJ, material, unidade de medida, valor unitário até o contratado + tolerância de 5% e saldo, consumido na ordem da data das notas; linhas repetidas contam uma vez). O resultado vai no mesmo documento do saldo (`json` = `{v:2, itens, nfs}`; o formato antigo, só a lista de itens, continua aceito) e aparece como faixa de alerta e aba **NF Pendentes** nas áreas de abastecimento (combustíveis) e agregados (demais materiais), e em **NF Pendentes × Pedidos** na Gestão de Pedidos e Saldos. Situações: sem pedido cadastrado, pedido sem saldo disponível, divergência de valor unitário, divergência de unidade de medida e disponível para lançamento.

Recusa de NF pelo site (09/12/2026): na relação detalhada das NF Pendentes, o administrador tem o botão **Solicitar recusa**. O pedido vai para `recusa_nf/<cnpj>_<nf>`; o painel da automação TOTVS no computador (aberto por um ADM) lê os pedidos a cada 2 minutos, baixa a DANFE no TOTVS e cria o rascunho no Outlook para a Central (nada é enviado sozinho). A situação volta por `entrada_recusa/<código>` e, com o administrador no site, é copiada para cada pedido. Regras novas: `recusa_nf`, `entrada_recusa` e `adm`.
