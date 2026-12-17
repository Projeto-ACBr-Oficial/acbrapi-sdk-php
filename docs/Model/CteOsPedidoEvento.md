# CteOsPedidoEvento

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**tipo_evento** | **string** | Código do evento (tag &#x60;tpEvento&#x60;):  * &#x60;110170&#x60; - Informações da GTV (grupo &#x60;gtv&#x60;)  * &#x60;110300&#x60; - Vinculação de Pagamento (grupo &#x60;vinculacao_pagamento&#x60;)  * &#x60;110301&#x60; - Cancelamento da Vinculação de Pagamento (grupo &#x60;cancelamento_evento&#x60;) |
**gtv** | [**\ACBrAPI\Model\CteOsEventoGtv**](CteOsEventoGtv.md) |  | [optional]
**cancelamento_evento** | [**\ACBrAPI\Model\CteOsEventoCancelamento**](CteOsEventoCancelamento.md) |  | [optional]
**vinculacao_pagamento** | [**\ACBrAPI\Model\CteOsEventoVinculacaoPagamento**](CteOsEventoVinculacaoPagamento.md) |  | [optional]
**prestacao_desacordo** | [**\ACBrAPI\Model\CteOsEventoPrestacaoDesacordo**](CteOsEventoPrestacaoDesacordo.md) |  | [optional]

[[Voltar à lista de DTOs]](../../README.md#models) [[Voltar à lista de API]](../../README.md#endpoints) [[Voltar ao README]](../../README.md)
