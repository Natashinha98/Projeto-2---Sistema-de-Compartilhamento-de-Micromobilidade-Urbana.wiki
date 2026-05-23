# Diagramas de Sequência

Esta página apresenta os diagramas de sequência do **Sistema de Compartilhamento de Micromobilidade Urbana**.

Os diagramas de sequência descrevem a troca de mensagens entre os principais participantes do sistema durante a execução de casos de uso específicos.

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