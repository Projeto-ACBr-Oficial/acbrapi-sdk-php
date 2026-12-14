# NfeSefazGCBS

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**p_cbs** | **float** | Aliquota da CBS (em percentual). |
**ind_transicao408** | **int** | Indicador de que o fornecimento se enquadra na situação do Artigo 408 da LC 214/25 (fornecimento tributado pelo PIS e COFINS).    Informar 1 somente nesse caso; então o &#x60;pCBS&#x60; pode ser zero. Só na NF-e (modelo 55) com &#x60;finNFe&#x60; 1 (normal) ou 2 (complementar). | [optional]
**g_dif** | [**\ACBrAPI\Model\NfeSefazDif**](NfeSefazDif.md) |  | [optional]
**g_dev_trib** | [**\ACBrAPI\Model\NfeSefazDevTrib**](NfeSefazDevTrib.md) |  | [optional]
**g_red** | [**\ACBrAPI\Model\NfeSefazRed**](NfeSefazRed.md) |  | [optional]
**g_alczfmcbs** | [**\ACBrAPI\Model\NfeSefazALCZFMCBSNFe**](NfeSefazALCZFMCBSNFe.md) |  | [optional]
**v_cbs** | **float** | Valor da CBS. |

[[Voltar à lista de DTOs]](../../README.md#models) [[Voltar à lista de API]](../../README.md#endpoints) [[Voltar ao README]](../../README.md)
