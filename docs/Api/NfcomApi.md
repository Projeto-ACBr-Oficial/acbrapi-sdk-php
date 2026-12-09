# ACBrAPI\NfcomApi

Todas as URIs relativas a https://prod.acbr.api.br, exceto se a operação definir outra URI base.

| Método | Endpoint | Descrição |
| ------------- | ------------- | ------------- |
| [**baixarPdfNfcom()**](NfcomApi.md#baixarPdfNfcom) | **GET** /nfcom/{id}/pdf | Baixar PDF do DANFE-COM |
| [**baixarXmlCancelamentoNfcom()**](NfcomApi.md#baixarXmlCancelamentoNfcom) | **GET** /nfcom/{id}/cancelamento/xml | Baixar XML do cancelamento |
| [**baixarXmlEventoNfcom()**](NfcomApi.md#baixarXmlEventoNfcom) | **GET** /nfcom/eventos/{id}/xml | Baixar XML do evento |
| [**baixarXmlNfcom()**](NfcomApi.md#baixarXmlNfcom) | **GET** /nfcom/{id}/xml | Baixar XML da NFCom processada |
| [**baixarXmlNfcomNota()**](NfcomApi.md#baixarXmlNfcomNota) | **GET** /nfcom/{id}/xml/nota | Baixar XML da NFCom |
| [**baixarXmlNfcomProtocolo()**](NfcomApi.md#baixarXmlNfcomProtocolo) | **GET** /nfcom/{id}/xml/protocolo | Baixar XML do Protocolo da SEFAZ |
| [**cancelarNfcom()**](NfcomApi.md#cancelarNfcom) | **POST** /nfcom/{id}/cancelamento | Cancelar uma NFCom autorizada |
| [**consultarCancelamentoNfcom()**](NfcomApi.md#consultarCancelamentoNfcom) | **GET** /nfcom/{id}/cancelamento | Consultar o cancelamento da NFCom |
| [**consultarEventoNfcom()**](NfcomApi.md#consultarEventoNfcom) | **GET** /nfcom/eventos/{id} | Consultar evento |
| [**consultarNfcom()**](NfcomApi.md#consultarNfcom) | **GET** /nfcom/{id} | Consultar NFCom |
| [**consultarStatusSefazNfcom()**](NfcomApi.md#consultarStatusSefazNfcom) | **GET** /nfcom/sefaz/status | Consulta do Status do Serviço na SEFAZ Autorizadora |
| [**criarEventoNfcom()**](NfcomApi.md#criarEventoNfcom) | **POST** /nfcom/{id}/eventos | Registrar evento da NFCom |
| [**emitirNfcom()**](NfcomApi.md#emitirNfcom) | **POST** /nfcom | Emitir NFCom |
| [**listarEventosNfcom()**](NfcomApi.md#listarEventosNfcom) | **GET** /nfcom/eventos | Listar eventos |
| [**listarNfcom()**](NfcomApi.md#listarNfcom) | **GET** /nfcom | Listar NFCom |


## `baixarPdfNfcom()`

```php
baixarPdfNfcom($id, $logotipo): \SplFileObject
```

Baixar PDF do DANFE-COM

**Informações adicionais**:  - Consumo: Primeira requisição isenta, posteriores 0,1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerado pela API.
$logotipo = false; // bool | Imprime o documento com logotipo, desde que esteja cadastrado na empresa.

try {
    $result = $apiInstance->baixarPdfNfcom($id, $logotipo);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->baixarPdfNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerado pela API. | |
| **logotipo** | **bool**| Imprime o documento com logotipo, desde que esteja cadastrado na empresa. | [optional] [default to false] |

### Tipo do retorno

**\SplFileObject**

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `*/*`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `baixarXmlCancelamentoNfcom()`

```php
baixarXmlCancelamentoNfcom($id): \SplFileObject
```

Baixar XML do cancelamento

**Informações adicionais**:  - Consumo: Primeira requisição isenta, posteriores 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerada pela API.

try {
    $result = $apiInstance->baixarXmlCancelamentoNfcom($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->baixarXmlCancelamentoNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerada pela API. | |

### Tipo do retorno

**\SplFileObject**

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `*/*`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `baixarXmlEventoNfcom()`

```php
baixarXmlEventoNfcom($id): \SplFileObject
```

Baixar XML do evento

**Informações adicionais**:  - Consumo: Primeira requisição isenta, posteriores 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único do evento gerado pela API.

try {
    $result = $apiInstance->baixarXmlEventoNfcom($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->baixarXmlEventoNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único do evento gerado pela API. | |

### Tipo do retorno

**\SplFileObject**

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `*/*`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `baixarXmlNfcom()`

```php
baixarXmlNfcom($id): \SplFileObject
```

Baixar XML da NFCom processada

Utilize esse endpoint para obter o XML da nota enviada para a SEFAZ, complementado com a informação do protocolo de autorização de uso (TAG raiz `nfcomProc`).    O XML só estará disponível nesse endpoint caso a nota tenha sido autorizada pela SEFAZ. Para obter o XML nos demais casos, utilize o endpoint `GET /nfcom/{id}/xml/nota`.    **Informações adicionais**:  - Consumo: Primeira requisição isenta, posteriores 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerada pela API.

try {
    $result = $apiInstance->baixarXmlNfcom($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->baixarXmlNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerada pela API. | |

### Tipo do retorno

**\SplFileObject**

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `*/*`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `baixarXmlNfcomNota()`

```php
baixarXmlNfcomNota($id): \SplFileObject
```

Baixar XML da NFCom

Utilize esse endpoint para obter o XML da nota enviada para a SEFAZ.    O XML estará disponível nesse endpoint mesmo em casos que a nota tenha sido rejeitada.    **Informações adicionais**:  - Consumo: Primeira requisição isenta, posteriores 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerada pela API.

try {
    $result = $apiInstance->baixarXmlNfcomNota($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->baixarXmlNfcomNota: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerada pela API. | |

### Tipo do retorno

**\SplFileObject**

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `*/*`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `baixarXmlNfcomProtocolo()`

```php
baixarXmlNfcomProtocolo($id): \SplFileObject
```

Baixar XML do Protocolo da SEFAZ

**Informações adicionais**:  - Consumo: Primeira requisição isenta, posteriores 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerada pela API.

try {
    $result = $apiInstance->baixarXmlNfcomProtocolo($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->baixarXmlNfcomProtocolo: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerada pela API. | |

### Tipo do retorno

**\SplFileObject**

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `*/*`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `cancelarNfcom()`

```php
cancelarNfcom($id, $body): \ACBrAPI\Model\DfeCancelamento
```

Cancelar uma NFCom autorizada

**Informações adicionais**:  - Consumo: 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerada pela API.
$body = new \ACBrAPI\Model\NfcomPedidoCancelamento(); // \ACBrAPI\Model\NfcomPedidoCancelamento

try {
    $result = $apiInstance->cancelarNfcom($id, $body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->cancelarNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerada pela API. | |
| **body** | [**\ACBrAPI\Model\NfcomPedidoCancelamento**](../Model/NfcomPedidoCancelamento.md)|  | [optional] |

### Tipo do retorno

[**\ACBrAPI\Model\DfeCancelamento**](../Model/DfeCancelamento.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `consultarCancelamentoNfcom()`

```php
consultarCancelamentoNfcom($id): \ACBrAPI\Model\DfeCancelamento
```

Consultar o cancelamento da NFCom

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerada pela API.

try {
    $result = $apiInstance->consultarCancelamentoNfcom($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->consultarCancelamentoNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerada pela API. | |

### Tipo do retorno

[**\ACBrAPI\Model\DfeCancelamento**](../Model/DfeCancelamento.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `consultarEventoNfcom()`

```php
consultarEventoNfcom($id): \ACBrAPI\Model\DfeEvento
```

Consultar evento

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único do evento gerado pela API.

try {
    $result = $apiInstance->consultarEventoNfcom($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->consultarEventoNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único do evento gerado pela API. | |

### Tipo do retorno

[**\ACBrAPI\Model\DfeEvento**](../Model/DfeEvento.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `consultarNfcom()`

```php
consultarNfcom($id): \ACBrAPI\Model\Dfe
```

Consultar NFCom

Consulta os detalhes de uma NFCom já existente. Forneça o ID único obtido de uma requisição de emissão ou de listagem de NFCom e a API irá retornar as informações da NFCom correspondente.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerada pela API.

try {
    $result = $apiInstance->consultarNfcom($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->consultarNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerada pela API. | |

### Tipo do retorno

[**\ACBrAPI\Model\Dfe**](../Model/Dfe.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `consultarStatusSefazNfcom()`

```php
consultarStatusSefazNfcom($cpf_cnpj, $autorizador): \ACBrAPI\Model\DfeSefazStatus
```

Consulta do Status do Serviço na SEFAZ Autorizadora

Consulta do status do serviço prestado pelo Portal da Secretaria de Fazenda Estadual.    A API mantém a última consulta em cache por 5 minutos, evitando sobrecarregar desnecessariamente os servidores da SEFAZ.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$cpf_cnpj = 'cpf_cnpj_example'; // string | CPF/CNPJ do emitente.  Utilize o valor sem máscara.
$autorizador = 'autorizador_example'; // string | Ambiente Autorizador.    Autorizadores disponíveis: `SVRS`.    *Caso não seja informado, será utilizado o ambiente autorizador da UF do emitente.*

try {
    $result = $apiInstance->consultarStatusSefazNfcom($cpf_cnpj, $autorizador);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->consultarStatusSefazNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **cpf_cnpj** | **string**| CPF/CNPJ do emitente.  Utilize o valor sem máscara. | |
| **autorizador** | **string**| Ambiente Autorizador.    Autorizadores disponíveis: &#x60;SVRS&#x60;.    *Caso não seja informado, será utilizado o ambiente autorizador da UF do emitente.* | [optional] |

### Tipo do retorno

[**\ACBrAPI\Model\DfeSefazStatus**](../Model/DfeSefazStatus.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `criarEventoNfcom()`

```php
criarEventoNfcom($id, $body): \ACBrAPI\Model\DfeEvento
```

Registrar evento da NFCom

Registra na SEFAZ um evento vinculado à NFCom, a partir do código do evento (`tipo_evento`) e do grupo de dados correspondente a ele.    Os campos de controle do evento (`nSeqEvento`, `dhEvento`, descrição e protocolos) são preenchidos pela API.    **Eventos disponíveis**:    | Código | Evento | Grupo |  |--------|--------|-------|  | `110300` | Vinculação do Pagamento | `vinculacao_pagamento` |  | `110301` | Cancelamento da Vinculação do Pagamento | `cancelamento_evento` |    O cancelamento da vinculação (`110301`) referencia a vinculação original pelo ID gerado pela API (`cancelamento_evento.evento_id`). O número sequencial do pagamento (`nPag`) é o número sequencial do evento (`nSeqEvento`).    Para cancelar a NFCom, continue usando a rota `POST /nfcom/{id}/cancelamento`.    Após o registro, o evento pode ser consultado em `GET /nfcom/eventos/{id}`, e seu XML baixado em `GET /nfcom/eventos/{id}/xml`.    **Informações adicionais**:  - Consumo: 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | ID único da NFCom gerado pela API.
$body = new \ACBrAPI\Model\NfcomPedidoEvento(); // \ACBrAPI\Model\NfcomPedidoEvento | Contém o código e os dados do evento.

try {
    $result = $apiInstance->criarEventoNfcom($id, $body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->criarEventoNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **string**| ID único da NFCom gerado pela API. | |
| **body** | [**\ACBrAPI\Model\NfcomPedidoEvento**](../Model/NfcomPedidoEvento.md)| Contém o código e os dados do evento. | |

### Tipo do retorno

[**\ACBrAPI\Model\DfeEvento**](../Model/DfeEvento.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `emitirNfcom()`

```php
emitirNfcom($body): \ACBrAPI\Model\Dfe
```

Emitir NFCom

**Informações adicionais**:  - Consumo: 1 unidade por requisição.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$body = new \ACBrAPI\Model\NfcomPedidoEmissao(); // \ACBrAPI\Model\NfcomPedidoEmissao

try {
    $result = $apiInstance->emitirNfcom($body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->emitirNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**\ACBrAPI\Model\NfcomPedidoEmissao**](../Model/NfcomPedidoEmissao.md)|  | |

### Tipo do retorno

[**\ACBrAPI\Model\Dfe**](../Model/Dfe.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `listarEventosNfcom()`

```php
listarEventosNfcom($dfe_id, $top, $skip, $inlinecount): \ACBrAPI\Model\DfeEventoListagem
```

Listar eventos

Retorna a lista de eventos vinculados a uma NFCom de acordo com os critérios de busca utilizados. Os eventos são retornados ordenados pela data da criação, com as mais recentes aparecendo primeiro.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$dfe_id = 'dfe_id_example'; // string | ID único gerado pela API para o documento fiscal.
$top = 10; // int | Limite no número de objetos a serem retornados pela API, entre 1 e 100.
$skip = 0; // int | Quantidade de objetos que serão ignorados antes da lista começar a ser retornada.
$inlinecount = false; // bool | Inclui no JSON de resposta, na propriedade `@count`, o número total de registros que o filtro retornaria, independente dos filtros de paginação.

try {
    $result = $apiInstance->listarEventosNfcom($dfe_id, $top, $skip, $inlinecount);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->listarEventosNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **dfe_id** | **string**| ID único gerado pela API para o documento fiscal. | |
| **top** | **int**| Limite no número de objetos a serem retornados pela API, entre 1 e 100. | [optional] [default to 10] |
| **skip** | **int**| Quantidade de objetos que serão ignorados antes da lista começar a ser retornada. | [optional] [default to 0] |
| **inlinecount** | **bool**| Inclui no JSON de resposta, na propriedade &#x60;@count&#x60;, o número total de registros que o filtro retornaria, independente dos filtros de paginação. | [optional] [default to false] |

### Tipo do retorno

[**\ACBrAPI\Model\DfeEventoListagem**](../Model/DfeEventoListagem.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)

## `listarNfcom()`

```php
listarNfcom($cpf_cnpj, $ambiente, $top, $skip, $inlinecount, $referencia, $chave, $serie): \ACBrAPI\Model\DfeListagem
```

Listar NFCom

Retorna a lista de NFCom de acordo com os critérios de busca utilizados. As NFCom são retornadas ordenadas pela data da criação, com as mais recentes aparecendo primeiro.

### Exemplo

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar access token OAuth2 para autorização: oauth2
$config = ACBrAPI\Configuration::getDefaultConfiguration()->setAccessToken('SEU_ACCESS_TOKEN');


$apiInstance = new ACBrAPI\Api\NfcomApi(
    // Se quiser usar um client http customizado, passe um client que implemente `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado por padrão.
    new GuzzleHttp\Client(),
    $config
);
$cpf_cnpj = 'cpf_cnpj_example'; // string | Filtrar pelo CPF ou CNPJ do emitente.    Utilize o valor sem máscara.
$ambiente = 'ambiente_example'; // string | Identificação do Ambiente.    Valores aceitos: homologacao, producao
$top = 10; // int | Limite no número de objetos a serem retornados pela API, entre 1 e 100.
$skip = 0; // int | Quantidade de objetos que serão ignorados antes da lista começar a ser retornada.
$inlinecount = false; // bool | Inclui no JSON de resposta, na propriedade `@count`, o número total de registros que o filtro retornaria, independente dos filtros de paginação.
$referencia = 'referencia_example'; // string | Seu identificador único para o documento.
$chave = 'chave_example'; // string | Chave de acesso do DF-e.
$serie = 'serie_example'; // string | Série do DF-e.

try {
    $result = $apiInstance->listarNfcom($cpf_cnpj, $ambiente, $top, $skip, $inlinecount, $referencia, $chave, $serie);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NfcomApi->listarNfcom: ', $e->getMessage(), PHP_EOL;
}
```

### Parâmetros

| Nome | Tipo | Descrição  | Notas |
| ------------- | ------------- | ------------- | ------------- |
| **cpf_cnpj** | **string**| Filtrar pelo CPF ou CNPJ do emitente.    Utilize o valor sem máscara. | |
| **ambiente** | **string**| Identificação do Ambiente.    Valores aceitos: homologacao, producao | |
| **top** | **int**| Limite no número de objetos a serem retornados pela API, entre 1 e 100. | [optional] [default to 10] |
| **skip** | **int**| Quantidade de objetos que serão ignorados antes da lista começar a ser retornada. | [optional] [default to 0] |
| **inlinecount** | **bool**| Inclui no JSON de resposta, na propriedade &#x60;@count&#x60;, o número total de registros que o filtro retornaria, independente dos filtros de paginação. | [optional] [default to false] |
| **referencia** | **string**| Seu identificador único para o documento. | [optional] |
| **chave** | **string**| Chave de acesso do DF-e. | [optional] |
| **serie** | **string**| Série do DF-e. | [optional] |

### Tipo do retorno

[**\ACBrAPI\Model\DfeListagem**](../Model/DfeListagem.md)

### Autorização

[oauth2](../../README.md#oauth2)

### Headers HTTP da requisição

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Voltar ao topo]](#) [[Back to API list]](../../README.md#endpoints)
[[Voltar à lista de DTOs]](../../README.md#models)
[[Voltar ao README]](../../README.md)
