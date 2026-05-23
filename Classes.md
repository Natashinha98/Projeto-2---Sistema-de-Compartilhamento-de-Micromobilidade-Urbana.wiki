# Diagramas de Classes

Esta página apresenta os diagramas de classes do **Sistema de Compartilhamento de Micromobilidade Urbana**.

Para facilitar a visualização, os diagramas foram divididos por domínio. O diagrama completo é apresentado ao final como referência geral.

---

## Visão Geral

O diagrama abaixo apresenta um mapa simplificado dos principais domínios do sistema e suas relações centrais.

Subclasses, enumerações e classes auxiliares aparecem nos diagramas específicos de cada domínio.

![Diagrama de Classes — Visão Geral](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/02_classes/DiagramaClasses_VisaoGeral.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/02_classes/DiagramaClasses_VisaoGeral.puml)

---

## Usuários e Pacotes

Este diagrama detalha as classes relacionadas aos usuários do sistema, ao vínculo acadêmico e aos pacotes de desconto.

Ele inclui:

- `Usuario`
- `UsuarioAcademico`
- `VinculoAcademico`
- `Pacote`
- `PacoteBronze`
- `PacotePrata`
- `PacoteOuro`
- enumerações relacionadas a tipo e status de vínculo

![Diagrama de Classes — Usuários e Pacotes](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/02_classes/DiagramaClasses_Usuarios.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/02_classes/DiagramaClasses_Usuarios.puml)

---

## Frota e Operação

Este diagrama representa as classes ligadas à frota, localização, zonas, ordens de serviço e operação do sistema.

Ele inclui:

- `Veiculo`
- `ModeloVeiculo`
- `Localizacao`
- `Municipio`
- `Zona`
- `ReporteDefeito`
- `OrdemServico`
- `EquipeOperacional`
- `Administrador`
- `Relatorio`
- enumerações operacionais relacionadas a estado do veículo, tipo de zona, ordens e relatórios

![Diagrama de Classes — Frota e Operação](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/02_classes/DiagramaClasses_Frota.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/02_classes/DiagramaClasses_Frota.puml)

---

## Viagem e Pagamento

Este diagrama detalha as classes relacionadas a reserva, viagem, registro GPS, tarifação, pagamento e integração com gateway.

Ele inclui:

- `Reserva`
- `Viagem`
- `RegistroGPS`
- `Tarifa`
- `Pagamento`
- `FormaPagamento`
- `CartaoCredito`
- `CarteiraDigital`
- `GatewayPagamento`
- enumerações relacionadas a status de reserva, viagem e pagamento

![Diagrama de Classes — Viagem e Pagamento](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/02_classes/DiagramaClasses_ViagemPagamento.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/02_classes/DiagramaClasses_ViagemPagamento.puml)

---

## Diagrama Completo

O diagrama completo reúne todas as classes e relações em uma única visualização.

Como ele é mais denso, o diagrama foi divido por domínios. Esta versão completa serve como referência geral da modelagem.

![Diagrama de Classes — Completo](https://raw.githubusercontent.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/main/diagramas/02_classes/DiagramaClasses.svg)

[Ver arquivo PlantUML](https://github.com/Natashinha98/Projeto-2---Sistema-de-Compartilhamento-de-Micromobilidade-Urbana/blob/main/diagramas/02_classes/DiagramaClasses.puml)

---
