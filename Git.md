
## Consultar configurações
    git config -l

## Configurar proxy
    git config http.proxy http://proxy

Para encontrar o endereço e porta de seu servidor proxy, consulte a configuração de um navegador Web ou contacte a administração de sua rede. 

No Chrome: abrir o endereço: chrome://settings/.

No Firefox: Opções, Rede, Configurar Conexão, Configuração manual de proxy


http://superuser.com/questions/346372/how-do-i-know-what-proxy-server-im-using

## Configurar usuário
    git config --global user.name "Dilma Roussef"
    git config --global user.email dilma@outlook.com

## Configurar credenciais

    git config credential.helper store

http://git-scm.com/docs/git-credential-store