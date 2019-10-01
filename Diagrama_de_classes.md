# Diagrama

## Versao Manuscrita( difícil de entender, por isso criamos uma versao digital)
***
![ong2](https://user-images.githubusercontent.com/39501110/65925196-28db4800-e3c6-11e9-8b21-2ce2ca44e41f.jpeg)


## Versao Digitalizada
***
![Diagrama_classes ONG2](https://user-images.githubusercontent.com/39501110/65924878-0137b000-e3c5-11e9-81b7-b0955794fa26.jpg)

##  Dicionário de Dados

***


|Classe|Atributo |Descricao| Tipo| Comentários
|:-:|:----------------------------:|:------------------:|:--------------------:|:--------------------:|
|Convivente |nome_c       |nome do convivente      | String|até 20 caracteres|
| Associado|-|-|-|filha de Convivente|
| Naoassociado|-|-|-|filha de Convivente|
|PIA|mae|nome da mae| String| até 20 caracteres
| | nasc|data de nascimento|Data|-|
| | info| informacoes adicionais| String| até 50 caracteres
|Guest|n_guest|numero do convidaddo|Int|Intervalo de 1 até 9999
|Carteirinha|hist| histórico armazenado|Historico|sistema armazenará historico também na carteirinha
|Triagem|-|-|-|Criacao do PIA
|AtendimentoMedico|-|-|-|Possibilidade de atendimento(depende da situacao do indiviuo)
|Orientador|-|-|-|filha de Pessoa, faz a Triagem
|Voluntario|-|-|-|filha de Pessoa, pode ser responsavel em uma Oficina
|Oficineiro|-|-|-|filha de Pessoa, pode ser responsavel em uma Oficina
|Pessoa|nome_p|nome da pessoa|String|até 20 caracteres e filha de Doador
| | CPF|cpf da pessoa|int|-|
| | nasc|data de nascimento|Data|-|
|Empresa |nome_e|nome da empresa|String| até 20 caracteres e filha de Doador
|Doacao|nome_d|item|String|até 20 caracteres
| | descricao|detalhes do item|String| até 20 caracteres
|Envio|item|-|Doacao|item enviado pelo Doador
| |qnt|quantidade do item|Int|-|
| |data| data do envio| Data|-|
|Comprovante|-|-|-|É gerado para o Doador
|Estoque|-|-|-|Contém as doacoes
|Histórico|total|total de servicos usados|Int| Intervalo de 1 até 9999
| |relatorio|contem o servico usado|lista de Servico|-|
|Servico|nome_s|nome do servico|String|até 15 caracteres
| |data| dia do servico|Data|-|
| |hora| horario do servico| Hora|-|
|Refeicao|limite|maximo de pessoas|Int| Intervalo de 1 até 300, toda Refeicao deve ter pelo menos 1 Comida, filha de Servico
| | atual|contador de pessoas|Int|comecar em 0 até o limite
|Almoco|-|-|-|filha de Refeicao
|Café|-|-|-|filha de Refeicao
|Comida|descricao|caracteristica da comida|String|até 15 caracteres
|CentroAcolhido|nome_a|nome do centro|String|filha de Servico, depende de Prefeitura para atualizar as vagas
| |local|endereco do centro|String|-|
| |vagas|disponibilidade do centro|Int|-|
|Prefeitura|nome_p|nome da prefeitura|String| até 30 caracteres
|Oficina|nome_o|nome da oficina|String|até 30 caracteres, filha de Servico
| |total|quantidade de participantes|Int| Intervalo de 0 até 99
| |presentes|quem participou|Lista<Conviventes>|-|
|Higiene| limite| maximo de pessoas|Int|filha de Servico
| |atual|contador de pessoas|Int|comeca em 0 até o limite
|Banho|duracao|tempo de uso|Int|-|
|Lavaroupa|-|-|-|-|





