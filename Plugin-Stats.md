O plugin Stats é o primeiro trecho de código da biblioteca, desde que ela nasceu anos atrás com outro nome, a usar classes em vez de apenas funções. 

Para quem não está habituado a usar classes, para invocarmos ela, usamos o seguinte trecho de código:

`$stats = new stats();`

O $stats pode ter outros nomes, como quiser chama-lo. O que vem depois de new (stats()) é que não pode ser alterado. E claro, é preciso incluir este plugin em sua bigboss.php ou em algum trecho do seu código para que tudo isso funcione.

Uma vez invocada, para começar a coletar as visitas de seu site/sistema utilize o seguinte código:

`$stats->registra();`

Este objeto irá retornar o número de visitas e de visualizações em um array. É opcional você resgatar estes dados e utiliza-los em sua página.

E em sua página de administração, utilize o seguinte código para visualizar as estatísticas:

`$stats->visualiza($_GET["reload"]);`