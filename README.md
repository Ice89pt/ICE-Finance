# ICE-Finance

Aplicação pessoal de finanças, investimentos e aprendizagem financeira.

## Versão 0.5
- Módulo **Evolution** com comparação de pares cambiais.
- Indicador de variação de 1% ou mais na direcção da conversão.
- Estimativa configurável de custos (spread + comissão).
- Simulação virtual independente de 100 € por moeda estrangeira.
- Resultado cambial não realizado claramente identificado.
- Documentação da arquitectura partilhada com o ICE Forex Lab em [docs/ICE-Evolution-Shared-Module.md](docs/ICE-Evolution-Shared-Module.md).

## Estado técnico
A aplicação usa armazenamento local no dispositivo e taxas de referência diárias via Frankfurter/BCE. A actualização horária em servidor, sincronização entre dispositivos e notificações push ainda exigem backend e alojamento. Não existe ligação automática aos saldos Wise/Revolut nem execução de conversões.
