Este recurso fornece meios para a manipulação (leitura e deleção) de uma invoice através de sua id.

## URL
`http://<host>/invoices/{id}`

## Método GET
Retorna os dados da invoice cuja id foi informada.

### Parâmetros
|Parâmetro|Descrição|
|---------|---------|
|token|**Necessário**<br />Token de aplicação. Deve ser igual ao token armazenado no arquivo de configuração.|

### Resposta

A resposta será um objeto JSON com o novo recurso solicitado, por exemplo:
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
Efetua uma deleção lógica da invoice cuja id foi informada.

### Parâmetros
|Parâmetro|Descrição|
|---------|---------|
|token|**Necessário**<br />Token de aplicação. Deve ser igual ao token armazenado no arquivo de configuração.|

### Resposta

A resposta será um objeto JSON com o número de invoices deletadas (sempre 1 caso a deleção tenha sido bem sucedida), por exemplo:
```json
{
  "deleted": 1
}
```
