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


