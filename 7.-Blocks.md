- Os blocos são pequenos arquivos `.phtml` que podem ser reaproveitados em views, emails, etc;
- O template do bloco está em `app/templates`;
- A lógica do bloco (opcional) está em `app/Blocks`;
- É necessário chamar o método `toHtml()` para exibir o conteúdo do bloco;

### Exemplos de Blocos

```php
<?php echo (new Block('exemplo-de-bloco'))->toHtml(); ?>
```
- Será exibido o template de: `app/templates/exemplo-de-bloco`;

--------
```php
<?= (new ExemploBlock())->toHtml(); ?>
```
- Será exibido o bloco que está em `app/Blocks/ExemploBlock.php`;