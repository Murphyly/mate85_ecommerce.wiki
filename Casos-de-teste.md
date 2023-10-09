V1 - 02/10/23 - Especificar etapas, fluxo de eventos, cenários e casos de teste.
Autores: Equipe de desenvolvimento

> ## Fluxo básico cliente - Rota /website: 
FBC1 - O usuário abre a página do sistema e rola pela lista de produtos <br/>
	Dado que o usuário está na página inicial <br/>
	Então deve visualizar a listagem de produtos <br/>

FBC2 - O usuário filtra produtos por categoria <br/>
	Dado que o usuário está na página de listagem de produtos <br/>
	Quando aplica um filtro na visualização <br/>
	Então deve visualizar apenas produtos com os parâmetros informados <br/>

FBC3 - O usuário clica em um produto <br/>
	Dado que o usuário está na página de listagem de produtos <br/>
	Quando seleciona um produto disponível <br/>
	Então deve visualizar a página de detalhes do produto <br/>

FBC4 - O usuário alterna entre imagens do produto <br/>
	Dado que o usuário está na página de detalhes do produto <br/>
	Quando alterna a imagem do produto no carrossel <br/>
	Então deve visualizar as outras imagens do produto <br/>

FBC5 - O usuário visualiza as variações do produto <br/>
	Dado que o usuário está na página de detalhes do produto <br/>
	Quando seleciona variações de tamanho disponíveis <br/>
	Então deve visualizar o indicador do tamanho selecionado <br/>

FBC6 - O usuário visualiza as reviews do produto <br/>
	Dado que o usuário está na página de detalhes do produto <br/>
	Então deve visualizar as avaliações do produto <br/>

FBC7 - O usuário inclui variação de produto no carrinho <br/>
	Dado que o usuário está na página de detalhes do produto <br/>
Quando seleciona variações de tamanho disponíveis <br/>
E adiciona o produto ao carrinho de compras <br/>
Então deve visualizar o produto com a variação selecionada no carrinho de compras <br/>

FBC8 - O usuário visualiza carrinho <br/>
	Dado que o usuário está na página inicial <br/>
	Quando o seleciona o carrinho de compras <br/>
	Então deve ser direcionado à página do carrinho de compras <br/>

FBC9 - O usuário realiza checkout do pedido <br/>
	Dado que o usuário está na página de carrinho <br/>
	E possui produtos adicionados <br/>
	Quando realiza o checkout do carrinho <br/>
	Então deve realizar o checkout com sucesso <br/>

FBC9 - O usuário visualiza confirmação de pedido <br/>
	Dado que o usuário está na página inicial <br/>
	E possui pedidos confirmados <br/>
	Quando acessa a opção de meus pedidos <br/>
	Então deve visualizar os pedidos confirmados <br/>

FBC10 - O usuário visualiza status do pedido <br/>
	Dado que o usuário está na página de meus pedidos <br/>
	E possui pedidos confirmados <br/>
	Quando seleciona um pedido <br/>
	Então deve visualizar o status do pedido <br/>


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