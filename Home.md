# Sistema PDCast
Sistema desenvolvido para distribuição de arquivos de áudio criados na Escola Técnica Estadual Porto Digital.

## Perfis de Usuários
Observar os perfis e permissões existentes
*  Administrador
*  Editor
*  Usuário

## Funcionalidades
| Nome | Menu | Perfis|
| ------|-----|-----|
| Login (*keycloak*) |  | Todos |
|  | Início | Todos |
| [Liberar](Liberar) | Liberar | Administrador | 
| [Delegar](Delegar) | Delegar | Administrador|
| [Marcar](Marcar) | Marcar | Todos | 
| [Sincronizar](Sincronizar) | Sincronizar | Administrador | 
| [Relatórios](Relatórios)| Relatórios | Administrador | 
| [Parâmetros](Parametros) | Parâmetros | Administrador| 
|  | Ajuda > Release notes | Todos | 
|  | Ajuda > Manual | Todos | 
| Sair (*keycloak*) | Sair | Todos |

## Projeto
* [Protótipo](https://marvelapp.com/663jge0/screen/63187605)
* [Plano de Gerência de Configuração e Manutenção](PlanoGerenciaConfiguracao)  
* [Modelos](MER)  

## GitHub config
###…or create a new repository on the command line
* echo "# podcast" >> README.md
* git init
* git add README.md
* git commit -m "first commit"
* git remote add origin https://github.com/etepdcast/podcast.git
* git push -u origin master
###…or push an existing repository from the command line
* git remote add origin https://github.com/etepdcast/podcast.git
* git push -u origin master
