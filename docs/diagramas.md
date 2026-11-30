# Diagramas

Esta página reúne os quatro diagramas do projeto. Todos seguem a proposta de arquitetura e podem mudar conforme o piloto avança.

## Diagrama de casos de uso

![Diagrama de casos de uso](../assets/imagens/diagrama-caso-de-uso.svg)

O diagrama segue a notação UML. Cada ator fica fora da fronteira do sistema e se liga aos casos de uso por uma linha de associação.

| Ator | Tipo | Papel |
|---|---|---|
| Comprador | Pessoa | Cadastra requisições, simula custos e revisa a compra |
| Gestor | Pessoa | Herda tudo o que o comprador faz e acompanha painel e alertas |
| Fornecedor | Pessoa externa | Recebe o pedido de cotação e envia a proposta por e-mail |
| Sistema de automação | Sistema | Executa as etapas automáticas com n8n, regras e IA |
| ERP | Sistema externo | Recebe a compra aprovada para o financeiro |

Relações usadas:

- **Generalização:** o Gestor é um tipo de Comprador, por isso herda os casos de uso dele.
- **Include:** ranquear fornecedores sempre inclui calcular o custo total.
- **Extend:** cobrar resposta pendente só acontece quando o fornecedor não responde. Justificar escolha diferente só acontece quando o comprador não aceita a sugestão.

## Diagrama de classes

![Diagrama de classes](../assets/imagens/diagrama-classes.svg)

Mostra as classes de domínio com atributos, métodos e multiplicidades. A composição indica que a parte não existe sem o todo. Um item solicitado depende da requisição, um cálculo de custo depende da cotação e uma alíquota depende do NCM.

## Modelo de dados

![Modelo de dados](../assets/imagens/modelo-dados.svg)

Visão conceitual com as sete entidades centrais do processo. Serve para explicar o fluxo de dados a quem não é da área técnica.

## Diagrama entidade-relacionamento

![Diagrama entidade-relacionamento](../assets/imagens/diagrama-entidade-relacionamento.svg)

Modelo físico completo com as dezesseis tabelas do banco PostgreSQL, chaves primárias, chaves estrangeiras e cardinalidades na notação pé de galinha. As restrições, os índices e os campos derivados estão em [arquitetura.md](arquitetura.md#banco-de-dados).
