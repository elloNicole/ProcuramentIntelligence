# Imports Intelligence

Sistema que automatiza cotações de importação e a escolha de fornecedores com apoio de inteligência artificial. O foco são pequenas e médias empresas importadoras. Ele trabalha ao lado do ERP: lê as propostas, padroniza os dados, calcula o custo total de cada fornecedor e entrega o resultado depois que uma pessoa valida a decisão.

**Objetivos de Desenvolvimento Sustentável da ONU:** o projeto se alinha principalmente ao ODS 9, Indústria, Inovação e Infraestrutura. A meta 9.3 pede mais integração das pequenas empresas às cadeias de valor e aos mercados. Ao tirar o trabalho manual da cotação internacional, o sistema ajuda a PME a importar com custo menor e decisões mais seguras. Ele contribui também com o ODS 12, Consumo e Produção Responsáveis: a meta 12.6 incentiva as empresas a adotar práticas sustentáveis, e o escore de fornecedores reserva 20% do peso ao selo ESG. Por fim, apoia o ODS 8, Trabalho Decente e Crescimento Econômico, nas metas 8.2 e 8.3: o sistema é feito para aumentar a produtividade e fortalecer o crescimento das pequenas e médias empresas. A IA complementa o trabalho do comprador, sem substituí-lo: elimina a digitação manual de propostas e libera tempo para análise e negociação, enquanto a decisão final continua humana.

**Projeto Interdisciplinar 1** · Gestão da Tecnologia da Informação · IFPR Câmpus Pinhais · 4º período · 2026.02

**Equipe:** Nicole Ribeiro de Mello e João Paulo Carvalho Lima

> Versão beta. O recebimento de cotações por e-mail já funciona. O protótipo navegável e o simulador de custos também estão prontos e usam **dados fictícios**. As demais etapas da automação estão planejadas.

## Problema

Nas PMEs importadoras a cotação internacional costuma ser manual. As propostas chegam por e-mail em formatos diferentes e alguém digita tudo em planilhas. Isso consome tempo, gera erros e dificulta comparar fornecedores pelo **custo total** em vez do preço de tabela.

## Estado das funcionalidades

| Funcionalidade | Estado |
|---|---|
| Recebimento de cotações por e-mail | Implementada |
| Protótipo navegável com painel, pedidos e revisão humana | Implementada com dados fictícios |
| Simulador de custos e impostos | Implementada com alíquotas ilustrativas |
| Extração de PDF e planilha com IDP | Planejada |
| Triagem por regras e IA nas exceções | Planejada |
| Cálculo real da carga tributária e do custo total | Planejada |
| Escore comparativo de fornecedores | Planejada |
| Validação humana antes do registro | Planejada |
| Entrega ao ERP, alertas via WhatsApp e dashboards | Planejada |
| Consulta à API da Receita Federal | Planejada |

## Estrutura do repositório

```
.
├── index.html               página do projeto no GitHub Pages
├── prototipo-simples.html   protótipo guiado em quatro passos
├── prototipo.html           protótipo completo com painel, pedidos e revisão
├── simulador.html           simulador de custos e impostos
├── assets/
│   ├── css/                 estilos do site e do protótipo
│   ├── js/                  scripts do site, do protótipo e do simulador
│   └── imagens/             favicon e diagramas
├── docs/
│   ├── requisitos.md
│   ├── arquitetura.md
│   ├── diagramas.md         casos de uso, classes, modelo de dados e DER
│   ├── funcionalidades.md
│   ├── instalacao.md
│   └── cronograma.md
├── README.md
└── LICENSE
```

## Diagramas

A pasta `assets/imagens` guarda quatro diagramas, todos explicados em [docs/diagramas.md](docs/diagramas.md):

- **Casos de uso** em notação UML, com Comprador, Gestor, Fornecedor, Sistema de automação e ERP como atores.
- **Classes** com atributos, métodos e multiplicidades das entidades de domínio.
- **Modelo de dados** com a visão conceitual das sete entidades centrais.
- **DER** com as dezesseis tabelas do banco, chaves e cardinalidades.

## Protótipo e simulador

- `prototipo-simples.html` guia o usuário por pedido, cotações, comparação e aprovação. Traz um cenário padrão e outro com intervenção humana. É a página que o menu do site abre.
- `prototipo.html` mostra painel de compras, status das cotações, cadastro de fornecedores e materiais e o fechamento do pedido. Nada é gravado e a página volta ao início quando recarregada.
- `simulador.html` calcula custo nacionalizado e custo efetivo com memória de cálculo, créditos por regime, benefícios fiscais, cenário 2027 e comparação entre portos.

## Como ver o site

Abra o `index.html` no navegador ou rode `python3 -m http.server` na pasta e acesse `http://localhost:8000`. O passo a passo está em [docs/instalacao.md](docs/instalacao.md).

## Documentação

- [Requisitos](docs/requisitos.md)
- [Arquitetura e banco de dados](docs/arquitetura.md)
- [Diagramas](docs/diagramas.md)
- [Funcionalidades](docs/funcionalidades.md)
- [Instalação e execução](docs/instalacao.md)
- [Gestão e evolução](docs/cronograma.md)

## Referências

1. Ali, Nipu e Khan, 2023. A decision support system for classifying supplier selection criteria using machine learning and random forest approach. *Decision Analytics Journal*, v. 7. https://doi.org/10.1016/j.dajour.2023.100238
2. Jeong et al., 2025. E2E process automation leveraging generative AI and IDP-based automation agent. https://arxiv.org/abs/2505.20733
3. Pumpe e Vallée, 2017. A typology for selecting an appropriate Total Landed Cost method in international supplier selection decisions. *Transportation Research Procedia*, v. 25. https://doi.org/10.1016/j.trpro.2017.05.462
4. Organização das Nações Unidas. Objetivo de Desenvolvimento Sustentável 9. https://brasil.un.org/pt-br/sdgs/9
5. Organização das Nações Unidas. Objetivo de Desenvolvimento Sustentável 12. https://brasil.un.org/pt-br/sdgs/12
6. Organização das Nações Unidas. Objetivo de Desenvolvimento Sustentável 8. https://brasil.un.org/pt-br/sdgs/8

## Créditos e licença

As fontes Instrument Serif, Geist e Geist Mono usam a SIL Open Font License e são carregadas pelo Google Fonts. Ícones e ilustrações são próprios. O código está sob licença MIT, veja [LICENSE](LICENSE).
