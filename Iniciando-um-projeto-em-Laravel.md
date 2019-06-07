**1 - Execute o comando**

`$ composer create-project --prefer-dist laravel/laravel nome_projeto`

**2 - Configurar o Baco de Dados arquivo .env**

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=onewinner
DB_USERNAME=root
DB_PASSWORD=password

ou troque para sqlite para testes
DB_CONNECTION=sqlite
#DB_HOST=127.0.0.1
#DB_PORT=3306
#DB_DATABASE=onewinner
#DB_USERNAME=root
#DB_PASSWORD=password
```

**3 - Ativa a view do sistema de login do laravel**

`$ php artisan make:auth`

**4 - Crie as tabelas**

`$ php artisan migrate`

Caso utilize o sqlite

`$ touch database\database.sqlite`

**5 - Adicione o pacote de tradução Laravel-lang se necessário**

`$ composer require caouecs/laravel-lang:~4.0`

Para configurar a localização configure o arquivo **config/app.php** localize 
```
'locale' => 'en'
// troque para
'locale' => 'pt-BR'
```

Para adicionar os traduções no código fonte utilize **{{trans(auth.email)}}** o auth.email se refere ao arquivo **auth.php** localizado na pasta **resources/lang/pt-BR/auth.php** com a variável email 

`'email' => 'E-mail'`

**6 - Adicione o pacote Laravel IDE Helper se necessário**

`$ composer require --dev barryvdh/laravel-ide-helper`

In Laravel, instead of adding the service provider in the config/app.php file, you can add the following code to your app/Providers/AppServiceProvider.php file, within the register() method:
```
public function register()
{
    if ($this->app->environment() !== 'production') {
        $this->app->register(\Barryvdh\LaravelIdeHelper\IdeHelperServiceProvider::class);
    }
    // ...
}
```
**7 - Adicione o pacote para autenticação Passport**

https://laravel.com/docs/5.8/passport

`composer require laravel/passport`