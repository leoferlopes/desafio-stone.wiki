O arquivo de configuração está localizado na pasta raiz do projeto e deverá se chamar `config.json`. Neste arquivo estão armazenadas as informações da conexão com o banco de dados, número da porta que a aplicação escutará e token de aplicação para a autenticação.

### Exemplo
```json
{
  "token":"abcd1234",
  "port":"8080",
  "mysql":{
    "address":"localhost",
    "user":"root",
    "password":"pass",
    "schema": "mydb"
  }
}
```