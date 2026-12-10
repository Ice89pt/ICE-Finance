# ICE-Finance

Aplicação pessoal de finanças, investimentos e aprendizagem financeira.

## Versão 0.8
- Painel inicial simplificado: removidos os cartões-resumo redundantes da carteira e dos investimentos.
- Novo gráfico de subidas e descidas diárias das moedas face ao dia anterior.
- Indicadores percentuais de variação positiva/negativa na lista de moedas.
- Actualização do service worker para evitar servir indefinidamente o HTML antigo.

## Versão 0.6
- Módulo **Evolution** com comparação de pares cambiais.
- Indicador de variação de 1% ou mais na direcção da conversão.
- Estimativa configurável de custos (spread + comissão).
- Simulação virtual independente de 100 € por moeda estrangeira.
- Resultado cambial não realizado claramente identificado.
- Documentação da arquitectura partilhada com o ICE Forex Lab em [docs/ICE-Evolution-Shared-Module.md](docs/ICE-Evolution-Shared-Module.md).
- Campos sem cotação deixam de apresentar valores fictícios de 0 €.
- Pré-visualização de simulação Wise por par e montante, com alternativa manual se a consulta directa falhar.
- Separação entre taxas BCE de referência e simulações indicativas da Wise.

## Estado técnico
A aplicação usa armazenamento local no dispositivo e taxas de referência diárias via Frankfurter/BCE. A actualização horária em servidor, sincronização entre dispositivos e notificações push ainda exigem backend e alojamento. Não existe ligação automática aos saldos Wise/Revolut nem execução de conversões.
