# Diagramas de Sequência

Esta página apresenta os diagramas de sequência do **Sistema de Compartilhamento de Micromobilidade Urbana**.

---

## Reservar Veículo

Este diagrama representa o fluxo de reserva de um veículo disponível.

O fluxo contempla:

- seleção do veículo pelo usuário;
- solicitação de reserva pelo aplicativo;
- verificação do estado do veículo pelo sistema;
- alteração do estado do veículo para **Reservado**;
- criação da reserva com prazo de 5 minutos;
- tratamento do caso em que o veículo está indisponível.

![Diagrama de Sequência — Reservar Veículo](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/05_sequencia/DiagramaSequencia_ReservarVeiculo.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/05_sequencia/DiagramaSequencia_ReservarVeiculo.puml)

---

## Iniciar Viagem

Este diagrama representa o fluxo de início de uma viagem por meio da leitura do QR Code do veículo.

O fluxo contempla:

- leitura do QR Code pelo usuário;
- identificação do veículo pelo sistema;
- verificação do estado do veículo;
- desbloqueio do veículo;
- alteração do estado para **Em Uso**;
- criação da viagem;
- início do registro GPS;
- tratamento de veículo indisponível, reservado por outro usuário ou QR Code inválido.

![Diagrama de Sequência — Iniciar Viagem](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/05_sequencia/DiagramaSequencia_IniciarViagem.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/05_sequencia/DiagramaSequencia_IniciarViagem.puml)

---

## Finalizar Viagem e Pagar

Este diagrama representa o fluxo de encerramento da viagem e processamento da cobrança.

O fluxo contempla:

- solicitação de finalização da viagem;
- obtenção da posição atual do veículo;
- validação da área permitida para estacionamento;
- cálculo do valor base da corrida;
- aplicação de pacote, desconto acadêmico e créditos disponíveis, quando aplicáveis;
- criação do pagamento;
- processamento da cobrança no Gateway de Pagamento;
- tratamento de pagamento aprovado ou recusado;
- atualização do estado do veículo;
- exibição do recibo ao usuário.

![Diagrama de Sequência — Finalizar Viagem e Pagar](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/05_sequencia/DiagramaSequencia_FinalizarViagemEPagar.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/05_sequencia/DiagramaSequencia_FinalizarViagemEPagar.puml)

---

## Gerar Ordem de Serviço / Monitoramento Operacional

Este diagrama representa o fluxo operacional de geração e tratamento de ordens de serviço a partir do monitoramento da frota.

O fluxo contempla:

- monitoramento da frota pelo sistema;
- consulta de bateria, posição e última atualização do veículo;
- identificação de bateria abaixo de 10%;
- tratamento de defeito reportado;
- identificação de veículo parado há mais de 24 horas;
- criação automática de ordem de serviço;
- notificação da equipe operacional;
- visualização e execução da ordem;
- atualização do estado do veículo;
- conclusão da ordem de serviço.

![Diagrama de Sequência — Gerar Ordem de Serviço](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/05_sequencia/DiagramaSequencia_GerarOrdemServico.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/05_sequencia/DiagramaSequencia_GerarOrdemServico.puml)
