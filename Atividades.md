# Diagramas de Atividades

Esta página apresenta os diagramas de atividades do **Sistema de Compartilhamento de Micromobilidade Urbana**.

Os diagramas de atividades descrevem os fluxos operacionais do sistema, mostrando a sequência de ações, decisões e resultados esperados durante o uso do serviço.

---

## Ciclo de Uso do Serviço

Este diagrama representa o fluxo geral de utilização do sistema pelo usuário, desde a consulta de veículos disponíveis até a finalização da viagem.

O fluxo contempla:

- consulta de veículos disponíveis no mapa;
- seleção de um veículo;
- reserva ou desbloqueio imediato;
- leitura do QR Code;
- início da viagem;
- registro periódico da posição GPS;
- solicitação de finalização;
- execução do fluxo de finalização, tarifação e pagamento;
- atualização do histórico e do estado do veículo.

![Diagrama de Atividades — Ciclo de Uso do Serviço](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/04_atividades/DiagramaAtividades_CicloDeUsoDoServico.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/04_atividades/DiagramaAtividades_CicloDeUsoDoServico.puml)

---

## Finalizar Viagem e Pagar

Este diagrama detalha o fluxo de encerramento da viagem, cálculo de cobrança e processamento do pagamento.

O fluxo contempla:

- solicitação de finalização da viagem;
- obtenção da localização atual do veículo;
- validação da área de estacionamento;
- cálculo do valor base da corrida;
- aplicação de descontos por pacote;
- aplicação de desconto acadêmico, quando houver vínculo comprovado;
- aplicação de créditos disponíveis;
- envio da cobrança ao Gateway de Pagamento;
- tratamento de pagamento aprovado ou recusado;
- geração de créditos promocionais em estações de alta demanda;
- atualização do estado do veículo e exibição do recibo.

![Diagrama de Atividades — Finalizar Viagem e Pagar](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/04_atividades/DiagramaAtividades_FinalizarViagemEPagar.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/04_atividades/DiagramaAtividades_FinalizarViagemEPagar.puml)

---
