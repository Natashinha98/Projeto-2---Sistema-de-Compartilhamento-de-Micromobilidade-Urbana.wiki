# Diagramas de Estados



---

## Viagem

```mermaid
stateDiagram-v2

    state "Em Andamento" as A
    state "Pendente de Pagamento" as P
    state "Finalizada" as F

    [*] --> A : iniciar viagem
    A --> F : finalizar [pagamento aprovado]
    A --> P : finalizar [pagamento recusado]
    P --> F : pagamento regularizado
    F --> [*]
```

---

## Reserva

```mermaid
stateDiagram-v2

    state "Ativa" as A
    state "Convertida" as C
    state "Expirada" as E
    state "Cancelada" as X

    [*] --> A : criar reserva
    A --> C : desbloquear [dentro do prazo]
    A --> E : prazo de 5 min expira
    A --> X : cancelar()
    C --> [*]
    E --> [*]
    X --> [*]
```

---

## Pagamento

```mermaid
stateDiagram-v2

    state "Pendente" as P
    state "Aprovado" as A
    state "Recusado" as R

    [*] --> P : processar()
    P --> A : autorizado pelo gateway
    P --> R : recusado pelo gateway
    R --> P : nova tentativa
    A --> [*]
    R --> [*] : cobrança mantida pendente
```

---

## Ordem de Serviço

```mermaid
stateDiagram-v2

    state "Aberta" as A
    state "Em Andamento" as E
    state "Concluída" as C

    [*] --> A : gerar ordem
    A --> E : iniciar atendimento
    E --> C : concluir()
    C --> [*]
```

---

## Vínculo Acadêmico

```mermaid
stateDiagram-v2

    state "Pendente" as P
    state "Aprovado" as A
    state "Recusado" as R

    [*] --> P : solicitar comprovação
    P --> A : documentação validada
    P --> R : documentação recusada
    R --> P : reenviar documentação
    A --> [*]
```

---
## Veículo

```mermaid
stateDiagram-v2
    direction LR

    state "Disponível" as D
    state "Reservado" as R
    state "Em Uso" as U
    state "Bateria Crítica" as B
    state "Recolhido" as C
    state "Manutenção" as M

    [*] --> D : cadastrar veículo

    D --> R : reservar
    R --> D : expirar/cancelar
    R --> U : desbloquear no prazo
    D --> U : desbloqueio imediato

    U --> D : finalizar viagem
    U --> B : bateria <= 10%
    U --> M : defeito reportado

    B --> C : recolher
    C --> M : encaminhar
    M --> D : liberar para uso
```
---

## Usuário

```mermaid
stateDiagram-v2
    direction TB

    state "Cadastrado" as C
    state "Consultando Veículos" as CV
    state "Com Reserva" as R
    state "Em Viagem" as V
    state "Pagamento Pendente" as P

    [*] --> C : cadastrar usuário

    C --> CV : consultar veículos

    CV --> R : reservar veículo
    CV --> V : desbloqueio imediato

    R --> V : iniciar viagem
    R --> C : reserva expira/cancela

    V --> C : finalizar [pagamento aprovado]
    V --> P : finalizar [pagamento recusado]

    P --> C : regularizar pagamento
```

---

## GPS

```mermaid
stateDiagram-v2
    direction TB

    state "Aguardando Sinal" as A
    state "Localizando" as L
    state "Posição Registrada" as P
    state "Zona Validada" as Z
    state "Falha de Localização" as F

    [*] --> A : iniciar GPS

    A --> L : sinal encontrado
    A --> F : sinal indisponível

    L --> P : registrar posição
    P --> Z : consultar zona

    F --> A : tentar novamente

    Z --> [*]
```

---

## Zona

```mermaid
stateDiagram-v2
    direction TB

    state "Criada" as C
    state "Configurada" as G
    state "Ativa" as A
    state "Editada" as E
    state "Inativa" as I

    [*] --> C : cadastrar zona

    C --> G : definir tipo e regras
    G --> A : validar área

    A --> E : editar zona
    E --> G : salvar alterações

    A --> I : desativar/remover
    I --> A : reativar

    A --> [*]
```

---

## Administrador

```mermaid
stateDiagram-v2
    direction TB

    state "Autenticado" as A
    state "Gerenciando Frota" as F
    state "Gerenciando Zonas" as Z
    state "Gerando Relatório" as R
    state "Ação Concluída" as C

    [*] --> A : login

    A --> F : acessar frota
    A --> Z : acessar zonas
    A --> R : acessar relatórios

    F --> C : salvar alterações
    Z --> C : salvar regras
    R --> C : gerar relatório

    C --> A : voltar ao painel
```

---

## Relatório

```mermaid
stateDiagram-v2
    direction TB

    state "Solicitado" as S
    state "Coletando Dados" as D
    state "Gerado" as G
    state "Exportado" as E
    state "Erro" as X

    [*] --> S : solicitar relatório

    S --> D : consultar dados

    D --> G : dados encontrados
    D --> X : erro na consulta

    G --> E : exportar
    G --> [*] : apenas visualizar

    X --> S : tentar novamente

    E --> [*]
```

---

## Equipe Operacional

```mermaid
stateDiagram-v2
    direction TB

    state "Autenticada" as A
    state "Monitorando Frota" as M
    state "Analisando Alerta" as L
    state "Tratando Ordem" as O
    state "Atendimento Finalizado" as F

    [*] --> A : login

    A --> M : acessar painel operacional
    M --> L : alerta identificado
    L --> O : assumir ordem de serviço
    O --> F : concluir atendimento

    F --> M : voltar ao monitoramento
```