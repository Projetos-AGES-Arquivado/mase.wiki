# Controle de telas

| Nome                                     | Front | Back | Integração | Prioridade | Responsáveis | Observação  |
| ---------------------------------------- | ----- | ---- | ---------- | ---------- | ------------ | ----------- | 
| Login                                    |  OK   |  OK  |     OK     |    1       |              |             |
| Cadastro de Não Voluntário               |  OK   |  OK  |     OK     |    2       |              |             |
| Cadastro de Voluntário                   |  NOK  |  OK  |     OK     |    3       | Lucas e Vinícius | Quebrou quando foi feito o merge |
| Mapa                                     |  NOK  |  OK  |     NOK    |    4       | Gabriel e Rafael | Falta fazer o merge do front e falta chamar o back |
| Menu Principal                           |  NOK  |  OK  |     OK     |    6       | Lucas e Guedes | Falta filtrar os itens de acordo com o perfil |
| Dados do Perfil                          |  OK   |  NOK |     NOK    |   14       | Marco e Jamil e Guedes |             |
| Envio de Notificação de Desastre         |  OK   |  OK  |     NOK    |    9       | Gabriel e Rafael |             |
| Recebimento de Notificação de Desastre   |  NOK  |  OK  |     NOK    |   11       | Gabriel e Rafael |             |
| Cadastro de Área de Risco                |  OK   |  OK  |     NOK    |    5       | Gabriel e Rafael | Falta fazer o merge do front e falta chamar o back |
| Cadastro de Plano de Ação                |  OK   |  OK  |     NOK    |    8       | Wagner e Vini |             |
| Disparo de Plano de Ação                 |  OK   |  OK  |     NOK    |    9       | Wagner e Rafael |             |
| Recebimento de Notificação de Voluntário |  NOK  |  OK  |     NOK    |    7       | Gabriel e Rafael |             |
| Cadastro de Defesa Civil                 |  OK   |  OK  |     NOK    |   12       | Marco e Jamil e Guedes |             |
| Cadastro de Funcionário de Defesa Civil  |  OK   |  OK  |     NOK    |   13       | Wagner e Vini |             |
| Logout                                   |  OK   |  OK  |     NOK    |   15       | Lucas e Guedes |             |

# Tela "Login"

Quem? Todos

- E-Mail
- Senha
- Botão "Entrar"
- Botão "Cadastrar"

# Tela "Cadastro de Não Voluntário"

Quem? Todos

- Nome
- Sobrenome
- Profissão
- Número do Conselho Profissional (opcional)
- Telefone
- CPF
- E-Mail
- Senha
- Botão "Confirmar"
- Botão "Cancelar"

# Tela "Cadastro de Voluntário"

Quem? Todos

- ...
- Botão "Confirmar"
- Botão "Cancelar"

# Tela "Mapa e Menu Principal"

Quem? Todos

- Mapa exibindo:
  - Localização do usuário
  - Áreas de risco nas proximidades
- Menu:
  - Dados do perfil (Quem? Todos)
  - Notificar Desastre (Quem? Todos)
  - Disparar Plano de Ação (Quem? Funcionário da DC, Coordenador da DC)
  	- Desastre com plano de ação cadastrado
  	- Desastre sem plano de ação cadastrado
  - Cadastrar Defesa Civil (Quem? Administrador)
  - Cadastrar Funcionário de Defesa Civil (Quem? Coordenador de DC)
  - Cadastrar Área de Risco (Quem? Funcionário da DC, Coordenador da DC)

# Tela "Dados do Perfil"

Quem? Todos

- Foto
- Nome
- Sobrenome
- Profissão
- Número do Conselho Profissional (opcional)
- Telefone
- CPF
- Botão "Confirmar"
- Botão "Cancelar"

# Tela "Envio de Notificação de Desastre"

Quem? Não Voluntário, Voluntário, Funcionário da DC, Coordenador da DC, Administrador

- Área de Risco OU Endereço
- Tipo de desastre
- Fotos
- Mensagem
- Botão "Enviar Notificação"
- Botão "Cancelar"

# Tela "Recebimento de Notificação de Desastre"

Quem? Funcionário da DC, Coordenador da DC

- Exibir popup sobre a tela (qualquer tela)
  - Mapa com a área do desastre
  - Endereço do desastre
  - Mensagem
  - Botão "Disparar Plano"
  - Botão "Ok. Entendi"

# Tela "Disparo de Plano de Ação"

Quem? Funcionário da DC, Coordenador da DC

- Mensagem
- Botão "Disparar Plano"
- Botão "Cancelar"

# Tela "Recebimento de Notificação de Voluntário"

Quem? Voluntário

- Exibir popup sobre a tela (qualquer tela)
  - Mapa com a área do desastre
  - Endereço do desastre
  - Mensagem
  - Para Voluntários:
    - "Precisaremos da sua ajuda neste horário:
	   HH:MM
       Você pode ajudar?"
	- Botão "Sim/Não"
  - Para Não Voluntários:
	- Botão "Ok. Entendi."

# Tela "Cadastro de Defesa Civil"

Quem? Administrador - Abner

- Defesa Civil:
  - Nome
  - CNPJ
  - Endereço:
    - Rua
    - Número
    - Complemento
    - Cidade
  - Telefone
  - E-Mail
- Coordenador:
  - Nome
  - Sobrenome
  - CPF
  - Telefone Celular
  - E-Mail
  - Senha
- Botão "Confirmar"
- Botão "Cancelar"

# Tela "Cadastro de Funcionário de Defesa Civil"

Quem? Coordenador de Defesa Civil

- Defesa Civil (não editável)
- Nome
- Sobrenome
- Telefone
- CPF
- E-Mail
- Senha
- Botão "Confirmar"
- Botão "Cancelar"
