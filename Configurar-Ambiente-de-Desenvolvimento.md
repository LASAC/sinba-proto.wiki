# Configurar Ambiente de Desenvolvimento

## Pré-requisitos

## Alternativa 1: Configurar Máquina Virtual Homestead

Homestead é uma máquina virtual pré-configurada com todas as ferramentas já instaladas que a equipe do Laravel disponibilizou para os desenvolvedores.

Para configurar a máquina virtual Homestead, basta seguir as instruções contidas na documentação do Laravel: https://laravel.com/docs/5.3/homestead

## Alternativa 2: Rodar Servidor de Desenvolvimento do _Artisan_ Localmente

Clonar o repositório:

	git clone git@github.com:LASAC/SINBA.git

Entrar na pasta do repositório:

	cd SINBA/project/sinba

Criar arquivo de variáveis de ambiente (.env), com base no exemplo:

	cp .env.example .env

Instalar dependências do Projeto:

	composer install

Criar chave única para aplicação:

	php artisan key:generate

Preparar o banco de dados:

	# configurar .env com informações de bd...
	# criar o bd

Executar migração:
_Artisan_
	php artisan migrate

Rodar servidor de desenvolvimento:

	# rodar o servidor (artisan, padrão porta 8000):
	php artisan serve