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

## Usar `Mail::to` Facade para enviar o e-mail

```
    Mail::to($recipients)->send(new UserRegistered($newUser));
```

**Mail::to** aceita como parâmetro um `User` ou uma coleção de `User`'s.