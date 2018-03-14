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

    

    git pull upstream master


    git push origin

    

    # Com dados atualizados voce pode desenvolver a solucao

    

    git checkout -b <nome_da_correcao>

    

    # Ex.: git checkout -b fix-button-bar

    

    # Depois que estiver tudo ok pronto para subir

    # atualize o fork faça o merge se precisar e

    # adicione os arquivos

    

    

    git add <arquivos>

    

    git commit -m "Mensagem"

    

    Agora vamos enviar para o remoto

    

    git push


    Dentro do git lab ele permite voce fazer o merge lá dentro só ir em frente