# Diagramas de Estados

Um diagrama de estados para cada classe do sistema que possui ciclo de vida próprio.

---

## Viagem

```mermaid
stateDiagram-v2
    direction LR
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
    direction LR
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
    direction LR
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
    direction LR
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
    direction LR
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