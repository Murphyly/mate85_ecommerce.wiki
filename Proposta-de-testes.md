# Plano de Testes da Plataforma de E-Commerce - SHOPIC

[Casos de Teste Básicos](https://github.com/Murphyly/mate85_ecommerce/wiki/Casos-de-teste)

### :pushpin: Objetivo:
O objetivo deste plano de testes é garantir que a plataforma de e-commerce funcione corretamente, seja fácil de usar, segura e atenda às necessidades dos usuários. Testando os seguintes aspectos do sistema:
  1. Funcionalidade
  2. Usabilidade
  3. Interface
  4. Compatibilidade
  5. Performance
  6. Segurança

### :raising_hand: Atores:
- Criação do plano e casos de teste: Luca Meireles (Equipe de desenvolvimento do SHOPIC)
- Execução dos casos de teste: André Santos (Equipe de desenvolvimento do SHOPIC) 
- Acesso não guiado e feedback: Professor Rubisley para venda de camisas do GRUPRO

### :bookmark_tabs: Elenco de prováveis ferramentas:
- Interface, Usabilidade e Acessibilidade
  - [IEEE Virtual Lab](https://brand-experience.ieee.org/resources/virtual-ux-lab/)
- Teste Unitário e Funcionalidades
   - [Jest e React Testing Library](https://github.com/vercel/next.js/tree/canary/examples/with-jest?utm_source=segredo-dev&utm_medium=link&utm_campaign=post&utm_id=post-test-nextjs)
   - [LoadNinja](https://loadninja.com/free-trial/?utm_medium=paid_listing&utm_source=sth&utm_campaign=web-app-testing)
- Perfomance
   - [Apache JMeter](https://jmeter.apache.org/)
   - K6
- Compatibilidade
   - [BitBar](https://smartbear.com/product/bitbar/browser-testing/?utm_medium=paid_listing&utm_source=sth&utm_campaign=web-application-testing)
- Automação E2E
   - [Cypress](https://github.com/vercel/next.js/tree/canary/examples/with-cypress?utm_source=segredo-dev&utm_medium=link&utm_campaign=post&utm_id=post-test-nextjs#nextjs--cypress)
   - Robot Framework

### :page_with_curl: Escopo:
Este plano de testes abrangerá os seguintes aspectos da plataforma de e-commerce:
 1. Visualização de produtos
 2. Fluxo de compra
 3. Avaliação de produto
 4. Gerenciamento de usuário
 5. Gerenciamento de produtos

### :calendar: Cronograma de Testes:
Os testes serão conduzidos em várias fases, de acordo com o seguinte cronograma:

1. #### Criação dos Casos de Teste
Desenvolvimento dos primeiros casos de teste com base nos requisitos iniciais;

2. #### Execução do Testes 
Durante o início de cada Sprint os casos de testes referentes às funcionalidades desenvolvidas nas Sprints anteriores serão executados de forma manual;
Durante a Sprint, testes exploratórios devem ser realizados nas funcionalidades em andamento.

3. #### Automação do escopo de regressão e smoke
Durante as etapas de desenvolvimento, os casos de teste responsáveis pela regressão do sistema devem ser automatizados.

4. #### Smoke
Antes de cada deploy, um pequeno escopo com os principais testes de integração de cada funcionalidade devem ser executados para garantir que o sistema está estável e preparado para ser atualizado.

5. #### Regressão
Após cada deploy, o sistema deve ser submetido à regressão, onde os casos de teste fundamentais devem ser executados para garantir a estabilidade da plataforma.

### :white_check_mark: Critérios de Aceitação:
Os testes serão considerados bem-sucedidos se a plataforma atender aos seguintes critérios:
Não devem haver erros críticos nas funcionalidades.
A plataforma deve ser compatível com os navegadores especificados.
A usabilidade deve ser avaliada positivamente pelos usuários de teste.
A regressão dos casos de teste E2E deve ser realizada com sucesso.

### :chart_with_downwards_trend: Relatórios de Teste:
Serão gerados relatórios de testes detalhados após cada fase de testes, documentando os resultados, problemas identificados e ações corretivas necessárias.

### :checkered_flag: Aprovação e Liberação:
A plataforma será aprovada para lançamento somente após a conclusão bem-sucedida de todas as fases de teste e a correção de quaisquer problemas identificados.




