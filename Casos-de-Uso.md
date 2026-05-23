# Casos de Uso Simplificados

Esta página descreve os principais casos de uso do **Sistema de Compartilhamento de Micromobilidade Urbana**.  

## UC-01 — Consultar veículos disponíveis

| Campo | Descrição |
|---|---|
| **Atores** | Usuário |
| **Pré-condição** | Existem veículos cadastrados no sistema. |
| **Pós-condição** | Veículos disponíveis são exibidos no mapa. |
| **Fluxo principal** | 1. Usuário acessa o mapa.<br>2. Sistema consulta a localização dos veículos cadastrados.<br>3. Sistema exibe os veículos disponíveis próximos ao usuário.<br>4. Sistema mostra localização, tipo e nível de bateria do veículo.<br>5. Usuário seleciona um veículo para visualizar detalhes. |
| **Fluxo alternativo** | 2a. Não há veículos disponíveis próximos.<br>2a.1. Sistema informa indisponibilidade na região. |
| **Fluxo de exceção** | 1a. GPS ou mapa falha.<br>1a.1. Sistema solicita nova tentativa ou informa indisponibilidade temporária do serviço. |

---

## UC-02 — Reservar veículo

| Campo | Descrição |
|---|---|
| **Atores** | Usuário |
| **Pré-condição** | Usuário autenticado e veículo disponível. |
| **Pós-condição** | Veículo reservado por até 5 minutos. |
| **Fluxo principal** | 1. Usuário seleciona um veículo disponível no mapa.<br>2. Usuário solicita a reserva do veículo.<br>3. Sistema verifica se o veículo ainda está disponível.<br>4. Sistema altera o estado do veículo para “Reservado”.<br>5. Sistema inicia o prazo de reserva de 5 minutos.<br>6. Sistema informa ao usuário que a reserva foi realizada. |
| **Fluxo alternativo** | 5a. Usuário desbloqueia o veículo dentro do prazo.<br>5a.1. Sistema libera o início da viagem. |
| **Fluxo de exceção** | 3a. Veículo não está mais disponível.<br>3a.1. Sistema informa que a reserva não pode ser concluída.<br><br>5b. Prazo de 5 minutos expira.<br>5b.1. Sistema cancela a reserva e altera o veículo para “Disponível”. |

---

## UC-03 — Iniciar viagem

| Campo | Descrição |
|---|---|
| **Atores** | Usuário |
| **Pré-condição** | Usuário autenticado, veículo disponível ou reservado pelo próprio usuário, e forma de pagamento cadastrada. |
| **Pós-condição** | Viagem iniciada e veículo alterado para o estado “Em Uso”. |
| **Fluxo principal** | 1. Usuário lê o QR Code do veículo pelo aplicativo.<br>2. Sistema identifica o veículo correspondente ao QR Code.<br>3. Sistema verifica se o veículo está disponível ou reservado pelo próprio usuário.<br>4. Sistema desbloqueia o veículo.<br>5. Sistema altera o estado do veículo para “Em Uso”.<br>6. Sistema inicia o registro da viagem.<br>7. Sistema passa a registrar a posição GPS do veículo a cada minuto durante o uso. |
| **Fluxo alternativo** | 3a. Veículo não estava reservado, mas está disponível.<br>3a.1. Sistema permite o desbloqueio imediato via QR Code.<br><br>3b. Veículo estava reservado pelo próprio usuário.<br>3b.1. Sistema converte a reserva em viagem. |
| **Fluxo de exceção** | 2a. QR Code inválido ou ilegível.<br>2a.1. Sistema informa erro e solicita nova leitura.<br><br>3c. Veículo indisponível ou reservado por outro usuário.<br>3c.1. Sistema impede o início da viagem. |

---

## UC-04 — Finalizar viagem e pagar

| Campo | Descrição |
|---|---|
| **Atores** | Usuário, Gateway de Pagamento, Serviço GPS/Mapa |
| **Pré-condição** | Existe uma viagem em andamento. |
| **Pós-condição** | Viagem encerrada, pagamento registrado, histórico atualizado e veículo com estado atualizado. |
| **Fluxo principal** | 1. Usuário solicita a finalização da viagem.<br>2. Sistema obtém a localização atual do veículo.<br>3. Sistema valida se o veículo está em uma área permitida para estacionamento.<br>4. Sistema calcula o valor base da corrida conforme tempo de uso, tipo de veículo e município de operação.<br>5. Sistema aplica o desconto do pacote do usuário, quando houver.<br>6. Se houver vínculo acadêmico comprovado, sistema aplica 20% de desconto sobre o valor dos minutos rodados.<br>7. Se houver créditos disponíveis, sistema aplica os créditos na cobrança.<br>8. Sistema envia a cobrança ao Gateway de Pagamento.<br>9. Gateway confirma o pagamento.<br>10. Sistema finaliza a viagem e registra o histórico.<br>11. Sistema atualiza o estado do veículo. |
| **Fluxo alternativo** | 5a. Usuário possui pacote Bronze.<br>5a.1. Sistema não aplica desconto do pacote.<br><br>5b. Usuário possui pacote Prata.<br>5b.1. Sistema aplica 50% de desconto na taxa de desbloqueio.<br><br>5c. Usuário possui pacote Ouro.<br>5c.1. Sistema compara as opções de desconto previstas e aplica a mais vantajosa ao usuário.<br><br>6a. Usuário não possui vínculo acadêmico comprovado.<br>6a.1. Sistema não aplica o desconto acadêmico.<br><br>10a. Veículo foi devolvido em estação de alta demanda.<br>10a.1. Sistema adiciona créditos promocionais para a próxima viagem. |
| **Fluxo de exceção** | 3a. Veículo está fora de uma área permitida.<br>3a.1. Sistema impede a finalização da viagem.<br>3a.2. Sistema informa que o usuário deve estacionar em uma área permitida.<br><br>9a. Pagamento recusado.<br>9a.1. Sistema informa o erro e mantém a cobrança pendente. |

---

## UC-05 — Gerenciar frota

| Campo | Descrição |
|---|---|
| **Atores** | Administrador |
| **Pré-condição** | Administrador autenticado. |
| **Pós-condição** | Veículo ou modelo de veículo cadastrado, editado ou atualizado. |
| **Fluxo principal** | 1. Administrador acessa a gestão de frota.<br>2. Sistema exibe os veículos e modelos cadastrados.<br>3. Administrador cadastra ou edita modelos de veículo, como bicicleta ou patinete elétrico.<br>4. Administrador cadastra, edita ou altera o estado de um veículo físico.<br>5. Sistema valida os dados informados.<br>6. Sistema salva as alterações. |
| **Fluxo alternativo** | 4a. Administrador altera o estado do veículo para “Manutenção” ou “Recolhido”.<br>4a.1. Sistema remove o veículo da disponibilidade no mapa. |
| **Fluxo de exceção** | 5a. Dados inválidos ou veículo duplicado.<br>5a.1. Sistema solicita correção. |

---

## UC-06 — Monitorar frota e manutenção

| Campo | Descrição |
|---|---|
| **Atores** | Equipe Operacional, Sistema de Monitoramento, Serviço GPS/Mapa |
| **Pré-condição** | Existem veículos em operação. |
| **Pós-condição** | Frota monitorada e alertas operacionais tratados. |
| **Fluxo principal** | 1. Equipe Operacional acessa o painel operacional.<br>2. Sistema exibe veículos no mapa operacional.<br>3. Sistema atualiza a posição GPS dos veículos em uso a cada minuto.<br>4. Sistema identifica bateria baixa, defeito reportado ou veículo parado há mais de 24 horas.<br>5. Sistema gera alertas e ordens de serviço quando necessário.<br>6. Equipe Operacional acompanha e trata as ocorrências geradas. |
| **Fluxo alternativo** | 4a. Veículo está com bateria abaixo de 10% ou possui defeito reportado.<br>4a.1. Sistema marca o veículo para manutenção ou recolhimento.<br><br>4b. Veículo está parado há mais de 24 horas.<br>4b.1. Sistema gera alerta operacional. |
| **Fluxo de exceção** | 3a. GPS indisponível.<br>3a.1. Sistema informa falha de localização. |

---

## UC-07 — Gerenciar zonas e limites

| Campo | Descrição |
|---|---|
| **Atores** | Administrador, Equipe Operacional |
| **Pré-condição** | Ator autenticado e com permissão de gerenciamento. |
| **Pós-condição** | Zonas e regras de circulação atualizadas no sistema. |
| **Fluxo principal** | 1. Ator acessa o módulo de zonas.<br>2. Sistema exibe o mapa administrativo.<br>3. Ator cadastra ou edita uma zona.<br>4. Ator define o tipo da zona: estacionamento permitido, área proibida, estação de alta demanda ou velocidade reduzida.<br>5. Sistema valida a área informada.<br>6. Sistema salva a zona e suas regras. |
| **Fluxo alternativo** | 4a. Zona é de alta demanda.<br>4a.1. Sistema habilita créditos para devolução nessa área.<br><br>4b. Zona é de velocidade reduzida.<br>4b.1. Sistema registra a regra para aplicação de limite de velocidade pelo firmware do veículo. |
| **Fluxo de exceção** | 5a. Área inválida ou fora do município de operação.<br>5a.1. Sistema solicita ajuste. |

---

## UC-08 — Gerar relatórios operacionais

| Campo | Descrição |
|---|---|
| **Atores** | Administrador |
| **Pré-condição** | Existem dados de viagens, veículos e pagamentos registrados. |
| **Pós-condição** | Relatório operacional gerado. |
| **Fluxo principal** | 1. Administrador acessa a área de relatórios.<br>2. Administrador escolhe o tipo de relatório.<br>3. Sistema consulta os dados registrados.<br>4. Sistema gera relatório de utilização por região, faturamento diário ou alertas operacionais.<br>5. Administrador visualiza o relatório gerado. |
| **Fluxo alternativo** | 2a. Administrador não informa filtros.<br>2a.1. Sistema utiliza filtros padrão. |
| **Fluxo de exceção** | 3a. Erro ao consultar os dados.<br>3a.1. Sistema informa falha na geração do relatório. |

---

## UC-09 — Comprovar vínculo acadêmico

| Campo | Descrição |
|---|---|
| **Atores** | Usuário Acadêmico |
| **Pré-condição** | Usuário autenticado. |
| **Pós-condição** | Vínculo acadêmico registrado como pendente, aprovado ou recusado. |
| **Fluxo principal** | 1. Usuário Acadêmico acessa a área de comprovação de vínculo.<br>2. Sistema solicita os dados acadêmicos necessários.<br>3. Usuário informa se é estudante ou professor.<br>4. Usuário informa instituição, matrícula e documentação comprobatória.<br>5. Sistema registra a solicitação de comprovação.<br>6. Sistema valida ou encaminha a documentação para validação.<br>7. Sistema marca o vínculo como comprovado quando a validação é aprovada. |
| **Fluxo alternativo** | 6a. Documentação precisa de análise manual.<br>6a.1. Sistema registra o vínculo como pendente até a conclusão da análise. |
| **Fluxo de exceção** | 4a. Dados obrigatórios não foram informados.<br>4a.1. Sistema solicita o preenchimento correto.<br><br>7a. Documentação recusada.<br>7a.1. Sistema informa que o desconto acadêmico não será aplicado até nova comprovação válida. |

---

## UC-10 — Gerenciar tarifas

| Campo | Descrição |
|---|---|
| **Atores** | Administrador |
| **Pré-condição** | Administrador autenticado e com permissão de configuração financeira. |
| **Pós-condição** | Tarifas cadastradas ou atualizadas. |
| **Fluxo principal** | 1. Administrador acessa o módulo de tarifas.<br>2. Sistema exibe as tarifas cadastradas por município e tipo de veículo.<br>3. Administrador seleciona um município de operação.<br>4. Administrador seleciona o tipo de veículo: bicicleta ou patinete elétrico.<br>5. Administrador informa a taxa de desbloqueio e o valor por minuto.<br>6. Sistema valida os valores informados.<br>7. Sistema salva a tarifa. |
| **Fluxo alternativo** | 2a. Não há tarifa cadastrada para determinado município e tipo de veículo.<br>2a.1. Sistema permite cadastrar uma nova tarifa.<br><br>5a. Administrador atualiza uma tarifa existente.<br>5a.1. Sistema registra a alteração para uso em novas viagens. |
| **Fluxo de exceção** | 6a. Valor inválido ou negativo.<br>6a.1. Sistema solicita correção.<br><br>6b. Já existe tarifa ativa para o mesmo município e tipo de veículo.<br>6b.1. Sistema solicita edição da tarifa existente ou encerramento da tarifa anterior. |

---

## UC-11 — Reportar defeito

| Campo | Descrição |
|---|---|
| **Atores** | Usuário |
| **Pré-condição** | Usuário autenticado e veículo identificado no sistema. |
| **Pós-condição** | Defeito registrado e ordem de serviço gerada ou sinalizada para avaliação. |
| **Fluxo principal** | 1. Usuário acessa a opção de reportar defeito.<br>2. Sistema solicita a identificação do veículo.<br>3. Usuário informa o problema observado.<br>4. Sistema registra o defeito reportado.<br>5. Sistema gera ou sinaliza uma ordem de serviço para avaliação pela equipe operacional.<br>6. Sistema confirma o recebimento do reporte ao usuário. |
| **Fluxo alternativo** | 2a. Usuário reporta defeito a partir de uma viagem em andamento ou recém-finalizada.<br>2a.1. Sistema identifica automaticamente o veículo relacionado à viagem. |
| **Fluxo de exceção** | 2b. Veículo não encontrado.<br>2b.1. Sistema solicita nova identificação do veículo.<br><br>3a. Descrição do problema não informada.<br>3a.1. Sistema solicita uma descrição mínima do defeito. |

---

## UC-12 — Consultar histórico de viagens

| Campo | Descrição |
|---|---|
| **Atores** | Usuário |
| **Pré-condição** | Usuário autenticado e com acesso à sua conta. |
| **Pós-condição** | Histórico de viagens do usuário exibido. |
| **Fluxo principal** | 1. Usuário acessa a área de histórico de viagens.<br>2. Sistema consulta as viagens vinculadas ao usuário.<br>3. Sistema exibe as viagens realizadas, com data, veículo utilizado, duração, valor e status do pagamento. |
| **Fluxo alternativo** | 2a. Usuário ainda não realizou viagens.<br>2a.1. Sistema informa que não há viagens registradas. |
| **Fluxo de exceção** | 2b. Erro ao consultar o histórico.<br>2b.1. Sistema informa falha temporária e solicita nova tentativa. |

---

## UC-13 — Consultar créditos

| Campo | Descrição |
|---|---|
| **Atores** | Usuário |
| **Pré-condição** | Usuário autenticado e com acesso à sua conta. |
| **Pós-condição** | Saldo de créditos do usuário exibido. |
| **Fluxo principal** | 1. Usuário acessa a área de créditos.<br>2. Sistema consulta o saldo de créditos disponível.<br>3. Sistema exibe o saldo atual e, quando houver, a origem dos créditos promocionais. |
| **Fluxo alternativo** | 2a. Usuário não possui créditos disponíveis.<br>2a.1. Sistema informa saldo igual a zero. |
| **Fluxo de exceção** | 2b. Erro ao consultar créditos.<br>2b.1. Sistema informa falha temporária e solicita nova tentativa. |

---

# Diagramas de Casos de Uso

Os diagramas de casos de uso foram divididos por contexto funcional para melhorar a legibilidade.

## Visão Geral

![Casos de Uso — Visão Geral](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/01_casos_de_uso/01_CasosDeUso_VisaoGeral.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/01_casos_de_uso/01_CasosDeUso_VisaoGeral.puml)

## Uso do Serviço

![Casos de Uso — Uso do Serviço](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/01_casos_de_uso/02_CasosDeUso_UsoDoServico.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/01_casos_de_uso/02_CasosDeUso_UsoDoServico.puml)

## Encerramento, Tarifação e Pagamento

![Casos de Uso — Encerramento, Tarifação e Pagamento](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/01_casos_de_uso/03_CasosDeUso_EncerramentoPagamento.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/01_casos_de_uso/03_CasosDeUso_EncerramentoPagamento.puml)

## Administração: Frota e Tarifas

![Casos de Uso — Administração: Frota e Tarifas](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/01_casos_de_uso/04A_CasosDeUso_Admin_FrotaETarifas.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/01_casos_de_uso/04A_CasosDeUso_Admin_FrotaETarifas.puml)

## Administração: Zonas e Relatórios

![Casos de Uso — Administração: Zonas e Relatórios](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/01_casos_de_uso/04B_CasosDeUso_Admin_ZonasERelatorios.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/01_casos_de_uso/04B_CasosDeUso_Admin_ZonasERelatorios.puml)

## Monitoramento Operacional

![Casos de Uso — Monitoramento Operacional](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/01_casos_de_uso/05A_CasosDeUso_MonitoramentoOperacional.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/01_casos_de_uso/05A_CasosDeUso_MonitoramentoOperacional.puml)

## Ordens de Serviço e Manutenção

![Casos de Uso — Ordens de Serviço e Manutenção](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/01_casos_de_uso/05B_CasosDeUso_OrdensDeServico.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/01_casos_de_uso/05B_CasosDeUso_OrdensDeServico.puml)
