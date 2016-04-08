O escopo do documento limita-se a identificar, agrupar e descrever detalhadamente cada regra de negócio que o sistema InspecOrg deve seguir. As regras de negócio identificadas neste documento baseiam-se em levantamento das necessidades junto a equipe de desenvolvimento e observação do problema exposto pelo Ministério da Justiça.


**Observações**
 - Novas regras devem ser adicionadas no final da lista.
 - As Regras de Negócio devem referenciar os casos de uso que a utilizam
 - Regras de Negócio excluídas devem ser indicadas com a palavra **EXCLUÍDO** ao final da regra.
 - **Este documento pode ser atualizado em caso de manutenções evolutivas ou corretivas que afetem as características do sistema.**


|ID|Regra de Negócio|Descrição|Caso de Uso relacionado| 
|:---:|:---|:----|:---|
|RNG01|Abaixo-Assinado|Caso já exista um abaixo-assinado criado para determinada Inspeção não devem ser criados novos. No caso de usuários que desejarem criar novos abaixo-assinados devem ser alocados para listas já existentes|
|RNG02|Notificações push|Devem ser limitadas as notificações sobre Inspeções que o usuário pode receber em seu dispositivo.|
|RNG03|Endereço de Email|Emails devem ser verificados se o texto possui a estrutura mínima: **texto-pre@texto-pós.texto**|
|RNG04|Número de Cpf|Cpfs Devem ser validados de acordo com o algorítimo da Receita Federal
|RNG05|Nome de Usuário| Não devem ser aceitos nomes de usuários que já existem| 
|RNG06|Informações dos usuários| Não devem ficar visíveis as informações de outros usuários na listagem do abaixo-assinado| 





 
 