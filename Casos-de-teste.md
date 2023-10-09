V1 - 02/10/23 - Especificar etapas, fluxo de eventos, cenários e casos de teste.
Autores: Equipe de desenvolvimento

> ## Fluxo básico cliente - Rota /website: 
FBC1 - O usuário abre a página do sistema e rola pela lista de produtos <br/>
	&emsp; Dado que o usuário está na página inicial <br/>
	&emsp; Então deve visualizar a listagem de produtos <br/>

FBC2 - O usuário filtra produtos por categoria <br/>
	&emsp; Dado que o usuário está na página de listagem de produtos <br/>
	&emsp; Quando aplica um filtro na visualização <br/>
	&emsp; Então deve visualizar apenas produtos com os parâmetros informados <br/>

FBC3 - O usuário clica em um produto <br/>
	&emsp; Dado que o usuário está na página de listagem de produtos <br/>
	&emsp; Quando seleciona um produto disponível <br/>
	&emsp; Então deve visualizar a página de detalhes do produto <br/>

FBC4 - O usuário alterna entre imagens do produto <br/>
	&emsp; Dado que o usuário está na página de detalhes do produto <br/>
	&emsp; Quando alterna a imagem do produto no carrossel <br/>
	&emsp; Então deve visualizar as outras imagens do produto <br/>

FBC5 - O usuário visualiza as variações do produto <br/>
	&emsp; Dado que o usuário está na página de detalhes do produto <br/>
	&emsp; Quando seleciona variações de tamanho disponíveis <br/>
	&emsp; Então deve visualizar o indicador do tamanho selecionado <br/>

FBC6 - O usuário visualiza as reviews do produto <br/>
	&emsp; Dado que o usuário está na página de detalhes do produto <br/>
	&emsp; Então deve visualizar as avaliações do produto <br/>

FBC7 - O usuário inclui variação de produto no carrinho <br/>
	&emsp; Dado que o usuário está na página de detalhes do produto <br/>
        &emsp; Quando seleciona variações de tamanho disponíveis <br/>
        &emsp; E adiciona o produto ao carrinho de compras <br/>
        &emsp; Então deve visualizar o produto com a variação selecionada no carrinho de compras <br/>

FBC8 - O usuário visualiza carrinho <br/>
	&emsp; Dado que o usuário está na página inicial <br/>
	&emsp; Quando o seleciona o carrinho de compras <br/>
	&emsp; Então deve ser direcionado à página do carrinho de compras <br/>

FBC9 - O usuário realiza checkout do pedido <br/>
	&emsp; Dado que o usuário está na página de carrinho <br/>
	&emsp; E possui produtos adicionados <br/>
	&emsp; Quando realiza o checkout do carrinho <br/>
	&emsp; Então deve realizar o checkout com sucesso <br/>

FBC9 - O usuário visualiza confirmação de pedido <br/>
	&emsp; Dado que o usuário está na página inicial <br/>
	&emsp; E possui pedidos confirmados <br/>
	&emsp; Quando acessa a opção de meus pedidos <br/>
	&emsp; Então deve visualizar os pedidos confirmados <br/>

FBC10 - O usuário visualiza status do pedido <br/>
	&emsp; Dado que o usuário está na página de meus pedidos <br/>
	&emsp; E possui pedidos confirmados <br/>
	&emsp; Quando seleciona um pedido <br/>
	&emsp; Então deve visualizar o status do pedido <br/>


> ## Fluxo básico admin - Rota /admin: 
- FBA1 - O admin realiza login para acessar o dashboard. <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando abre o menu do administrador <br>
&emsp; E seleciona a página de dashboards <br>
&emsp; Então deve visualizar os dashboards disponíveis <br>

- FBA2 - O admin abre o dashboard e visualiza listagem de produtos <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa a página de dashboards <br>
&emsp; Então deve visualizar a listagem de produtos no dashboard <br>

- FBA3 - O admin clica no menu de adicionar produto; 
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de administrador <br>
&emsp; E seleciona a opção adicionar produto <br>
&emsp; Então deve visualizar o formulário para adicionar novo produto <br>

- FBA4 - O admin adiciona novo produto <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de administrador <br>
&emsp; E preenche o formulário para adicionar novo produto <br>
&emsp; Então o novo produto deve ser adicionado com sucesso <br>

- FBA5 - O admin visualiza informações do produto criado e adiciona itens do produto <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de administrador <br>
&emsp; E adiciona o menu de produtos <br>
&emsp; E adiciona novos itens ao produto selecionado <br>
&emsp; Então os itens devem ser adicionados com sucesso <br>

- FBA6 - O admin visualiza itens criados para o produto aberto <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de administrados <br>
&emsp; E acessa a página de produtos <br>
&emsp; Então deve visualizar os itens de cada produto <br>

- FBA7 - O admin atualiza o produto <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de produtos no painel do administrador <br>
&emsp; E edita um produto cadastrado <br>
&emsp; Então o produto deve ser atualizado com sucesso <br>

- FBA8 - O admin atualiza um item do produto. <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de produtos no painel do administrador <br>
&emsp; E edita um item cadastrado <br>
&emsp; Então o item deve ser atualizado com sucesso <br> 

- FBA9 - O admin clica no menu de adicionar uma categoria de produtos. <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de categorias no painel do administrador <br>
&emsp; E adiciona uma nova categoria <br>
&emsp; Então a categoria deve ser adicionada com sucesso <br> 

- FBA10 - O admin clica no menu de visualizar as categorias. <br>
&emsp; Dado que o admin está logado no sistema <br>
&emsp; Quando acessa o menu de categorias no painel do administrador <br>
&emsp; Então deve visualizar as categorias já cadastradas
