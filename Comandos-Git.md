# #########################################
# # Processo de contribuição do projeto  ##
# #########################################

# Conta GitLab

    # Criar um repositorio no gitlab - https://gitlab.com


    Lá dentro do Gitlab logado voce entra no projeto - https://gitlab.com/noosfero/noosfero


    A partir desse momento você irá clonar o repositório


    git clone https://gitlab.com/<seu_usuario>/noosfero


    git config user.email "<usuario-git>@<provedor-email>"

    git config user.name "<Nome>"


    # Esse comando vai incluir o repositorio official do noosfero e vai atualizar seu fork

    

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