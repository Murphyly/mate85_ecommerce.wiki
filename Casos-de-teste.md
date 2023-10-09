V1 - 02/10/23 - Especificar etapas, fluxo de eventos, cenários e casos de teste.
Autores: Equipe de desenvolvimento

> ## Fluxo básico cliente - Rota /website: 
FBC1 - O usuário abre a página do sistema e rola pela lista de produtos <br/>
	Dado que o usuário está na página inicial
	Então deve visualizar a listagem de produtos

FBC2 - O usuário filtra produtos por categoria
	Dado que o usuário está na página de listagem de produtos
	Quando aplica um filtro na visualização
	Então deve visualizar apenas produtos com os parâmetros informados

FBC3 - O usuário clica em um produto
	Dado que o usuário está na página de listagem de produtos
	Quando seleciona um produto disponível
	Então deve visualizar a página de detalhes do produto

FBC4 - O usuário alterna entre imagens do produto
	Dado que o usuário está na página de detalhes do produto
	Quando alterna a imagem do produto no carrossel
	Então deve visualizar as outras imagens do produto

FBC5 - O usuário visualiza as variações do produto
	Dado que o usuário está na página de detalhes do produto
	Quando seleciona variações de tamanho disponíveis
	Então deve visualizar o indicador do tamanho selecionado

FBC6 - O usuário visualiza as reviews do produto
	Dado que o usuário está na página de detalhes do produto
	Então deve visualizar as avaliações do produto

FBC7 - O usuário inclui variação de produto no carrinho
	Dado que o usuário está na página de detalhes do produto
Quando seleciona variações de tamanho disponíveis
E adiciona o produto ao carrinho de compras
Então deve visualizar o produto com a variação selecionada no carrinho de compras

FBC8 - O usuário visualiza carrinho
	Dado que o usuário está na página inicial
	Quando o seleciona o carrinho de compras
	Então deve ser direcionado à página do carrinho de compras


FBC9 - O usuário realiza checkout do pedido
	Dado que o usuário está na página de carrinho
	E possui produtos adicionados
	Quando realiza o checkout do carrinho
	Então deve realizar o checkout com sucesso

FBC9 - O usuário visualiza confirmação de pedido
	Dado que o usuário está na página inicial
	E possui pedidos confirmados
	Quando acessa a opção de meus pedidos
	Então deve visualizar os pedidos confirmados

FBC10 - O usuário visualiza status do pedido
	Dado que o usuário está na página de meus pedidos
	E possui pedidos confirmados
	Quando seleciona um pedido
	Então deve visualizar o status do pedido


> ## Fluxo básico admin - Rota /admin: 
- FBA1 - O admin realiza login para acessar o dashboard.
- FBA2 - O admin abre o dashboard e visualiza listagem de produtos;
- FBA3 - O admin clica no menu de adicionar produto; 
- FBA4 - O admin adiciona novo produto;
- FBA5 - O admin visualiza informações do produto criado e adiciona itens do produto; 
- FBA6 - O admin visualiza itens criados para o produto aberto; 
- FBA7 - O admin atualiza o produto; 
- FBA8 - O admin atualiza um item do produto. 
- FBA9 - O admin clica no menu de adicionar uma categoria de produtos.
- FBA10 - O admin clica no menu de visualizar as categorias.