# Arquivos dentro de www:

- [app](#app)
    - [block](#block)
    - [config](#config)
    - [controller](#controller)
    - [model](#model)
    - [view](#view)
- [data](#data)
- [lib](#lib)
    - [autoload.php](#autoload)
- [public](#public)
- [index.php](#index)
- [.htaccess](#htaccess)


# Descrição de cada item:

## APP
Contém arquivos de código fonte BACK-END e FRONT-END

### Block
Contém arquivos .PHTML mas que NÃO são páginas.
Esses blocos podem ser usados dentro de views para reusabilidade de códigos PHTML que irão se repetir.

### Config
Contém arquivos .PHP de configurações básicas.

### Controller
Contém lógica BACK-END para a chamada dos Models.
Controllers são executados antes do carregamento da página, portanto neles é possível definir título das páginas, variáveis e etc.

### View
Contém páginas e sub-páginas em .PHTML.

## DATA
Diretório onde o framework armazena arquivos de upload, cache, temporários ou qualquer outro tipo de arquivo gerado automaticamente pelo framework.


## LIB
Contém arquivo autoload.php e bibliotecas de terceiros.

### Autoload
Responsável por incluir os arquivos PHP automaticamente, evitando o uso de include ou require.


## INDEX
Instancia e Executa o framework.


## HTACCESS
Contem regra de URL amigável
