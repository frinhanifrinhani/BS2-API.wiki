## API BS2

### Configurações da API

* PHP: 7.3.11
* Laravel: 5.8
* Mysql: 5.7.27

### Instalação da API

Os passos abaixo descrevem o que deve ser realizado para instalação da API. Após realizar todos os passos com sucesso, a API estará disponível para que seus recursos sejam consumidos. 

Na sessão [Recursos](https://github.com/frinhanifrinhani/BS2-API/wiki/Recursos) estão disponíveis os dados de acesso a API. 

Através do terminal do seu sistema operacional navegue até algum diretório onde pretenda clonar a API.

Execute o comando: <p>
`git clone https://github.com/frinhanifrinhani/BS2-API.git` 

**OBS**: caso não tenha o git instalado no sistema operacional, acesse o endereço do repositório (https://github.com/frinhanifrinhani/BS2-API) e realize o download.

Após clonar o projeto, é necessário realizar instalação das dependências, então navegue até /BS2-API/app e execute o seguente comando: <p>

`composer install`

**OBS**: Por questões de compatibilidade e atualização, é necessário que sejam realizadas as seguintes alterações na biblioteca tymon do jwt-auth, como mostra abaixo:

**Altere em: vendor/tymon/jwt-auth/src/Middleware/BaseMiddleware.php**

**de**: $response = $this->events->fire($event, $payload, true);<p>
**para**: $response = $this->events->dispatch($event, $payload, true);

**Altere em: vendor/tymon/jwt-auth/src/Middleware/GetUserFromToken.php**

**de**: $this->events->fire('tymon.jwt.valid', $user);<p>
**para**: $this->events->dispatch('tymon.jwt.valid', $user);


