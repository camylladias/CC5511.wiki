#  Diagrama de Classes de Domínio

***

[![Diagrama-de-Dominio-drawio-1.png](https://i.postimg.cc/1XN35ZQZ/Diagrama-de-Dominio-drawio-1.png)](https://postimg.cc/V0m8Dpv7)

***
## Dicionário 

### Classe Pessoa
A Classe Pessoa é a classe-mãe abstrata de todos os atores do sistema: tutores e clínica veterinária

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  nome |  Nome completo |
|  endereco |  Endereço completo |
|  dados_bancarios |  Dados bancários para pagamento/recebimento das consultas|
|  telefone |  Telefone de contato |
|  email |  Email de cadastro e comunicação entre os atores |
|  senha |  senha de cadastro do sistema |


### Classe Tutor
É classe-filha da classe-mãe Pessoa, herda os atributos.

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  - |  - |


### Classe Pet
Possui as informações do animal de estimação que deve ser consultado.

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  nome |  Nome completo |
|  raca_especie |  Raça ou espécie do animal de estimação |
|  idade |  Idade do animal de estimação |
|  peso |  Peso atual do animal de estimação |
|  genero |  Sexo do animal de estimação |
|  id_vacinacao |  Id da carteirinha de vacinação do animal (caso tenha) |


### Classe Veterinário
Informações sobre o(a) Veterinário(a) Responsável da clínica. É classe-filha da classe-mãe Pessoa.

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  crmv |  Conselho Regional de Medicina Veterinária |
|  formacao |  Formação acadêmica do(a) responsável técnico(a) |


### Classe Clínica
Informações cadastrais da clínica veterinária

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  razao_social |  Razão social da clínica veterinária |
|  cnpj |  Cadastro Nacional da Pessoa Jurídica da clínica veterinária |
|  endereco |  Endereco completo |
|  especialidade |  Especialidades de atendimento da clínica |
|  especies_atendidas |  Espécies que podem ser atendidas na clínica (opcional) |
|  site |  Link para site externo/redes sociais da clínica veterinária (caso tenha) |
| obs_adicionais | Informações adicionais (caso tenha) |


### Classe Agendamento
Informações para agendamento das consultas veterinárias.

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  razao_consulta |  Motivação para agendamento da consulta veterinária |
|  cons_pet |  Nome do Pet pré-cadastrado |
|  localidade|  Endereco completo pré-cadastrado |
|  clinica |  Clínica pré-cadastrada |
|  data |  Data disponível para consulta veterinária |
|  hora |  Horário da consulta veterinária |
|  valor | Valor total à ser pago pela consulta |


### Classe Consulta
Informações da consulta que o(a) veterinário(a) realizará.

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  data |  Data disponível para consulta veterinária |
|  localidade|  Endereco completo pré-cadastrado |
|  hora |  Horário da consulta veterinária |


### Classe Pagamento
Informações de pagamento da consulta.

| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  valor|  Endereco completo pré-cadastrado |
|  form_pagamento |  Horário da consulta veterinária |


### Classe Multa
Pagamento de multa pelo Tutor quando há cancelamento fora do prazo informado.
| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  valor |  Valor da multa pelo cancelamento de consulta |


### Classe Reembolso
Reembolso feito pela clínica quando há cancelamento de consulta veterinária.
| Atributos |  Descrição  |
| ------------------- | ------------------- |
|  valor |  Valor da consulta recebido de volta |