# Diagrama de Estados

Esta página apresenta o diagrama de estados do veículo no **Sistema de Compartilhamento de Micromobilidade Urbana**.

---

## Diagrama de Estados — Veículo

O veículo pode assumir os seguintes estados principais:

- **Disponível**: veículo liberado para consulta, reserva ou uso imediato.
- **Reservado**: veículo reservado temporariamente por um usuário.
- **Em Uso**: veículo desbloqueado e associado a uma viagem em andamento.
- **Bateria Crítica**: veículo identificado com nível de bateria insuficiente para continuidade normal da operação.
- **Recolhido**: veículo retirado temporariamente da operação.
- **Manutenção**: veículo em processo de manutenção ou avaliação operacional.

![Diagrama de Estados — Veículo](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/03_estado/DiagramaEstados_Veiculo.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/03_estado/DiagramaEstados_Veiculo.puml)

---

## Observações

Durante o estado **Em Uso**, o sistema registra a posição GPS do veículo periodicamente e aplica limites de velocidade quando o veículo entra em zonas de velocidade reduzida.

A finalização da viagem depende da validação do local de estacionamento. Quando o veículo é finalizado corretamente, ele pode retornar ao estado **Disponível**. Caso sejam identificados defeitos, bateria crítica ou necessidade operacional, ele pode ser encaminhado para **Recolhido** ou **Manutenção**.

---
