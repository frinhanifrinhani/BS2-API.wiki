A seguir estão descritos os recurso da API.


**Login**<p>
**method**: POST <br>
**url**: http://localhost:8000/api/auth/login<br>
**body**: form-data<br>
		e-mail: admin@gmail.com<br>
		senha: password<br>
***
**Logout**
**method**: POST<br>
**url**: http://localhost:8000/api/auth/logout<br>
**Headers**: <br>
	Authorization: Bearer {token} <br>

***
**AuthUser**<p>
**method**: GET<br>
**url**: http://localhost:8000/api/auth/authUser<br>
**Headers**: <br>
	Authorization: Bearer {token} <br>

***
**Clientes**<p>
**method**: GET<br>
**url**: http://localhost:8000/api/cliente<br>
**Headers**: <br>
	Authorization: Bearer {token} <br>

***
**Cliente Por Id**<p>
**method**: GET<br>
**url**: http://localhost:8000/api/cliente/1<br>
**Headers**: <br>
	Authorization: Bearer {token} <br>

***
**Cadastrar Cliente**<p>
**method**: POST<br>
**url**: http://localhost:8000/api/cliente/cadastrar<br>
**Headers**: <br>
	Authorization: Bearer {token} <br>
	Content-Type: application/json <br>
	Accept: application/json <br>
Body:
`{`
    `"nome": "Maria Das Dores",`
    `"data_nascimento": "1992-12-12",`
    `"sexo": "F",`
    `"cep": "72583500",`
    `"endereco": "Avenida Monumental",`
    `"complemento": "(Residencial Porto Pilar)",`
    `"numero": "301",`
    `"bairro": "Setor Meireles (Santa Maria)",`
    `"cidade": "Brasília",`
    `"estado": "DF"`
`}`

***
**Atualizar Cliente**<p>
**method**: PUT<br>
**url**: http://localhost:8000/api/cliente/atualizar/1<br>
**Headers**: <br>
	Authorization: Bearer {token} <br>
	Content-Type: application/json <br>
	Accept: application/json <br>
Body:
`{`
    `"nome": "Maria Das Dores",`
    `"data_nascimento": "1992-12-12",`
    `"sexo": "F",`
    `"cep": "72583500",`
    `"endereco": "Avenida Monumental",`
    `"complemento": "(Residencial Porto Pilar)",`
    `"numero": "301",`
    `"bairro": "Setor Meireles (Santa Maria)",`
    `"cidade": "Brasília",`
    `"estado": "DF"`
`}`

***
**Excluir Cliente**<p>
**method**: DELETE<br>
**url**: http://localhost:8000/api/cliente/excluir/1<br>
**Headers**: <br>
	Authorization: Bearer {token} <br>


