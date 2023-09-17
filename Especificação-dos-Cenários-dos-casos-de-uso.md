Nome: Agendamento de consulta.

Identificador: CSU01.

Importância: Risco alto e prioridade alta.

Sumário: O objetivo do paciente é agendar uma consulta com o médico.

Ator primário: Paciente

Atores secundários: Médico

Precondições: N/A

Fluxo principal:
1 - Paciente acessa o sistema, realiza o login no sistema,  seleciona o dia desejado para consulta, analisa os horários disponíveis e realiza o agendamento com o Médico. 

Fluxos alternativos: 
1- Paciente acessa o sistema, realiza o login no sistema, seleciona o dia da consulta, analisa os horários disponíveis, não encontra um horário desejado, seleciona outro dia, analisa os horários disponíveis e realiza o agendamento com o médico.


Fluxos de execução: 
1- Paciente acessa o sistema, tenta fazer login no sistema, porém não tem cadastro no sistema, então é direcionado a uma aba de cadastro, volta a tela inicial de login, analisa os horários disponíveis e realiza o agendamento com o Médico.  

Pós-condições: Mensagem de saída com status sobre a tentativa de agendamento.
1- Agendamento realizado com sucesso;
2- Problema ao realizar o agendamento, tente novamente mais tarde.

Regras do negócio: 
Para realizar um agendamento o paciente deve ter um cadastro válido no sistema, com informações chaves: nome, CPF e contato;
Um médico não pode ter dois agendamentos ao mesmo tempo.
Histórico: 
históricos de interações realizadas pelo paciente;
históricos de interações realizadas pelo médico;

Notas de implementação: N/A
