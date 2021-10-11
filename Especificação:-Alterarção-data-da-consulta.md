### Especificação do processo de alteração de data da consulta.
Nome: Marcella Costa <br>RA: 22.119.023-4
***


|           | Alterar data de consulta |
|:-----------|--------------------------|
|Caso de uso| Consultar agenda|
|Sumário| Tutor usa o sistema para consultar agendamentos e fazer alteração da consulta.|
|Atores | Primário: Tutor<br>Secundário: Clínica|
|Pré-condições| Tutor deve possuir pelo menos uma consulta agendada.|
|Pós-condições| Alterações da consulta são salvas.<br>Tutor e Clínica são notificados.|

Fluxo principal

|  Ações do Ator  | Ações do sistema |
|-----------------|------------------|
|1- Tutor solicita acesso a lista de agendamento.|2- Sistema exibe a lista de agendamento.|
|3- Tutor solicita mais detalhes do agendamento.|4- Sistema exibe detalhes do agendamento.|
|5- Tutor solicita alteração na data do agendamento.|6- Sistema exibe datas e horários disponíveis.|
|7- Tutor seleciona data e horário desejado.| 8- Sistema exibe multa a ser paga.|
|9- Tutor realiza o pagamento da multa. |10-Sistema confirma a data.<br>11- Sistema salva as alterações feitas.<br> 12- Sistema notifica a clínica da alteração.<br>13- Sistema notifica o tutor que a alteração foi concluída.|

Fluxo alternativo
|  Ações do Ator  | Ações do sistema |
|-----------------|------------------|
|7- Tutor seleciona data e horário desejado.|8- Sistema confirma a data.<br>9- Sistema salva as alterações feitas.<br>10- Sistema notifica a clínica da alteração.<br>11- Sistema notifica o tutor que a alteração foi concluída.
