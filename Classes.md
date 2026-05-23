# Diagrama de Classes



```mermaid
classDiagram
    direction LR

    class Usuario {
        +id: int
        +nome: String
        +email: String
        +tipoUsuario: String
        +saldoCreditos: double
        +consultarVeiculos(): void
        +reservarVeiculo(): void
        +iniciarViagem(): void
        +finalizarViagem(): void
        +reportarDefeito(): void
    }

    class Veiculo {
        +id: int
        +modelo: String
        +tipo: String
        +nivelBateria: int
        +estado: String
        +velocidadeAtual: int
        +reservar(): void
        +desbloquear(): void
        +bloquear(): void
        +alterarEstado(): void
    }

    class GPS {
        +id: int
        +latitude: double
        +longitude: double
        +registrarPosicao(): void
        +validarEstacionamento(): boolean
        +consultarZona(): Zona
    }

    class Viagem {
        +id: int
        +dataInicio: DateTime
        +dataFim: DateTime
        +valorBase: double
        +valorFinal: double
        +status: String
        +calcularValor(): double
        +aplicarDescontos(): void
        +registrarPosicao(): void
        +finalizar(): void
    }

    class Pagamento {
        +id: int
        +valor: double
        +formaPagamento: String
        +status: String
        +processarPagamento(): void
        +confirmar(): void
        +recusar(): void
    }

    class Zona {
        +id: int
        +nome: String
        +tipo: String
        +velocidadeMaxima: int
        +estacionamentoPermitido: boolean
        +validarLocal(): boolean
        +aplicarLimite(): void
    }

    class Administrador {
        +id: int
        +nome: String
        +cadastrarVeiculo(): void
        +gerenciarFrota(): void
        +gerenciarTarifas(): void
        +gerenciarZonas(): void
        +gerarRelatorio(): void
    }

    class Relatorio {
        +id: int
        +tipo: String
        +dataGeracao: DateTime
        +periodo: String
        +gerarRelatorio(): void
        +exportarRelatorio(): void
    }

    class EquipeOperacional {
        +id: int
        +nome: String
        +monitorarFrota(): void
        +tratarOrdemServico(): void
    }

    class OrdemServico {
        +id: int
        +tipo: String
        +motivo: String
        +status: String
        +abrir(): void
        +assumir(): void
        +concluir(): void
    }

    Usuario "1" --> "0..*" Viagem : realiza
    Usuario "1" --> "0..*" Veiculo : consulta/reserva

    Viagem "0..*" --> "1" Veiculo : utiliza
    Viagem "1" --> "1" GPS : usa
    Viagem "1" --> "1" Pagamento : gera

    GPS "1" --> "0..*" Zona : consulta

    Administrador "1" --> "0..*" Veiculo : cadastra
    Administrador "1" --> "0..*" Zona : gerencia
    Administrador "1" --> "0..*" Relatorio : gera

    EquipeOperacional "1" --> "0..*" Veiculo : monitora
    EquipeOperacional "1" --> "0..*" OrdemServico : trata
    OrdemServico "0..*" --> "1" Veiculo : direcionada a
```
