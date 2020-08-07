**Para listar operários:**
```
- URL: [ENDEREÇO]/api/usuario
- VERBO: GET
- RETORNO:
{

	"nome": "string",
	"area": "string",
	"cpf": "string",
	"senha": "string",
	"tipoUsuario": inteiro, // 1 = GERENTE | 2 = OPERARIO
	"id": inteiro
}
```

**Para cadastrar um usuário:**
```
- URL: [ENDEREÇO]/api/usuario
- VERBO: POST
- PARAMETRO DE ENVIO (CORPO):
{
	"nome": "string",
	"area": "string",
	"cpf": "string",
	"senha": "string",
	"tipoUsuario": inteiro // 1 = GERENTE | 2 = OPERARIO
}
```

**Para fazer login:**
```
- URL: [ENDEREÇO]/api/usuario/login
- VERBO: GET
- PARAMETRO PARA ENVIO (QUERY):
	?cpf=XXXXXXXXX&senha=XXXXXXXXXXX
- RETORNO:
{
	"nome": "string",
	"area": "string",
	"cpf": "string",
	"senha": "string",
	"tipoUsuario": inteiro, // 1 = GERENTE | 2 = OPERARIO,
	"id": inteiro
}
```