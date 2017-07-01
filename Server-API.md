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
| /api/token | Retorna o token necessário para utilizar todas as outras funções da API | POST com dados do usuário (nome e senha) | matricula,senha,expira |
| /api/saveLocalData | Retorna matriz com matrícula, senha e link para imagem do perfil | GET | - |
| /api/userImage/$id | Retorna imagem do usuário | GET | Trocar {id} pela matrícula do usuário |

# Informações do restaurante
| Caminho | Descrição | Como usar |
| --- | --- | --- |
| /api/getCardapioDia | Retorna o cardápio do dia | GET |
| /api/numeroUsuariosNoRestaurante | Retorna o número de usuários no restaurante | GET |

# Funções de compra de passes e histórico
| Caminho | Descrição | Como usar | Dados |
| --- | --- | --- | --- |
| /api/addPassesUsuarioSmartphone/{passes} | Adiciona uma determinada quantidade de passes em um smartphone | GET | Trocar {passes} pelo número de passes desejados |
| /api/addPassesUsuario/{passes} | Adiciona uma determinada quantidade de passes em uma carteirinha | GET | Trocar {passes} pelo número de passes desejados | 
| /api/getHistoricoUsuarioSmartphone | Retorna o histórico de compras do usuário | GET | - | 

# Acesso do hardware
| Caminho | Descrição | Como usar | Dados |
| --- | --- | --- | --- |
| /api/setNumeroUsuariosRestaurante/{num} | Atualiza o número de usuários no restaurante | GET | Trocar {num} pelo número de usuários |
| /api/getCreditosCarteirinha/{num} | Verifica se a carteirinha já está cadastrada e se tem alguma recarga pendente | GET | Trocar {num} pelo código da cairteirinha |
| /api/confirmaRecarga/{num} | Confirma para o sistema que a carteirinha já foi recarregada | GET | Trocar {num} pelo código da cairteirinha |