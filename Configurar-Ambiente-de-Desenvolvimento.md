# Introdução

O ambiente de desenvolvimento do SINBA é baseado nas ferramentas do Laravel. Assim, a preparação do ambiente consiste em instalar os componentes necessários para se desenvolver com PHP, Laravel.

Este tutorial se limita à instalação dos componentes do SINBA e dos softwares necessários para executá-lo em um ambiente controlado para desenvolvimento. O editor utilizado pelo desenvolvedor (ou a IDE), está fora do escopo tutorial. Como algumas alternativas, pode-se mencionar: *VSCode*, *phpStorm*, *Netbeans* e *SublimeText*.

A seguir são apresentadas duas alternativas para configuração do ambiente de desenvolvimento. A primeira é baseada na configuração de uma máquina virtual, e a segunda é baseada na instalação de todos os pacotes na máquina real do desenvolvedor.

# Alternativa 1: Configurar Máquina Virtual Homestead

## Passo 1: Preparar Máquina Virtual

Homestead é uma máquina virtual pré-configurada com todas as ferramentas já instaladas que a equipe do Laravel disponibilizou para os desenvolvedores.

Para configurar a máquina virtual Homestead, basta seguir as instruções contidas na documentação do Laravel: https://laravel.com/docs/5.5/homestead

## Passo 2: Configurar Aplicação SINBA

Garantir que a versão do `php-cli` seja a homologada para o sistema. A seguir o roteiro de como foi fazer o php-cli da box do laravel apontar para o `php7.1`:

```
php --version
# Caso a versão for a versão homologada, pode parar por aqui.
which php
ls -l /usr/bin/php
ls -l /etc/alternatives/php
ls -l /usr/bin/php*
sudo rm /etc/alternatives/php
sudo ln --help
ln -s /usr/bin/php7.1 /etc/alternatives/php
sudo ln -s /usr/bin/php7.1 /etc/alternatives/php
php --version
```

Instalar dependências do pacote `laravel-excel`
- Detalhes em: [[Configuração do Servidor]]

Entrar na pasta do repositório:

	cd SINBA/project/sinba

Criar arquivo de variáveis de ambiente (.env), com base no exemplo:

	cp .env.development .env

Instalar dependências do Projeto:

	composer install

Criar chave única para aplicação:

	php artisan key:generate

Preparar o banco de dados: não é necessário configurar o banco de dados pois o arquivo `.env.development` já vem com as configurações da Homestead.

Executar migração:

	php artisan migrate --seed

## Passo 3: Executar Aplicação

A execução da aplicação consiste apenas em ligar a máquina virtual:

	cd ~/Homestead
	vagrant up

Caso seja necessário mudar configurações dentro da máquina virtual, basta acessá-la via ssh:

	cd ~/Homestead
	vagrant ssh

Ao fim do desenvolvimento, para desligar a máquina virtual:

	cd ~/Homestead
	vagrant halt

Caso seja necessário re-configurar a máquina, basta destruí-la e subi-la novamente:

	cd ~/Homestead
        vagrant destroy
	vagrant up

# Alternativa 2: Rodar Servidor de Desenvolvimento do _Artisan_ Localmente

## Pré-requisitos

Todos os pacotes e dependências necessários para rodar tanto o ambiente de desenvolvimento quanto o software em produção são instalados por meio do gerenciador de pacotes **Composer**. Portanto, antes de executar o roteiro abaixo, apenas os seguintes pacotes devem estar instalados no computador:

* PHP 7.1
* Composer
* Dependências do pacote `laravel-excel` (Detalhes em: [[Configuração do Servidor]])

## Roteiro para Instalação

Clonar o repositório:

	git clone git@github.com:LASAC/SINBA.git

Entrar na pasta do repositório:

	cd SINBA/project/sinba

Criar arquivo de variáveis de ambiente (.env), com base no exemplo:

	cp .env.development .env

Instalar dependências do Projeto:

	composer install

Criar chave única para aplicação:

	php artisan key:generate

Preparar o banco de dados:

	# configurar .env com informações de bd...
	# criar o bd
	# e.g.: para SQLite, basta mudar DB_CONNECTION para `sqlite`

Executar migração:

	php artisan migrate

**Nota**: Para SQLite, caso o comando acima resulte em um erro dizendo que o banco de dados não existe. O seguinte comando resolverá o problema:

	touch database/database.sqlite

Rodar servidor de desenvolvimento:

	# rodar o servidor (artisan, padrão porta 8000):
	php artisan serve