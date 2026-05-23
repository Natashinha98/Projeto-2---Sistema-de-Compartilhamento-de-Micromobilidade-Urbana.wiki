# Diagramas de Sequência


---

## UC-01 — Consultar veículos disponíveis

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor U as Usuário
    participant S as Sistema
    participant GPS as Serviço GPS/Mapa
    participant F as Frota

    U->>+S: consultarVeiculosDisponiveis()
    S->>+GPS: obterLocalizacaoUsuario()
    GPS-->>-S: localização do usuário
    S->>+F: buscarVeiculosDisponiveis(localização)
    F-->>-S: veículos encontrados

    rect rgba(148, 163, 184, 0.18)
    alt há veículos disponíveis
        S-->>U: lista de veículos (local, tipo, bateria)
    else nenhum disponível
        S-->>U: indisponibilidade na região
    end
    end

    deactivate S
```

---

## UC-02 — Reservar veículo

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor U as Usuário
    participant S as Sistema
    participant V as Veículo
    participant R as Reserva

    U->>+S: reservarVeiculo(v)
    S->>+V: verificarDisponibilidade()
    V-->>-S: status do veículo

    rect rgba(148, 163, 184, 0.18)
    alt veículo disponível
        S->>+V: alterarEstado(Reservado)
        V-->>-S: estado alterado
        S->>+R: criarReserva(prazo 5 min)
        R-->>-S: reserva criada
        S-->>U: reserva confirmada
    else veículo indisponível
        S-->>U: veículo não disponível
    end
    end

    deactivate S
```

---

## UC-03 — Iniciar viagem

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor U as Usuário
    participant S as Sistema
    participant V as Veículo
    participant R as Reserva
    participant Vi as Viagem
    participant GPS as Serviço GPS/Mapa

    U->>+S: iniciarViagem(codigoQR)
    S->>+V: identificarPorQRCode(codigoQR)
    V-->>-S: veículo e estado

    rect rgba(148, 163, 184, 0.18)
    alt disponível ou reservado pelo próprio usuário
        rect rgba(148, 163, 184, 0.14)
        opt veículo reservado
            S->>+R: converterEmViagem()
            R-->>-S: reserva convertida
        end
        end

        S->>+V: desbloquear()
        V-->>-S: veículo desbloqueado
        S->>+Vi: criarViagem(usuario, veículo)
        Vi-->>-S: viagem iniciada
        S->>+GPS: iniciarRegistroPeriodico()
        GPS-->>-S: registro iniciado
        S-->>U: viagem iniciada
    else QR inválido ou veículo indisponível
        S-->>U: não foi possível iniciar
    end
    end

    deactivate S
```

---

## UC-04 — Finalizar viagem e pagar

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor U as Usuário
    participant S as Sistema
    participant GPS as Serviço GPS/Mapa
    participant T as Tarifa
    participant P as Pagamento
    participant G as Gateway de Pagamento
    participant V as Viagem

    U->>+S: solicitarFinalizacao()
    S->>+GPS: validarAreaPermitida()
    GPS-->>-S: resultado da validação

    rect rgba(148, 163, 184, 0.18)
    alt área permitida
        S->>+T: calcularValorFinal()
        T-->>-S: valor final
        S->>+P: criarPagamento(valor final)
        P-->>-S: pagamento criado
        S->>+G: processarPagamento(valor final)
        G-->>-S: status do pagamento

        rect rgba(148, 163, 184, 0.14)
        alt pagamento aprovado
            S->>+V: finalizar()
            V-->>-S: viagem finalizada
            S-->>U: recibo da viagem
        else pagamento recusado
            S->>+V: marcarPagamentoPendente()
            V-->>-S: pendência registrada
            S-->>U: pagamento pendente
        end
        end

    else área inválida
        S-->>U: estacionamento fora da área permitida
    end
    end

    deactivate S
```

---

## UC-05 — Gerenciar frota

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor A as Administrador
    participant S as Sistema
    participant M as ModeloVeículo
    participant V as Veículo

    A->>+S: cadastrarOuEditarVeiculo(dados)
    S->>+M: validarModelo(dadosModelo)
    M-->>-S: resultado da validação
    S->>+V: validarDados(dadosVeiculo)
    V-->>-S: resultado da validação

    rect rgba(148, 163, 184, 0.18)
    alt dados válidos
        S->>+V: salvarVeiculo()
        V-->>-S: veículo salvo
        S-->>A: veículo cadastrado/atualizado
    else dados inválidos ou duplicados
        S-->>A: solicitar correção
    end
    end

    deactivate S
```

---

## UC-06 — Monitorar frota e manutenção

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor E as Equipe Operacional
    participant S as Sistema
    participant GPS as Serviço GPS/Mapa
    participant M as Sistema de Monitoramento
    participant V as Veículo
    participant O as Ordem de Serviço

    E->>+S: abrirPainelOperacional()
    S->>+GPS: obterPosicoesDaFrota()
    GPS-->>-S: posições atualizadas
    S->>+M: verificarOcorrencias()
    M->>+V: consultarBateriaEStatus()
    V-->>-M: dados do veículo
    M-->>-S: ocorrências encontradas

    rect rgba(148, 163, 184, 0.18)
    alt bateria baixa, defeito ou parado > 24h
        S->>+O: gerarOrdemServico()
        O-->>-S: ordem gerada
        S-->>E: alerta e ordem de serviço
    else sem ocorrências
        S-->>E: frota em operação normal
    end
    end

    deactivate S
```

---

## UC-07 — Gerenciar zonas e limites

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor E as Administrador/Equipe Operacional
    participant S as Sistema
    participant Z as Zona
    participant F as Firmware do Veículo

    E->>+S: cadastrarOuEditarZona(area, tipo)
    S->>+Z: validarArea(area)
    Z-->>-S: resultado da validação

    rect rgba(148, 163, 184, 0.18)
    alt área válida
        S->>+Z: salvarZona(regras)
        Z-->>-S: zona registrada

        rect rgba(148, 163, 184, 0.14)
        opt zona de velocidade reduzida
            S->>+F: atualizarLimiteVelocidade(zona)
            F-->>-S: limite atualizado
        end
        end

        S-->>E: zona registrada
    else área inválida ou duplicada
        S-->>E: solicitar ajuste
    end
    end

    deactivate S
```

---

## UC-08 — Gerar relatórios operacionais

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false}, "themeVariables": {
    "background": "transparent",

    "textColor": "#f9fafb",
    "primaryTextColor": "#f9fafb",
    "secondaryTextColor": "#f9fafb",
    "tertiaryTextColor": "#f9fafb",

    "actorBkg": "#1f2937",
    "actorBorder": "#f9fafb",
    "actorTextColor": "#f9fafb",
    "actorLineColor": "#f9fafb",

    "signalColor": "#f9fafb",
    "signalTextColor": "#f9fafb",

    "labelBoxBkgColor": "#334155",
    "labelBoxBorderColor": "#f9fafb",
    "labelTextColor": "#f9fafb",
    "loopTextColor": "#f9fafb",

    "activationBkgColor": "#f9fafb",
    "activationBorderColor": "#f9fafb",
    "sequenceNumberColor": "#f9fafb",

    "noteBkgColor": "#1f2937",
    "noteTextColor": "#f9fafb",
    "noteBorderColor": "#f9fafb"
}}}%%
sequenceDiagram
    actor A as Administrador
    participant S as Sistema
    participant D as Dados Operacionais
    participant R as Relatório

    A->>+S: gerarRelatorio(tipo)
    S->>+D: consultarDados(tipo)
    D-->>-S: dados encontrados

    rect rgba(148, 163, 184, 0.18)
    alt dados encontrados
        S->>+R: montarRelatorio(dados)
        R-->>-S: relatório gerado
        S-->>A: relatório gerado
    else erro na consulta
        S-->>A: falha ao gerar relatório
    end
    end

    deactivate S
```
