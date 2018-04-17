# #########################################
# # Processo de contribuição do projeto  ##
# #########################################

# Conta GitLab:

    # Criar um conta no gitlab - https://gitlab.com

    # Logado no Gitlab voce entra no projeto e
    # faz um fork - https://gitlab.com/noosfero/noosfero

    # A partir desse momento você irá fazer um clone do
    # repositório

    git clone https://gitlab.com/<seu_usuario>/noosfero.git

    # Projeto clonado, configurar seu usuario e senha gitlab
    git config user.email "<usuario-gitlab>@<provedor-email>"
    git config user.name "<Nome>"

# Atualizar fork:

    # Esse comando vai incluir o repositorio official do noosfero 
    #e vai atualizar seu fork

    git remote add upstream https://gitlab.com/noosfero/noosfero.git
    git fetch upstream

    # Vai pegar o que tiver no repositorio oficial e jogar na sua master

    git pull upstream master

    # Vai jogar no seu gitlab o seu repositorio atualizado com o oficial

    git push origin

# Desenvolvimento da solução:   

    # Com dados atualizados voce pode desenvolver a solucao    
    # Comando abaixo cria uma branch com o nome que voce vai dar para a solução

    git checkout -b <nome_da_correcao>
    # Ex.: git checkout -b fix-button-bar

    # Depois de desenvolvido e vai estar pronto para subir
    # adicione os arquivos na branch de solução

    git add <arquivos>

    # Atualize o fork, faça o merge/rebase e finalize
    # as modificações informando o que foi alterado    

    git commit -m "Mensagem"

    # Agora vamos enviar para o seu repositorio do gitlab

    git push origin <branch-da-correcao>

    # Dentro do git lab ele permite voce fazer o merge request lá 
    # dentro da ferramenta só ir em frente e esperar tudo dar tudo ok. ;)

    # Ao invés de mandar diretamente para o master, é interessante fazer um merge! Entao:
      # Faça o git clone na sua maquina do repositório oficial;
      # Crie um fork desse repositório na sua conta;
      # Crie um novo remote com o endereço do repositório que foi feito o fork: 
  
      git remote add "nome" "link do repositorio"
      # Ex: git remote add meurepositorio https://gitlab.com/noosfero/noosfero.git

      # Faça o push para para o remote criado.
      # Vá a sua pagina e faça o merge!

# Resolvendo problema do locahost noosfero:   

    # Dentro do seu container digite:
    rails console

    # No rails console sete o ip do seu container como default:
    Environment.default.domains << Domain.new(:name => 'ip do container')