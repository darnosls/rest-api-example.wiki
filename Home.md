# rest-api-example
RESTful API example

REST é um estilo de arquitetura criado por Roy Fielding no ano 2000 para sua tese de doutorado.
A palavra REST é um acrônimo para: _Representational State Transfer_ ou em bom português: Transferência Representacional 
de Estado. 

Geralmente vemos o termo ser aplicado para o desenvolvimento de APIs, porém, por ser um estilo de arquitetura, REST
pode ser aplicado a qualquer sistema em diferentes contextos.

O REST é formado por um conjunto de especificações, que tem por objetivo facilitar a comunicação entre diferentes sistemas.
Quanto mais dessas especificações forem aplicadas mais REST será a aplicação, ou seja, ela será uma aplicação _RESTful_.
As especificações definem que para ser _RESTful_ a aplicação precisa ser:

- **_Client-Server_** - separa a responsabilidade do _backend_ e do _frontend_, ou seja, cada 
um deve trabalhar de forma independente.  

- **_Stateless_** - não pode manter estado da requisição. O servidor não deve guardar a sessão do cliente, 
ou seja, ao acessar um determinado recurso o cliente fornecerá todas as informações necessárias
que garanta que ele tenha permissão para consumir o recurso solicitado. Ex. credenciais de acesso, tokens.

- **_Cache_** - O servidor precisa informar ao cliente quando um recurso pode ser reutilizado.

- **_Uniform Interface_** - Procura-se estabelecer padrões para a aplicação. Nesse ponto destaca-se a padronização de 
quatro sub-requisitos.
    * Identificação uniforme dos recursos.
    * Manipulação dos recursos através de representações, nesse caso não é o próprio recurso que será manipulado e sim 
    a sua representação, como se fosse uma foto do que tem no _server_. Essa representação pode ser feita em diferentes
    formatos: JSON, XML, HTML, TXT entre outros.
    * Mensagens auto descritivas.
    * O uso de _hypermedia_ para fazer a navegação entre os recursos. Um bom exemplo disso é a própria _web_, quando fazemos
    uma navegação através de _links_ que nos levam de uma página a outra.
    

- **_Layered System_** - A arquitetura será construída em camadas, onde cada componente não pode ver além da camada
com a qual está a interagir, ou em outras palavras, o cliente não precisa saber quais são os processos 
executados quando ele acessa um determinado recurso.

- **_Code-On-Demand_** - Pode ser definido como a capacidade do cliente baixar e executar códigos do seu lado. 

## Comunicação utilizando o protocolo HTTP:

REST não define um protocolo padrão para comunicação entre as aplicações, ou seja, a arquitetura é livre para implementar o protocolo 
que lhe for conveniente, porém, o HTTP tornou-se a forma de se comunicar mais utilizado nas aplicações _RESTful_.
 
Por ser o protocolo mais utilizado, é interessante entender quando utilizar os seus principais verbos.
- **GET** - Quando precisar listar o recurso desejado.
- **POST** - Quando for criar um recurso.
- **PUT** - Quando precisar atualizar um recurso por inteiro.
- **PATCH** - Quando precisar atualizar parcialmente o recurso.
- **DELETE** - Quando for excluir recursos.

Os _status_ HTTP também são de grande importância quando for responder uma requisição do cliente, a correta implementação
desse ponto é caminho para atender o requisito _Uniform Interface_.
Os _status_ se dividem nas seguintes famílias.
- 2xx - Quando há sucesso
- 3xx - Redirecionamentos
- 4xx - Erro no lado do cliente
- 5xx - Erro no lado do servidor
