Este recurso é o indicado para manipulação (leitura, deleção ou criação) de invoices quando não se sabe o id da invoice ou deseja-se efetuar uma leitura ou deleção de múltiplas invoices de uma só vez.

## URL
`http://<host>/invoices`

## Método GET
Lista as Invoices de acordo com os filtros informados nos parâmetros. O resultado será paginado de acordo com os parâmetros.

### Parâmetros
|Parâmetro|Descrição|
|---------|---------|
|token|**Necessário**<br />Token de aplicação. Deve ser igual ao token armazenado no arquivo de configuração.|
|month|**Opcional**<br />Mês de referência das notas fiscais. Caso este campo seja informado só serão listadas as notas fiscais cujo mês de referência corresponda ao valor informado.|
|year|**Opcional**<br />Ano de referência das notas fiscais. Caso este campo seja informado só serão listadas as notas fiscais cujo ano de referência corresponda ao valor informado.|
|document|**Opcional**<br />Documento das notas fiscais. Caso este campo seja informado só serão listadas as notas fiscais cujo documento corresponda ao valor informado.|
|orderBy|**Opcional**<br />Parâmetro que define os critérios de ordenação do resultado que pode ser por mês, ano, documento ou combinações entre eles. O valor deste parâmetro terá uma sintaxe que deverá ser uma lista dos critérios separadas por vírgula, e cada critério será representado da seguinte forma: `<nome-do-campo>:[asc|desc]`. Por exemplo se o valor deste parâmetro for `year:asc,month:asc,document:desc`, significa que o primeiro critério de ordenação é o ano crescente, o segundo critério é o mês crescente e o terceiro critério é o documento em ordem decrescente.|
|page|**Opcional**<br />Página do resultado (a primeira página é a página 0).<br />**Valor padrão: 0**|
|pageSize|**Opcional**<br />Número de invoices listadas em cada página.<br />**Valor padrão: 10**|

Caso nenhum filtro seja informado, serão listadas todas as notas fiscais.

### Resposta

A resposta será um JSON Array com os resultados da consulta, por exemplo:
```json
[
  ...,
  {
    "id": 9,
    "createdAt": "2016-09-02T02:57:05Z",
    "referenceMonth": 8,
    "referenceYear": 2016,
    "document": "string",
    "description": "string"
  },
  ...
]
```


## Método POST
Cria uma nova Invoice de acordo com os atributos informados nos parâmetros.

### Parâmetros
|Parâmetro|Descrição|
|---------|---------|
|token|**Necessário**<br />Token de aplicação. Deve ser igual ao token armazenado no arquivo de configuração.|
|month|**Necessário**<br />Tipo: `int`<br />Mês de referência da nota fiscal.|
|year|**Necessário**<br />Tipo: `int`<br />Ano de referência da nota fiscal.|
|document|**Necessário**<br />Tipo: `string`<br />Documento da nota fiscal.|
|description|**Opcional**<br />Tipo: `string`<br />Descrição da nota fiscal.|
|amount|**Opcional**<br />Tipo: `float`<br />Valor da nota fiscal.|

A hora de criação e a id da nota fiscal serão automaticamente geradas.

### Resposta

A resposta será um objeto JSON com o novo recurso criado, por exemplo, a resposta da requisição com os parâmetros `token=abcd1234&month=9&year=2016&document=documento1&description=exemplo%20de%20descrição&amount=19.95` foi:
```json
{
  "id": 10,
  "createdAt": "2016-09-02T03:26:52Z",
  "referenceMonth": 9,
  "referenceYear": 2016,
  "document": "documento1",
  "description": "exemplo de descrição",
  "amount": 19.95
}
```

## Método DELETE
Efetua uma deleção lógica das Invoices de acordo com os filtros informados nos parâmetros.

### Parâmetros
|Parâmetro|Descrição|
|---------|---------|
|token|**Necessário**<br />Token de aplicação. Deve ser igual ao token armazenado no arquivo de configuração.|
|month|**Opcional**<br />Mês de referência das notas fiscais. Caso este campo seja informado só serão deletadas as notas fiscais cujo mês de referência corresponda ao valor informado.|
|year|**Opcional**<br />Ano de referência das notas fiscais. Caso este campo seja informado só serão deletadas as notas fiscais cujo ano de referência corresponda ao valor informado.|
|document|**Opcional**<br />Documento das notas fiscais. Caso este campo seja informado só serão deletadas as notas fiscais cujo documento corresponda ao valor informado.|

Caso nenhum filtro seja informado, serão deletadas todas as notas fiscais.

### Resposta

A resposta será um objeto JSON com o número de invoices deletadas, por exemplo:
```json
{
  "deleted": 4
}
```
