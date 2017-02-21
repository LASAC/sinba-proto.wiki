# Roteiro para Configuração do Servidor

## Configurar Diretório de Armazenamento de Arquivos

* Instalar dependências necessárias para uso da bilioteca `laravel-excel`

Executar o comando:

    sudo apt-get install php-zip php-xml php-gd

* Tornar pública a pasta de armazenamento de arquivos público (fotos, avatar, etc.)

Executar o comando:

    php artisan storage:link

