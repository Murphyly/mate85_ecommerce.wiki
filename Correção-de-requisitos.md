> Descrição das Correções:

1. Catálogos de produtos (Sem alterações de requisitos)

2. Categorias e Filtros
    - Mudanças:
        - Organização das camisas em categorias gerais cadastradas
        - Opção de filtrar camisas por Preço e Tamanho apenas
    - Justificativa:
        - Conseguir entregar um sistema com um fluxo de informação estável e funcional. No futuro poderemos rever essa adição de maior complexidade.
    - Impactos nas funcionalidades:
        - Conseguiremos um desenvolvimento mais rápido e fácil de ser conectado com os outros componentes do sistema
    - Impacto no sistema geral:
        - Inicialmente teremos menos recursos de filtragem, mas será implementado de forma a suportar correções e adições futuras

3. Carrinho de Compras:
    - Mudanças:
        - Adição de produto item com variações de tamanho e valores variáveis a cada item.
    - Justificativa:
        - Apesar de aumentar a complexidade, a equipe considerou um artefato importante para as características de um e-commerce
    - Impactos nas funcionalidades:
        - Com a adição de uma tabela productItem, houve aumento da complexidade considerando que iremos realizar join a cada visualização de produto, porém como o nextJs permite cacheamento facilitado, não é um custo que irá afetar a performance do sistema.
    - Impacto no sistema geral:
        - Todas as telas dependentes de produto precisaram aguardar uma milestone para o refatoramento de produto.