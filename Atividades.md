# Diagrama de Atividades

Os diagramas abaixo usam `subgraph` para simular **swimlanes** em Mermaid.  

---

## UC-01 — Consultar veículos disponíveis

```mermaid
flowchart TD
    subgraph U["Usuário"]
        direction TB
        U0((Início))
        U1[Consultar veículos]
        U2[Selecionar veículo]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Verificar veículos disponíveis]
        S2{Há veículos disponíveis?}
        S3[Exibir veículos disponíveis]
        S4[Mostrar detalhes do veículo escolhido]
        S5[Exibir mensagem de indisponibilidade]
        S6((Fim))
    end

    U0 --> U1
    U1 --> S1
    S1 --> S2
    S2 -- Sim --> S3
    S3 --> U2
    U2 --> S4
    S4 --> S6
    S2 -- Não --> S5
    S5 --> S6
```

---

## UC-02 — Reservar veículo

```mermaid
flowchart TD
    subgraph U["Usuário"]
        direction TB
        U0((Início))
        U1[Selecionar veículo]
        U2[Solicitar reserva]
        U3[Receber confirmação]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Verificar disponibilidade]
        S2{Veículo disponível?}
        S3[Alterar estado para Reservado]
        S4[Criar reserva por 5 minutos]
        S5[Informar indisponibilidade]
        S6{Usuário desbloqueou no prazo?}
        S7[Converter reserva em viagem]
        S8[Cancelar reserva expirada]
        S9((Fim))
    end

    U0 --> U1
    U1 --> U2
    U2 --> S1
    S1 --> S2
    S2 -- Sim --> S3
    S3 --> S4
    S4 --> U3
    U3 --> S6
    S6 -- Sim --> S7
    S6 -- Não --> S8
    S7 --> S9
    S8 --> S9
    S2 -- Não --> S5
    S5 --> S9
```

---

## UC-03 — Iniciar viagem

```mermaid
flowchart TD
    subgraph U["Usuário"]
        direction TB
        U0((Início))
        U1[Ler QR Code]
        U2[Receber liberação da viagem]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Identificar veículo]
        S2{Veículo disponível ou reservado pelo usuário?}
        S3[Desbloquear veículo]
        S4[Alterar estado para Em Uso]
        S5[Iniciar viagem]
        S6[Iniciar registro GPS]
        S7[Informar erro]
        S8((Fim))
    end

    U0 --> U1
    U1 --> S1
    S1 --> S2
    S2 -- Sim --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> U2
    U2 --> S8
    S2 -- Não --> S7
    S7 --> S8
```

---

## UC-04 — Finalizar viagem e pagar

```mermaid
flowchart TD
    subgraph U["Usuário"]
        direction TB
        U0((Início))
        U1[Solicitar finalização]
        U2[Receber recibo ou pendência]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Validar local de estacionamento]
        S2{Área permitida?}
        S3[Calcular valor da corrida]
        S4[Aplicar descontos e créditos]
        S5[Registrar histórico da viagem]
        S6[Atualizar estado do veículo]
        S7[Informar local inválido]
        S8((Fim))
    end

    subgraph G["Gateway de Pagamento"]
        direction TB
        G1[Processar pagamento]
        G2{Pagamento aprovado?}
    end

    U0 --> U1
    U1 --> S1
    S1 --> S2
    S2 -- Não --> S7
    S7 --> U1
    S2 -- Sim --> S3
    S3 --> S4
    S4 --> G1
    G1 --> G2
    G2 -- Sim --> S5
    S5 --> S6
    S6 --> U2
    U2 --> S8
    G2 -- Não --> U2
```

---

## UC-05 — Gerenciar frota

```mermaid
flowchart TD
    subgraph A["Administrador"]
        direction TB
        A0((Início))
        A1[Acessar gestão de frota]
        A2[Informar dados do veículo ou modelo]
        A3[Corrigir dados]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Exibir veículos e modelos]
        S2[Validar dados]
        S3{Dados válidos?}
        S4[Salvar cadastro ou alteração]
        S5[Informar erro de validação]
        S6((Fim))
    end

    A0 --> A1
    A1 --> S1
    S1 --> A2
    A2 --> S2
    S2 --> S3
    S3 -- Sim --> S4
    S4 --> S6
    S3 -- Não --> S5
    S5 --> A3
    A3 --> A2
```

---

## UC-06 — Monitorar frota e manutenção

```mermaid
flowchart TD
    subgraph E["Equipe Operacional"]
        direction TB
        E0((Início))
        E1[Acessar painel operacional]
        E2[Visualizar alerta ou ordem]
        E3[Tratar ocorrência]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Exibir frota no mapa]
        S2[Atualizar posição GPS]
        S3[Verificar bateria, defeitos e tempo parado]
        S4{Há ocorrência?}
        S5[Gerar alerta operacional]
        S6[Gerar ordem de serviço]
        S7[Continuar monitoramento]
        S8((Fim))
    end

    E0 --> E1
    E1 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 -- Sim --> S5
    S5 --> S6
    S6 --> E2
    E2 --> E3
    E3 --> S8
    S4 -- Não --> S7
    S7 --> S2
```

---

## UC-07 — Gerenciar zonas e limites

```mermaid
flowchart TD
    subgraph A["Administrador / Equipe Operacional"]
        direction TB
        A0((Início))
        A1[Acessar mapa administrativo]
        A2[Cadastrar ou editar zona]
        A3[Corrigir área]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Validar área informada]
        S2{Área válida?}
        S3[Salvar zona e regras]
        S4{Zona de velocidade reduzida?}
        S5[Atualizar regra de limite]
        S6[Solicitar ajuste]
        S7((Fim))
    end

    subgraph F["Firmware do Veículo"]
        direction TB
        F1[Receber limite de velocidade]
    end

    A0 --> A1
    A1 --> A2
    A2 --> S1
    S1 --> S2
    S2 -- Sim --> S3
    S3 --> S4
    S4 -- Sim --> S5
    S5 --> F1
    F1 --> S7
    S4 -- Não --> S7
    S2 -- Não --> S6
    S6 --> A3
    A3 --> A2
```

---

## UC-08 — Gerar relatórios operacionais

```mermaid
flowchart TD
    subgraph A["Administrador"]
        direction TB
        A0((Início))
        A1[Acessar relatórios]
        A2[Escolher tipo de relatório]
        A3[Visualizar relatório]
    end

    subgraph S["Sistema"]
        direction TB
        S1[Consultar dados operacionais]
        S2{Dados encontrados?}
        S3[Gerar relatório]
        S4[Exibir relatório]
        S5[Informar falha ou ausência de dados]
        S6((Fim))
    end

    A0 --> A1
    A1 --> A2
    A2 --> S1
    S1 --> S2
    S2 -- Sim --> S3
    S3 --> S4
    S4 --> A3
    A3 --> S6
    S2 -- Não --> S5
    S5 --> S6
```
