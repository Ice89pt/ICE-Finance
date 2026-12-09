# ICE Evolution — módulo partilhado

## Objectivo
Disponibilizar a Evolution no ICE Forex Lab e no ICE Finance, com uma única lógica de taxas, pares cruzados e simulações.

## ICE Forex Lab
- Comparação de pares entre todas as moedas acompanhadas.
- EUR como moeda-base inicial, com origem e destino seleccionáveis.
- Variação percentual face à observação anterior disponível.
- Sinalização a partir de +1% ou -1%, indicando claramente a direcção favorecida.
- Comparação teórica da rota directa com a rota via EUR.
- Custos, spread e comissão apresentados separadamente; sem cotação executável, o sinal é apenas indicativo.

## ICE Finance
- Carteira virtual de simulação independente: 100 EUR iniciais por cada moeda estrangeira acompanhada.
- Registo das unidades adquiridas na data de início e valorização actual em EUR.
- Resultado cambial não realizado, separado de lucros realizados.
- Histórico da data-base e das cotações usadas.
- Sem ligação bancária implícita e sem execução de conversões.

## Universo cambial
Carteira principal: USD, BRL, GBP, JPY, CHF, CAD, AUD e CNY.
Moedas secundárias: SGD, NOK, SEK, NZD, MXN e PLN.
EUR é a moeda-base. AED mantém-se no registo legado da aplicação, mas não integra a lista Evolution inicial.

## Arquitectura de actualização
1. Um serviço de servidor consulta uma fonte cambial fiável e adequada à licença de utilização.
2. Guarda taxas, data/hora, fonte e estado de qualidade.
3. Calcula taxas cruzadas e snapshots históricos.
4. Serve a mesma API ao ICE Forex Lab e ao ICE Finance.
5. O servidor pode executar verificações horárias sem a aplicação aberta.
6. As aplicações actualizam a interface ao abrir, ao pedir refresh ou ao receber uma actualização suportada.

## Limitações do protótipo v0.5
- A Evolution foi integrada no ICE Finance com taxas diárias de referência via Frankfurter/BCE.
- A comparação de pares usa a observação diária anterior disponível, não uma série horária própria.
- A carteira virtual é local ao dispositivo/browser e ainda não sincroniza entre dispositivos.
- A actualização horária em servidor, notificações push e API comum ainda precisam de backend e alojamento.
- A aplicação não acede automaticamente aos saldos reais da Wise/Revolut.

## Regra de interpretação
Uma taxa cruzada que melhora 1% ou mais pode ser favorável à conversão na direcção indicada, antes de custos. Só se considera vantagem líquida depois de confirmar a taxa executável e todos os custos. Valorização cambial não realizada não é lucro realizado.
