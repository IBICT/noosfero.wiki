            
# ######################
# # Comandos Noosfero ##
# ######################


# Comandos que iniciam o servidor:

    # Opcao default de iniciar servidor do proprio rails

    rails s
    rails server

    # Melhor opcao para iniciar o server nele tambem limpa 
    # caches internos (Consome mais memória RAM)

    ./script/development


    # Por padrão o servidor roda na porta 3000
    # Se estiver utilizando uma máquina virtual verifique o ip da máquina
    # e verifique se voce está na mesma rede para acessar no browser

    http://localhost:3000/
    http://<ip-da-maquina-virtual>:3000/

# Alterar um tema:
    
    # Incluir tema do juventude

    cd ./public/designs/themes/
    git clone https://gitlab.com/noosfero-themes/juventude.git


    # Script para alterar um tema, possui algumas falhas

    ./script/change-theme

    # Usado com o console do rails, mais confiavel que o change-theme
    
    rails console
    e = Environment.default
    e.theme = "juventude"
    e.save
    exit

    # Voltar ao tema padrão (repetir passos acima)

    e.theme = "default"

# Tema do angular

    # Baixar o tema
    git clone https://gitlab.com/noosfero-themes/angular-theme.git

    # Instalar nodejs
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt-get install -y nodejs

    # Instalar npm
    sudo apt install npm ( caso não tenha o npm )
    npm install ( para instalar as dependências )

    # Gerar arquivos do tema ( deve estar dentro da pasta 'angular-theme' )
    npm run build
    npm run build-all

    # Copiar o tema gerado( angular-participa-consulta )  
    # na pasta 'angular-theme/dist' para o public/design/themes

    # Mudar o tema usando o Environment
    e.theme = 'angular-participa-consulta'

# Plugins:

    # Listar plugins e verificar se está habilitado

    ./script/noosfero-plugins status

    # Habilitar plugin

    cd ./plugins/<nome_plugin>/
    bundle install
    cd -
    ./script/noosfero-plugins enable <nome_plugin>
    

    # Habilitar no portal (tem que regarregar no servidor)

    http://localhost:3000/admin/plugins
    
# Criar Tabelas banco:
    # 
    ./script/sample-data

    # Comando para popular o banco pela
    # primeira vez atraves do arquivo database.yml

    rake db:schema:load

    # Comando utilizado para popular tabelas do banco e migrar novas tabelas
    
    rake db:migrate

# Testes

    # Testa todos os testes funcionais e unitario de todos os plugins e geral do Noosfero
    rake test:all

    # Testa todos os testes funcionais e unitario de um determinado plugin do Noosfero
    rake test:noosfero_plugins:nomePlugin
    # EX: rake test:noosfero_plugins:custom_forms

    # Testa um determinado tipo (units/functionals/integration) de plugin de um determinado plugin do Noosfero
    rake test:noosfero_plugins:nomePlugin:tipo
    # EX: rake test:noosfero_plugins:custom_forms:units


# Deletar blocos inseridos
    $ rails console
    > class.destory_all
       EX: CustomFormsPlugin::SurveyBlock.destroy_all

# Resolvendo problema do locahost noosfero:   

    # Dentro do seu container digite:
    rails console

    # No rails console sete o ip do seu container como default:
    Environment.default.domains << Domain.new(:name => 'ip do container')