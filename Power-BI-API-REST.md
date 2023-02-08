## Introdução

Através da API REST do Power BI é possível gerenciar e analisar dados de uso do Power BI Service, executar operações de administrador no ambiente e inserir determinados conteúdos ao serviço. Estarei disponibilizando a documentação específica fornecida pela Microsoft onde é possível conhecer todos os pontos de extremidade disponíveis para utilização, além de pode entender melhor sobre as limitações da API.


* [Documentação - Usando as APIs REST do Power BI](https://learn.microsoft.com/pt-br/rest/api/power-bi/)


Para utilizar a API é necessário configurar o ambiente Azure para que tenhamos as devidas permissões para utilização do serviço. No próximo bloco irei mostrar brevemente como configurar e habilitar as persmissões.

## Configuração do ambiente Azure

Primeiramente você precisa criar um Azure Active Directory com uma licença Power BI Pro e acessos de administrador. Vale lembrar que é possível testar todas essas funcionalidade utilizando o período de testes de 30 dias que a Microsoft fornece tanto para o Office 365 quanto para o Power Bi Pro, não irei entrar no detalhe sobre como fazer pois já existe bastante conteúdo na internet sobre este ponto. Segue passo a passo para criar o aplicativo Azure.

1. Abra a página (https://dev.powerbi.com/apps)
2. Faça login com seu usuário e senha do Power BI

![image](https://user-images.githubusercontent.com/102273067/217397196-29db7311-7671-401f-b414-3740cfb0e1da.png)


3. Preencha o nome do aplicativo e selecione todas as permissões conforme a imagem abaixo  

![image](https://user-images.githubusercontent.com/102273067/217397373-742f2a5b-4cbf-44e7-908b-482e59250e6a.png)
![image](https://user-images.githubusercontent.com/102273067/217397607-c0c1c48a-058b-4fa1-83c0-e03aedf61f0c.png)

4. Crie um workspace ou pule esta etapa conforme imagem abaixo

![image](https://user-images.githubusercontent.com/102273067/217398099-f7f92991-062b-447f-9241-8917e7055357.png)

5. Este passo é opcional caso tenha criado um workspace vazio

![image](https://user-images.githubusercontent.com/102273067/217398296-992327a3-57ed-4edb-acd1-fa19300984e3.png)

6. Após concluir todos os steps você já terá criado o aplicativo e terá acesso ao id do mesmo

![image](https://user-images.githubusercontent.com/102273067/217398704-23183def-955b-45d7-bbeb-8d59160fad7a.png)

7. Agora devemos acessar a página de aplicativos do Azure para terminar algumas configurações

* [Portal Azure - Aplicativos](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade)

![image](https://user-images.githubusercontent.com/102273067/217399035-314fdadb-2d5f-4f9d-9742-b08de2613017.png)

8. Abra o aplicativo que você acabou de criar e clique em "API permissions" na barra lateral

![image](https://user-images.githubusercontent.com/102273067/217399223-2570c698-0bd4-49a7-b935-f4ae297fe1a8.png)

9. Na próxima página clique em "Grant Admin Consent for..."

![image](https://user-images.githubusercontent.com/102273067/217399475-2188c154-ed99-471e-a75b-f272f023b7cf.png)

![image](https://user-images.githubusercontent.com/102273067/217399500-c827ab2a-316f-47bf-83fc-9ce32a69c3ac.png)

Na coluna status as permissões serão atualizadas concedendo acesso de administrador para o aplicativo

![image](https://user-images.githubusercontent.com/102273067/217399614-7bf70089-6126-48ea-b3d3-a9a4afef641a.png)

10. Ainda no Portal Azure, crie um grupo de segurança e adicione o aplicativo criado nele

Na aba lateral procure a opção "Grupos" e clique nele

![image](https://user-images.githubusercontent.com/102273067/217400599-0f0a4f8f-7775-4e3b-ae1b-e03cd87fa4f3.png)

O "Group Type" deverá ser "Security" e preencha o nome e a descrição e após isso clique em criar

![image](https://user-images.githubusercontent.com/102273067/217400920-a5ff63b5-8311-4cd1-951d-c93735c43171.png)

Acesse o grupo criado e clique em "Membros" e após isso em "Adicionar Membros" e adicione o aplicativo que criamos

![image](https://user-images.githubusercontent.com/102273067/217401131-657a3bd1-bab9-47a2-a619-2954eebe2d0b.png)
![image](https://user-images.githubusercontent.com/102273067/217401258-d03e996f-d0dd-417a-803d-b1f9f5285ea4.png)

11. Por último, devemos acessar o Portal de Administração do Power BI e habilitar três opções conforme imagem abaixo

Em uma das opções ao habilitar será necessário colocar o grupo de segurança criado

![image](https://user-images.githubusercontent.com/102273067/217401740-e2cb87d6-2dce-41e8-9dcf-e6ca8a2afc0f.png)

Com isso, finalizamos as etapas de configuração do ambiente para podermos consumir as APIS.

## Quais as formas de utilizar a API

A forma mais simples de utilizar a API é através da própria página de documentação da Microsoft, porém dependendo de qual escopo você irá utilizar o serviço, você poderá consumir a API de diferentes formas.

Nesta documentação irei focar especificamente nos escopos de administração da API com foco em métricas de utilização e consumo de informações do Power BI Service porém irei resumir brevemente as formas que conheço para consumir a API.


* ###  **Página da documentação da API**

Está é a forma mais simples de consumir a API. Basicamente você precisa acessar a pagina da documentação e escolher qual chamada você que acessar e clicar em experimente e pronto você já estará utilizando a API. Em cada chamada você poderá ver quais as limitações da API, por exemplo, APIs de admin você necessariamente precisa ser um administrador Power BI ou Office 365 para utilizar. 

Para tarefas do dia a dia considero esta a melhor opção para consumir as APIs do Power BI

* ###  **Power BI PowerShell Cmdlets**

Através do Windows PowerShell (ISE) é possível executar vários comandos para consumir a API. Está solução também é bem prática, principalmente quando quereremos utilizar APIs para adicionar ou deletar reports ou workspaces por exemplo. Deixarei abaixo o link para uma documentação que pode auxiliar na utilização.

[Acompanhar atividades do usuário no Power BI](https://learn.microsoft.com/pt-br/power-bi/admin/service-admin-auditing#use-the-activity-log)


* ###  **Power Query e Power BI**
* ###  **Python**

Escrevi e testei um código em python funcional para poder consumir algumas API e deixo aberto para quem quiser acrescentar melhorias no código pois não sou exatamente um expert na linguagem.

