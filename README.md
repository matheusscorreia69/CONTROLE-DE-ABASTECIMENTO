# CONTROLE DE ABASTECIMENTO TRIPOLONI

Site com dois controles, escolhidos no topo da página:

- **Controle de abastecimento**: lançar e acompanhar os abastecimentos dos veículos das obras.
- **Controle de agregados**: acompanhar as compras de agregados (brita, pedrisco, pó de pedra, rachão, areia…) importadas da Planilha_Geral_Materiais.xlsx, com a obra escolhida na importação (padrão 419-SINOP).

- Hospedagem: GitHub Pages (esta pasta).
- Dados: Firebase Firestore. Quem protege os dados são as regras do Firestore, configuradas no console do Firebase.
- Qualquer pessoa com o link vê os dados. Para lançar ou corrigir, é preciso entrar com Google usando um e-mail da lista de editores (aba Planilha → "Quem pode editar").

Arquivos:
- `index.html`: o site inteiro.
- `config.js`: configuração pública do projeto Firebase.

Agregados: cada importação grava um documento por obra e mês em `planilha/mat_<obra>_<aaaa-mm>` (linhas em JSON). Reimportar substitui esses meses, sem duplicar.

Saldo dos pedidos (aba em Controle de agregados): a rotina de saldos envia os itens dos pedidos de compra do TOTVS (todos os materiais e produtos) para `entrada_saldo/<código>`; quando um editor abre o site, o envio mais novo é copiado para `planilha/saldo_geral`. Visão por quantidade ou financeira, e status UTILIZÁVEL / NÃO UTILIZÁVEL pelo valor unitário da NF (tolerância de 5% acima do pedido).
