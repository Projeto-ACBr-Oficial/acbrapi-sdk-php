# CteOsPedidoEventoTomador

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**cpf_cnpj** | **string** | CPF ou CNPJ do tomador do serviço, autor do evento. A empresa precisa estar cadastrada, com certificado digital. |
**chave_acesso** | **string** | Chave de acesso do CT-e OS em que o tomador registra o evento. |
**tipo_evento** | **string** | Código do evento (tag &#x60;tpEvento&#x60;):  * &#x60;610110&#x60; - Prestação do Serviço em Desacordo (grupo &#x60;prestacao_desacordo&#x60;)  * &#x60;610111&#x60; - Cancelamento da Prestação do Serviço em Desacordo (grupo &#x60;cancelamento_evento&#x60;) |
**prestacao_desacordo** | [**\ACBrAPI\Model\CteOsEventoPrestacaoDesacordo**](CteOsEventoPrestacaoDesacordo.md) |  | [optional]
**cancelamento_evento** | [**\ACBrAPI\Model\CteOsEventoCancelamento**](CteOsEventoCancelamento.md) |  | [optional]

[[Voltar à lista de DTOs]](../../README.md#models) [[Voltar à lista de API]](../../README.md#endpoints) [[Voltar ao README]](../../README.md)
