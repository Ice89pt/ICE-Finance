# ICE WORLD

Aplicação unificada de finanças pessoais, acompanhamento cambial, coleções e galeria.

## Preview de unificação v1.0
- Identidade ICE WORLD com tema escuro roxo e dourado.
- Dashboard com atalhos para Finance, Card Domain, Galeria e Academy.
- Mantidos os módulos financeiros existentes: conversor, taxas de referência, Wise manual, saldos, carteira, histórico, Evolution e Academy.
- Novo Card Domain para registos de cartas Dragon Ball e Pokémon.
- Nova Galeria para guardar URLs de imagens e legendas.
- Dados financeiros existentes continuam associados à chave local original `ice-finance-v03-data`; os dados de cartas e galeria usam estruturas próprias.
- PWA atualizada com nome ICE WORLD.

## Validação automática
O GitHub Actions executa verificações básicas em cada push e pull request:
- Sintaxe JavaScript de `app.js`.
- Estrutura essencial do manifesto PWA.
- Presença dos ficheiros centrais e da chave de armazenamento financeiro original.

## Limitações conhecidas
- O Card Domain é, nesta fase, um catálogo manual.
- A Galeria guarda URLs; não faz upload de imagens.
- Os ficheiros binários de arte e o ícone oficial ainda têm de ser adicionados ao repositório para aparecerem no preview publicado.
- Ainda falta teste visual em Android, validação funcional completa e preparação de APK/Capacitor.
- Não existe sincronização cloud nem ligação automática à Wise/Revolut.
- As taxas de demonstração/fallback não devem ser interpretadas como cotações em tempo real.
