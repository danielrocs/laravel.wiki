## Iniciando um projeto em Laravel

**1 - Execute o comando**

`$ composer create-project --prefer-dist laravel/laravel nome_projeto`

**2 - Configurar o Baco de Dados arquivo .env**

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=onewinner
DB_USERNAME=root
DB_PASSWORD=
```

**3 - Ative o sistema de login do laravel**

`$ php artisan make:auth`

**4 - Crie as tabelas**

`$ php artisan migrate`

