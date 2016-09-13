# Introdução

O ambiente de desenvolvimento do SINBA é baseado nas ferramentas do Laravel. Assim, a preparação do ambiente consiste em instalar os componentes necessários para se desenvolver com PHP, Laravel.

Este tutorial se limita à instalação dos componentes do SINBA e dos softwares necessários para executá-lo em um ambiente controlado para desenvolvimento. O editor utilizado pelo desenvolvedor (ou a IDE), está fora do escopo tutorial. Como algumas alternativas, pode-se mencionar: *phpStorm*, *Netbeans* e *SublimeText*.

A seguir são apresentadas duas alternativas para configuração do ambiente de desenvolvimento. A primeira é baseada na configuração de uma máquina virtual, e a segunda é baseada na instalação de todos os pacotes na máquina real do desenvolvedor.

# Alternativa 1: Configurar Máquina Virtual Homestead

Homestead é uma máquina virtual pré-configurada com todas as ferramentas já instaladas que a equipe do Laravel disponibilizou para os desenvolvedores.

Para configurar a máquina virtual Homestead, basta seguir as instruções contidas na documentação do Laravel: https://laravel.com/docs/5.3/homestead

# Alternativa 2: Rodar Servidor de Desenvolvimento do _Artisan_ Localmente

## Pré-requisitos

Todos os pacotes e dependências necessários para rodar tanto o ambiente de desenvolvimento quanto o software em produção são instalados por meio do gerenciador de pacotes **Composer**. Portanto, antes de executar o roteiro abaixo, apenas os seguintes pacotes devem estar instalados no computador:

* PHP 5.6 ou superior
* Composer 1.1 ou superior

## Roteiro para Instalação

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