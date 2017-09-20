# Roteiro para criar uma Feature de E-mail

## View

Criar a view do e-mail na pasta `/resources/views/emails`.
Por exemplo:

    /resources/views/emails/users/registered.blade.php

## Mailable

### Criar Classe Mailable:

* Executar comando `artisan` para criar estrutura da classe.

```
    php artisan make:mail UserRegistered
```

Esse comando cria a classe em: `/app/Mail/UserRegistered.php`

* Criar atributos públicos para os dados necessários para a view da blade (no arquivo recém criado).

```
    // Exemplo:
    public $user;
```

* Instanciar dados no construtor

```
    /**
     * Create a new message instance.
     *
     * @return void
     */
    public function __construct(User $user)
    {
        $this->user = $user;
    }
```

* Implementar método Build

```
    /**
     * Build the message.
     *
     * @return $this
     */
    public function build()
    {
        return $this->subject('[SINBA] Solicitação de Cadastro')
            ->view('emails.users.registered');
    }
```

### Criar Rota de Teste

Para verificar a view de e-mail durante o desenvolvimento, não há necessidade de mandar e-mails. Basta criar uma rota (passando pelo middleware `dev`) que retorna um objeto da classe Mailable sendo implementada:

```
// criar rota dentro do middleware dev
// para que a mesma apenas fique disponível
// em ambientes de desenvolvimento
//Route::group(['middleware' => 'dev'], function (){
//...

    Route::get('/mailable/registered', function () {
        $user = App\User::find(Auth::id() ?? 1);
        return new App\Mail\UserRegistered($user);
    });

//...
//});
```

## Usar `Mail::to` Facade para enviar o e-mail

```
    Mail::to($recipients)->send(new UserRegistered($newUser));
```

**Mail::to** aceita como parâmetro um `User` ou uma coleção de `User`'s.

* **Testar Usando o Mailtrap**:
  * antes de colocar em produção, faça testes utilizando o Mailtrap e realize tratamentos de erro necessários.