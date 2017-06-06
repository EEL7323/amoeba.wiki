Descrição dos links da API de uso do sistema

# Páginas de acesso por navegador
| Caminho | Descrição |
| --- | --- | 
| / | Raíz do website (mostra tela de login de usuário) |
| /usuario | Mostra página de usuário |
| /funcionario | Mostra página de funcionário |

# Funções necessárias ao login
| Caminho | Descrição | Como usar | Dados |
| --- | --- | --- | --- |
| /api/token | Retorna o token necessário para utilizar todas as outras funções da API | POST com dados do usuário (nome e senha) | matricula,senha,expira (Obs.1) |
| /api/saveLocalData | Retorna matriz com matrícula, senha e link para imagem do perfil | GET | - |
| /api/userImage/$id | Retorna imagem do usuário | GET | Trocar $id pela matrícula do usuário |

# Informações do usuário
| Caminho | Descrição | Como usar |
| --- | --- | --- |
| /api/token | Retorna o token necessário para utilizar todas as outras funções da API | POST com dados do usuário (nome e senha) | matricula,senha,expira (Obs.1) |