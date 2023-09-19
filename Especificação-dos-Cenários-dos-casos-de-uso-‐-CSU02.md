Nome: Cancelamento de consulta.

Identificador: CSU02.

Importância: Risco alto e prioridade alta.

Sumário: O objetivo do caso é o cancelamento de um agendamento.

Ator primário: Psicólogo ou Paciente.

Atores secundários: Paciente ou Psicólogo.

Precondições: N/A

Fluxo principal:
1 - O Paciente acessa o sistema, realiza o login no sistema, seleciona o agendamento existente, realiza o cancelamento da consulta.
2- O Psicólogo acessa o sistema, realiza o login no sistema, visualiza todos os agendamentos ativos, seleciona o agendamento desejado, cancela a consulta e propõe uma nova data e horário para aquela consulta. 

Fluxos alternativos: 
1- O Psicólogo acessa o sistema, realiza o login no sistema, seleciona o dia da consulta, analisa o horário que deseja cancelar, não identifica nenhuma consulta e volta para a página inicial do sistema.

Fluxos de execução: 
1- Paciente acessa o sistema, tenta fazer login no sistema, porém não tem cadastro no sistema, então é direcionado a uma aba de cadastro, volta a tela inicial de login, analisa os horários disponíveis e realiza o agendamento com o Psicólogo.  
2- O paciente acessa o sistema, realiza o login no sistema, analisa as consultas agendadas, porém não há nenhum agendamento ativo com aquele Psicólogo.

Pós-condições: Mensagem de saída com status sobre a tentativa de cancelamento:
1- Cancelamento realizado com sucesso;
2- Problema ao realizar o cancelamento, tente novamente mais tarde.

Regras do negócio: 
Para realizar um cancelamento o paciente deve ter um cadastro válido no sistema, com informações chaves: nome, CPF e contato;
Para realizar um cancelamento o paciente deve ter um agendamento ativo.

Histórico: 
históricos de interações realizadas pelo paciente;
históricos de interações realizadas pelo Psicólogo;

Notas de implementação: N/A
