### Banco de Dados

As tabelas da base de dados da API são criadas através de migrations e populadas pelas seeds, os comandos a seguir são responsáveis por isso.

**OBS**: Crie uma base de dados no seu banco de dados, com o nome bs2.

No diretório app, localize o arquivo .env.example e renomeio para .evn. 
Neste arquivo serão realizadas as configurações para conexão com banco de dados, garanta que o arquivo tenha as mesmas configurações do seu banco de dados.

**OBS**: caso seu banco esteja configurado com senha informe a senha

DB_CONNECTION=mysql <br>
DB_HOST=127.0.0.1 <br>
DB_PORT=3306 <br>
DB_DATABASE=bs2 <br>
DB_USERNAME=root <br>
DB_PASSWORD=_SUA_SENHA_ <br>

Abra no terminal em /BS2-API/api. <p>

Para executar as migrations, execute o comando:

`php artisan migrate` 

O resultado será a criação das tabelas:
* cliente
* endereco
* migrations
* password_resets
* users

Para realizar o dump do arquivo autoload, execute o comando:

`composer dump-autoload`

Para executar as seeds, execute o comando:

`php artisan db:seed`

Para inicializar o servidor php, execute o comando:

`php artisan serve`

Com isso a API está instalada.