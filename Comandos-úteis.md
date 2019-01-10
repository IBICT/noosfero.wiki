## Comandos que são utilizados para iniciar o servidor

A opção padrão de iniciar servidor do próprio rails:

  * rails s
  * rails server

  >É possivel adicionar o argumentos, consulte https://guides.rubyonrails.org/command_line.html

A opção mais indicada para iniciar o servidor e que também limpa caches internos (Faz mais uso da memória RAM)

  * ./script/development

>Por padrão o servidor do Noosfero roda na porta 3000. Em caso de uso de máquina virtual, verifique o ip da mesma e como também se voce está na mesma rede da para acessar a aplicação no browser.

Endereço padrões para acesso a aplicação:

  * http://localhost:3000/
  * http://ip-da-maquina-virtual:3000/

## Alterar um tema

Incluir tema do juventude

  * cd ./public/designs/themes/
  * git clone https://gitlab.com/noosfero-themes/juventude.git


Script para alterar um tema, possui algumas "falhas"

  * ./script/change-theme

Utilizar o console do rails é mais confiavel que o script change-theme:

  * rails console
  * e = Environment.default
  * e.theme = "juventude"
  * e.save
  * exit

Para voltar ao tema padrão

  * rails console
  * e = Environment.default
  * e.theme = "default"

## Tema do angular

Baixar o tema
  * git clone https://gitlab.com/noosfero-themes/angular-theme.git

Instalar nodejs
  * curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
  * sudo apt-get install -y nodejs

Instalar npm
  * sudo apt install npm ( caso não tenha o npm )
  * npm install ( para instalar as dependências )

Gerar arquivos do tema ( deve estar dentro da pasta 'angular-theme' )
  * npm run build
  * npm run build-all

>Copiar o tema gerado( angular-participa-consulta )  na pasta 'angular-theme/dist' para o public/design/themes

Mudar o tema usando o Environment
  * e.theme = 'angular-participa-consulta'

## Plugins

Listar plugins e verificar quais estão habilitados

  * ./script/noosfero-plugins status

Habilitar plugin ( Necessita recarregar o servidor )

  * cd ./plugins/<nome_plugin>/
  * bundle install
  * cd -
  * ./script/noosfero-plugins enable <nome_plugin>


Habilitar no portal

  * http://localhost:3000/admin/plugins

## Criar Tabelas banco

  * ./script/sample-data

Comando para popular o banco pela primeira vez atraves das configurações do arquivo database.yml

  * rake db:schema:load

Comando utilizado para popular tabelas do banco e migrar novas tabelas gerados por plugins

  * rake db:migrate

## Testes

Testa todos os testes funcionais e unitario de todos os plugins e geral do Noosfero
  * rake test:all

Testa todos os testes funcionais e unitario de um determinado plugin do Noosfero
  * rake test:noosfero_plugins:nomePlugin
  >EX: rake test:noosfero_plugins:custom_forms

Testa um determinado tipo (units/functionals/integration) de plugin de um determinado plugin do Noosfero
  * rake test:noosfero_plugins:nomePlugin:tipo
  >EX: rake test:noosfero_plugins:custom_forms:units


## Deletar blocos inseridos
  * rails console
  * class.destroy_all
  >EX: CustomFormsPlugin::SurveyBlock.destroy_all

## Resolvendo problema do locahost noosfero   

  >Há casos de links internos de comunidade estarem com ip diferente da aplicação como alguns links internos.
  
Dentro do seu container digite:
  * rails console

No rails console sete o ip do seu container como default:
  * Environment.default.domains << Domain.new(:name => 'ip do container')
