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