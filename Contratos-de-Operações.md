# Introdução

Esse documento especifica o diagrama de sequência do sistema. O uso deste diagrama implica também na especificação dos contratos de operação que seguirão logo após a figura do Diagrama de Sequência do Sistema. 

As operações especificadas neste diagrama ocorrem para com o Ator **Cidadão** e o Sistema InspecOrg representado como um sistema **caixa-preta**. 

# Diagramas de Sequência

## Manter Usuário

<center>[[images/artifacts/dia_seq_sis_manter_usuario.png]]</center>

### Realizar Cadastro

|Operação   | criarNovoUsuario(nome: str, CPF: Integer, username: str, email: str, senha: password) <br> RN - 07 (Referente a criação de usuários)|
|------|------|
|Referência Cruzada | Caso de Uso: Manter Usuário |
|Pré-Condições | Não possui |
|Pós-Condições | Informações validadas de acordo com a RN-07 <br> Criada uma instância de Usuário <br> Nome, CPF, Username, Email e Senha são associados a instância do Usuário <br> Usuário salvo no Bando de Dados.|


<center>[[images/artifacts/dia_seq_sis_criar_usuario.png]]</center>

### Alterar Perfil

|Operação   | alteraPerfil(nome: str, email: str, username: str, senha: password)|
|------|------|
|Referência Cruzada | Caso de Uso: Manter Usuário |
|Pré-Condições | Ter efetivado uma conta de Usuário no sistema InspecOrg|
|Pós-Condições | A instância de usuário associada ao perfil logado é alterada de acordo com o solicitado, respeitando a RN-08.|

<center>[[images/artifacts/dia_seq_sis_alterar_usuario.png]]</center>

### Excluir Perfil

|Operação   | login(email: str, senha: password)|
|------|------|
|Referência Cruzada | Caso de Uso: Realizar Login|
|Pré-Condições | Ter efetivado uma conta de Usuário no sistema InspecOrg <br> Não estar com sessão ativa no sistema.
|
|Pós-Condições | As verificações de dados sobre o email e a senhas fornecidas são realizadas <br> O sistema verifica e o usuário está ativo <br> Sessão iniciada para o usuário fornecido|

<center>[[images/artifacts/dia_seq_sis_manter_usuario.png]]</center>
