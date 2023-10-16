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

4. Checkout
       - Mudanças:
           - Retirada dos métodos de pagamento integrados à soluções como PayPal, apenas será gerado um código para pagamento via pix.
       - Justificativa:
           - O cliente (Fred Durão) informou não ser o nosso intuito de desenvolvimento.
       - Impactos nas funcionalidades:
           - Menos complexidade e um serviço a menos na arquitetura do sistema.
       - Impacto no sistema geral:
           - Não haverá uma tabela relacionada à pagamento e menos preocupação com a segurança de informações dos usuários.

5. Gerenciamento de contas (sem alterações de requisito)

6. Sistema de avaliação (sem alterações de requisito)

7. Promoções e descontos
   - Esse requisito foi movido para um TODO de uma versão futura

8 - Integração com redes sociais
    - Esse requisito foi movido para um TODO de uma versão futura

9 - Responsividade e Design Atraente (sem alterações de requisito)

10 - Gestão de Estoque
        - Mudanças:
           - Controle de estoque pelo produto item, cada tamanho item terá uma quantidade diferente que terá como primaryKey o sku definido pelo administrador.
       - Justificativa:
           - Foi a forma mais viável que facilitou o desenvolvimento pela equipe de acordo a tecnologia escolhida
       - Impactos nas funcionalidades:
           - O ID de productItem é o SKU
       - Impacto no sistema geral:
           - Afeta o sistema todo por se tratar da tabela principal, produto.

11. Configuração
   - Inclusão de novo requisito que permitirá o administrador configurar informações do site.
   - Visualiza ou não preço no card de produtos poderá ser alterado.