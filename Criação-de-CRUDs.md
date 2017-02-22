# Roteiro para criar um CRUD

## Criar links para acesso ao CRUD

Em alguma view já existente, por exemplo, na **home.blade.php**, criar o link para a seção do CRUD.

## Views

### Criar pasta para as Views:

**resources/views/conceito**

### Criar views de crud:

**resources/views/conceito/edit.blade.php**

View responsável por:
- Criar um novo conceito (Modo "create")
- Visualizar (somente-leitura) um conceito existente (Modo "show")
- Editar um conceito existente (Modo "edit")

**resources/views/conceito/list.blade.php**

View responsável por listar os conceitos
Para cada conceito, conter ações de "Visualizar", "Editar" e "Excluir"

### Criar Model, Migration e Seeds

Executar comando (scaffold da Model e do script de Migration):

    php artisan make:model Conceito --migration

Implementar Scripts up e down de Migration

Implementar os atributos fillable na Model

Executar comando (scaffold do Seeder):

    php artisan make:seeder ConceitosTableSeeder

Implementar TableSeeder criado

Fazer chamada do seeder criado no arquivo **DatabaseSeeder**

Executar a migração com o Seed:

    php artisan migrate --seed

**Obs.0:** Caso queira rodar os comandos separadamente (primeiro o migrate, depois o seed):

    php artisan migrate
    php artisan db:seed

**Obs.1:** Caso seja necessário desfazer a migração:

    php artisan migrate:rollback

**Obs.2:** Caso seja necessário apagar o banco de dados e recriá-lo:

    php artisan migrate:reset

## Criar controller:

Executar comando (O comando abaixo já cria as rotas automaticamente no arquivo de rotas):

    php artisan make:controller <ConceitoController> --resource

Implementar ações padrões:

* index
* create
* store
* show
* edit
* update
* destroy

Adicionar rotas do tipo Resources no arquivo de rotas (routes/web.php). Exemplo:

    Route::resource('units', 'UnitController');

Implementar ações adicionais:

vincular no arquivo de rotas, a rota com a ação. Obs.: Ações adicionais devem ficar acima do comando `Route::resource`. Por exemplo:

    Route::post('units/search', 'UnitController@search');
    Route::resource('units', 'UnitController');

Implementar validação:

    validator(array $data)
