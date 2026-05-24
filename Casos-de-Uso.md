# Casos de Uso

<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/0cef4998-0d23-4d0b-b03b-5d3501f823b4" />

---

## UC-01 — Consultar veículos disponíveis

| Campo | Descrição |
|---|---|
| Atores | Usuário |
| Pré-condição | Existem veículos cadastrados no sistema. |
| Pós-condição | Veículos disponíveis são exibidos no mapa. |
| Fluxo principal | 1. Usuário acessa o mapa.<br>2. Sistema exibe veículos disponíveis.<br>3. Sistema mostra localização, tipo e bateria do veículo.<br>4. Usuário seleciona um veículo para ver detalhes. |
| Fluxo alternativo | 2a. Não há veículos próximos.<br>2a.1. Sistema informa indisponibilidade. |
| Fluxo de exceção | 1a. GPS ou mapa falha.<br>1a.1. Sistema solicita nova tentativa. |

---

## UC-02 — Reservar veículo

| Campo | Descrição |
|---|---|
| Atores | Usuário |
| Pré-condição | Usuário autenticado e veículo disponível. |
| Pós-condição | Veículo reservado por até 5 minutos. |
| Fluxo principal | 1. Usuário seleciona um veículo.<br>2. Usuário solicita reserva.<br>3. Sistema verifica disponibilidade.<br>4. Sistema altera o estado para "Reservado".<br>5. Sistema inicia o prazo de 5 minutos. |
| Fluxo alternativo | 5a. Usuário desbloqueia dentro do prazo.<br>5a.1. Sistema libera o início da viagem. |
| Fluxo de exceção | 5b. Prazo expira.<br>5b.1. Sistema cancela a reserva e altera o veículo para "Disponível". |

---

## UC-03 — Iniciar viagem

| Campo | Descrição |
|---|---|
| Atores | Usuário |
| Pré-condição | Usuário autenticado, veículo disponível ou reservado pelo próprio usuário e forma de pagamento cadastrada. |
| Pós-condição | Viagem iniciada e veículo em uso. |
| Fluxo principal | 1. Usuário lê o QR Code do veículo.<br>2. Sistema identifica o veículo.<br>3. Sistema verifica se o veículo está disponível ou reservado pelo próprio usuário.<br>4. Sistema desbloqueia o veículo.<br>5. Sistema altera o estado para "Em Uso".<br>6. Sistema inicia o registro da viagem e do GPS. |
| Fluxo alternativo | 3a. Veículo está disponível e não havia reserva prévia.<br>3a.1. Sistema permite o desbloqueio imediato via QR Code. |
| Fluxo de exceção | 3b. Veículo indisponível ou reservado por outro usuário.<br>3b.1. Sistema impede o início da viagem. |

---

## UC-04 — Finalizar viagem e pagar

| Campo | Descrição |
|---|---|
| Atores | Usuário, Gateway de Pagamento |
| Pré-condição | Existe uma viagem em andamento. |
| Pós-condição | Viagem encerrada, pagamento registrado e veículo atualizado. |
| Fluxo principal | 1. Usuário solicita finalizar a viagem.<br>2. Sistema valida se o veículo está em área permitida.<br>3. Sistema calcula o valor da corrida conforme tempo de uso, tipo de veículo, município e pacote do usuário.<br>4. Sistema aplica descontos ou créditos disponíveis.<br>5. Sistema envia a cobrança ao Gateway de Pagamento.<br>6. Gateway confirma o pagamento.<br>7. Sistema finaliza a viagem e registra o histórico.<br>8. Sistema atualiza o estado do veículo. |
| Fluxo alternativo | 4a. Usuário possui pacote Prata ou Ouro.<br>4a.1. Sistema aplica o desconto correspondente ao pacote.<br><br>4b. Usuário é estudante ou professor com vínculo acadêmico comprovado.<br>4b.1. Sistema aplica 20% de desconto no valor por minuto.<br><br>4c. Usuário possui créditos disponíveis.<br>4c.1. Sistema aplica os créditos na cobrança.<br><br>7a. Veículo foi devolvido em estação de alta demanda.<br>7a.1. Sistema adiciona créditos para a próxima viagem. |
| Fluxo de exceção | 2a. Veículo está fora de uma área permitida.<br>2a.1. Sistema impede a finalização da viagem.<br><br>6a. Pagamento recusado.<br>6a.1. Sistema informa o erro e mantém a cobrança pendente. |

---

## UC-05 — Gerenciar frota

| Campo | Descrição |
|---|---|
| Atores | Administrador |
| Pré-condição | Administrador autenticado. |
| Pós-condição | Veículo cadastrado, editado ou atualizado. |
| Fluxo principal | 1. Administrador acessa a gestão de frota.<br>2. Sistema exibe os veículos cadastrados.<br>3. Administrador cadastra, edita ou altera o estado de um veículo.<br>4. Sistema valida os dados.<br>5. Sistema salva as alterações. |
| Fluxo alternativo | 3a. Administrador altera o estado para "Manutenção" ou "Recolhido".<br>3a.1. Sistema remove o veículo da disponibilidade no mapa. |
| Fluxo de exceção | 4a. Dados inválidos ou veículo duplicado.<br>4a.1. Sistema solicita correção. |

---

## UC-06 — Monitorar frota e manutenção

| Campo | Descrição |
|---|---|
| Atores | Equipe Operacional |
| Pré-condição | Existem veículos em operação. |
| Pós-condição | Frota monitorada e alertas operacionais tratados. |
| Fluxo principal | 1. Equipe acessa o painel operacional.<br>2. Sistema exibe veículos no mapa.<br>3. Sistema atualiza GPS dos veículos em uso a cada minuto.<br>4. Sistema identifica bateria baixa, defeito ou veículo parado há mais de 24 horas.<br>5. Sistema gera alertas e ordens de serviço quando necessário. |
| Fluxo alternativo | 4a. Bateria abaixo de 10% ou defeito reportado.<br>4a.1. Sistema marca o veículo para manutenção ou recolhimento. |
| Fluxo de exceção | 3a. GPS indisponível.<br>3a.1. Sistema informa falha de localização. |

---

## UC-07 — Gerenciar zonas e limites

| Campo | Descrição |
|---|---|
| Atores | Administrador, Equipe Operacional |
| Pré-condição | Ator autenticado e com permissão de gerenciamento. |
| Pós-condição | Zonas e regras de circulação atualizadas no sistema. |
| Fluxo principal | 1. Ator acessa o módulo de zonas.<br>2. Sistema exibe o mapa administrativo.<br>3. Ator cadastra ou edita uma zona.<br>4. Ator define o tipo da zona: estacionamento permitido, área proibida, estação de alta demanda ou velocidade reduzida.<br>5. Sistema valida a área informada.<br>6. Sistema salva a zona e suas regras. |
| Fluxo alternativo | 4a. Zona é de alta demanda.<br>4a.1. Sistema habilita créditos para devolução nessa área.<br><br>4b. Zona é de velocidade reduzida.<br>4b.1. Sistema envia a regra ao firmware do veículo. |
| Fluxo de exceção | 5a. Área inválida ou fora do município.<br>5a.1. Sistema solicita ajuste. |

---

## UC-08 — Gerar relatórios operacionais

| Campo | Descrição |
|---|---|
| Atores | Administrador |
| Pré-condição | Existem dados de viagens, veículos e pagamentos registrados. |
| Pós-condição | Relatório operacional gerado. |
| Fluxo principal | 1. Administrador acessa a área de relatórios.<br>2. Administrador escolhe o tipo de relatório.<br>3. Sistema consulta os dados registrados.<br>4. Sistema gera relatório de utilização por região, faturamento diário ou alertas operacionais.<br>5. Administrador visualiza o relatório gerado. |
| Fluxo alternativo | 2a. Administrador não informa filtros.<br>2a.1. Sistema utiliza filtros padrão. |
| Fluxo de exceção | 3a. Erro ao consultar os dados.<br>3a.1. Sistema informa falha na geração do relatório. |
