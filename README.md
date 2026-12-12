# ICE WORLD

Aplicação unificada de finanças pessoais, acompanhamento cambial, coleções e galeria.

## Preview de unificação v1.0
- Identidade ICE WORLD com tema escuro roxo e dourado.
- Dashboard com atalhos para Finance, Card Domain, Galeria e Academy.
- Mantidos os módulos financeiros existentes: conversor, taxas de referência, Wise manual, saldos, carteira, histórico, Evolution e Academy.
- Novo Card Domain para registos de cartas Dragon Ball e Pokémon.
- Nova Galeria para guardar URLs de imagens e legendas.
- Dados de cartas e galeria guardados no mesmo armazenamento local da aplicação, em chaves próprias; os registos financeiros existentes são preservados.
- PWA atualizada com nome ICE WORLD e cache independente.

## Limitações desta fase
- Card Domain é um catálogo manual inicial; ainda não tem reconhecimento automático de cartas, preços de mercado ou importação de coleções.
- A Galeria guarda endereços de imagens online; não faz upload nem armazena ficheiros locais.
- Os dados continuam locais ao dispositivo/browser e não sincronizam entre dispositivos.
- As cotações continuam a ser taxas de referência diárias; atualização horária em servidor e backend ficam para uma fase posterior.
- Não existe ligação automática a contas Wise/Revolut nem execução de conversões.

## Instalação
A aplicação é uma PWA. Publica a branch de preview num alojamento HTTPS para instalar pelo navegador. A geração de APK Android com Capacitor é uma etapa posterior, depois dos testes em dispositivos.
