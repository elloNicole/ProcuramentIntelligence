# Requisitos

Estado: **em desenvolvimento**. Estão implementados o recebimento de cotações por e-mail (RF01) e o simulador de demonstração (RF09).

## Visão geral e escopo

Automatizar, para uma linha de produtos piloto de uma PME importadora parceira, o ciclo de cotação: receber propostas, padronizar, calcular o custo total por fornecedor, comparar e entregar o resultado após validação humana.

**Alinhamento com a ONU:** o projeto contribui principalmente com o ODS 9, Indústria, Inovação e Infraestrutura. A meta 9.3 pede mais integração das pequenas empresas às cadeias de valor e aos mercados. A automação da cotação internacional aproxima a PME do comércio exterior com custo menor e decisões mais seguras. Contribui também com o ODS 12, Consumo e Produção Responsáveis (meta 12.6), ao incluir o selo ESG como critério no escore de fornecedores, e com o ODS 8, Trabalho Decente e Crescimento Econômico (metas 8.2 e 8.3): o sistema é feito para aumentar a produtividade das pequenas e médias empresas e complementa o trabalho do comprador, sem substituí-lo. A automação elimina a digitação manual de propostas e libera tempo para análise e negociação, enquanto a decisão final continua humana.

**Fora do escopo desta fase:** emissão de documentos fiscais, desembaraço aduaneiro, pagamento e substituição do ERP ou do despachante.

## Requisitos funcionais

| ID | Requisito | Estado |
|---|---|---|
| RF01 | Monitorar uma caixa de e-mail e registrar cada cotação recebida, evitando processamento duplicado | Implementada |
| RF02 | Extrair itens, preços, prazos e condições de anexos em PDF e planilha | Planejada |
| RF03 | Aplicar regras de negócio a itens já parametrizados | Planejada |
| RF04 | Tratar com modelo de linguagem os casos fora das regras (nomenclatura divergente, incoterm ausente) e encaminhá-los à revisão | Planejada |
| RF05 | Calcular a carga tributária de importação e o custo total por fornecedor | Planejada |
| RF06 | Calcular um escore ponderado de fornecedores (preço, prazo, qualidade, pontualidade e critérios opcionais) | Planejada |
| RF07 | Exigir validação de um responsável antes do registro definitivo | Planejada |
| RF08 | Entregar os dados validados ao ERP e emitir alertas (inclusive via WhatsApp) | Planejada |
| RF09 | Simular o custo total de três propostas com dados informados pelo usuário | Implementada (demonstração) |
| RF10 | Consultar a API da Receita Federal e alíquotas ao vivo | Planejada |
| RF11 | Exibir dashboards de custos e desempenho de fornecedores | Planejada |
| RF12 | Navegar por painel, pedidos, fornecedores e materiais, com urgência por material | Implementada (protótipo) |
| RF13 | Simular impostos e custo efetivo por cenário, regime e porto | Implementada (protótipo, alíquotas ilustrativas) |
| RF14 | Revisar o pedido, justificar escolha diferente da sugerida e fechar | Implementada (protótipo) |

## Requisitos não funcionais

- **Rastreabilidade:** toda cotação e toda decisão devem ficar registradas, com a origem do dado.
- **Supervisão humana:** nenhum registro definitivo sem validação.
- **Privacidade:** dados de fornecedores e da empresa parceira não são publicados no repositório.
- **Disponibilidade:** o sistema roda em servidor próprio (VPS Linux) com serviços em contêineres.
- **Usabilidade:** interface legível em computador e celular.

## Histórias de usuário

1. Como comprador, quero receber as cotações já padronizadas para não digitar planilhas.
2. Como comprador, quero ver o custo total de cada fornecedor para não decidir só pelo preço.
3. Como gestor, quero revisar apenas os casos ambíguos para ganhar tempo sem perder controle.
4. Como gestor, quero receber alertas de cotações perto do vencimento.

## Critérios de aceitação (exemplos)

- RF02: dado um PDF de cotação do piloto, os campos obrigatórios são extraídos ou o caso é marcado para revisão.
- RF05: o custo total calculado é conferido por despachante ou contador em uma amostra de cotações.
- RF07: nenhum registro é gravado sem aprovação explícita.
- RF09: ao alterar frete, seguro ou tributos, os totais e a recomendação atualizam na hora.
