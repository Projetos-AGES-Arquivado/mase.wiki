# GitFlow
1. À partir da master **atualizada** ([Git pull](https://git-scm.com/docs/git-pull)), [checkout](https://git-scm.com/docs/git-checkout) para uma nova brach, com a nomenclatura "nomeDoDev#numeroDaIssue" (ex: ViniKroth#23)
1. Completar a tarefa.
1. Atualizar branch a partir da master novamente, lidando com eventuais conflitos.
1. Realizar o [Pull Request](https://help.github.com/en/articles/about-pull-requests) para a branch master.
1. Colocar URL do pull request no canal [code review](https://ages-mase.slack.com/messages/CHE3Q0YS2/) do slack.

# Semântica dos commits
**Sempre** em inglës, e no imperativo, descrevendo de forma sucinta o que foi feito.
Ex: "Desenvolvi o endpoint de cadastro de usuário!!!" -> "Develop/Create user register endpoint"

### OBS: Mensagens de commits muito longas, significam commits muito extensos, trabalhem com commits pequenos e o mais frequentes o possível.