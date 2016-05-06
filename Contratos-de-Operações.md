# Introdução

Esse documento especifica o diagrama de sequência do sistema. O uso deste diagrama implica também na especificação dos contratos de operação que seguirão logo após a figura do Diagrama de Sequência do Sistema. 

As operações especificadas neste diagrama ocorrem para com o Ator **Cidadão** e o Sistema InspecOrg representado como um sistema **caixa-preta**. 

# Diagramas de Sequência

## Manter Usuário

<center>[[images/artifacts/dia_seq_sis_manter_usuario.png]]</center>

### Realizar Cadastro

|-----------|------------|
|Operação   | criarNovoUsuario(nome: str, CPF: Integer, username: str, email: str, senha: password) <br> RN - XX (Referente a criação de usuários)|
|Referência Cruzada | Caso de Uso: Manter Usuário |
|Pré-Condições | Não possui |
|Pós-Condições | Informações validadas de acordo com a RN-XX <br> Criada uma instância de Usuário <br> Nome, CPF, Username, Email e Senha são associados a instância do Usuário <br> Usuário salvo no Bando de Dados.|
|

<center>[[images/artifacts/dia_seq_sis_criar_usuario.png]]</center>

### Alterar Perfil

<center>[[images/artifacts/dia_seq_sis_alterar_usuario.png]]</center>

### Excluir Perfil

<center>[[images/artifacts/dia_seq_sis_manter_usuario.png]]</center>