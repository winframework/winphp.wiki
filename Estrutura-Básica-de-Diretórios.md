# Estrutura:

- [app](#app)
    - [block](#block)
    - [config](#config)
    - [controller](#controller)
    - [model](#model)
    - [view](#view)
- [data](#data)
- [lib](#lib)
    - [autoload.php](#autoloadphp)
- [public](#public)
- [index.php](#indexphp)
- [.htaccess](#htaccess)


# Descrição:

- ## app
  Contém arquivos de código fonte BACK-END e FRONT-END.

  - ### block
    Contém arquivos .PHTML mas que NÃO são páginas.
    Esses blocos podem ser usados dentro de views para reusabilidade de códigos PHTML que irão se repetir.

  - ### config
    Contém arquivos .PHP de configurações básicas.

  - ### controller
    Contém lógica BACK-END para a chamada dos Models.
    Controllers são executados antes do carregamento da página, portanto neles é possível definir título das 
    páginas, variáveis e etc.

  - ### view
    Contém páginas e sub-páginas em .PHTML.

- ## data
  Diretório onde o framework armazena arquivos de upload, cache, temporários ou qualquer outro tipo de arquivo 
  gerado automaticamente pelo framework.


- ## lib
  Contém arquivo autoload.php e bibliotecas de terceiros.

  - ### autoload.php
    Responsável por incluir os arquivos PHP automaticamente, evitando o uso de include ou require.


- ## index.php
  Instancia e Executa o framework.


- ## .htaccess
  Contem regra de URL amigável
