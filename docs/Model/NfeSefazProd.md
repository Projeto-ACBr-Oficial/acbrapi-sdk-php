# NfeSefazProd

## Propriedades

Nome | Tipo | Descrição | Comentários
------------ | ------------- | ------------- | -------------
**c_prod** | **string** | Código do produto ou serviço. Preencher com CFOP caso se trate de itens não relacionados com mercadorias/produto e que o contribuinte não possua codificação própria  Formato ”CFOP9999”. |
**c_ean** | **string** | GTIN (Global Trade Item Number) do produto, antigo código EAN ou código de barras. |
**c_barra** | **string** | Codigo de barras diferente do padrão GTIN. | [optional]
**x_prod** | **string** | Descrição do produto ou serviço. |
**ncm** | **string** | Código NCM (8 posições), será permitida a informação do gênero (posição do capítulo do NCM) quando a operação não for de comércio exterior (importação/exportação) ou o produto não seja tributado pelo IPI. Em caso de item de serviço ou item que não tenham produto (Ex. transferência de crédito, crédito do ativo imobilizado, etc.), informar o código 00 (zeros) (v2.0). |
**nve** | **string[]** | Nomenclatura de Valor aduaneio e Estatístico. | [optional]
**cest** | **string** | Codigo especificador da Substuicao Tributaria - CEST, que identifica a mercadoria sujeita aos regimes de  substituicao tributária e de antecipação do recolhimento  do imposto. | [optional]
**ind_escala** | **string** |  | [optional]
**cnpj_fab** | **string** | CNPJ do Fabricante da Mercadoria, obrigatório para produto em escala NÃO relevante. | [optional]
**c_benef** | **string** |  | [optional]
**g_cred** | [**\ACBrAPI\Model\NfeSefazGCred[]**](NfeSefazGCred.md) |  | [optional]
**tp_cred_pres_ibszfm** | **int** | Classificação para subapuração do IBS na ZFM. | [optional]
**extipi** | **string** | Código EX TIPI (3 posições). | [optional]
**n_dpi** | **string** | Número do DPI - Demonstrativo de Produto Internado.    Formato &#x60;AAAANNNNNNNNNND&#x60;: ano de criação do demonstrativo, número sequencial e dígito verificador (módulo 11, como o da chave de acesso).    Somente NF-e (modelo 55); na NFC-e a SEFAZ rejeita. Exige o grupo do Imposto de Importação (&#x60;imposto.II&#x60;) no item. | [optional]
**cfop** | **string** | Cfop. |
**u_com** | **string** | Unidade comercial. |
**q_com** | **float** | Quantidade Comercial  do produto, alterado para aceitar de 0 a 4 casas decimais e 11 inteiros. |
**v_un_com** | **float** | Valor unitário de comercialização  - alterado para aceitar 0 a 10 casas decimais e 11 inteiros. |
**v_prod** | **float** | Valor bruto do produto ou serviço. |
**v_un_com_liq** | **float** | Valor Líquido Unitário do Produto ou Serviço (sem tributos). | [optional]
**v_prod_liq** | **float** | Valor Líquido do Produto ou Serviço (sem tributos). | [optional]
**c_ean_trib** | **string** | GTIN (Global Trade Item Number) da unidade tributável, antigo código EAN ou código de barras. |
**c_barra_trib** | **string** | Código de barras da unidade tributável diferente do padrão GTIN. | [optional]
**u_trib** | **string** | Unidade Tributável. |
**q_trib** | **float** | Quantidade Tributável - alterado para aceitar de 0 a 4 casas decimais e 11 inteiros. |
**v_un_trib** | **float** | Valor unitário de tributação - alterado para aceitar 0 a 10 casas decimais e 11 inteiros. |
**v_frete** | **float** | Valor Total do Frete. | [optional]
**v_seg** | **float** | Valor Total do Seguro. | [optional]
**v_desc** | **float** | Valor do Desconto. | [optional]
**v_outro** | **float** | Outras despesas acessórias. | [optional]
**ind_tot** | **int** | Este campo deverá ser preenchido com:  * 0 - o valor do item (vProd) não compõe o valor total da NF-e (vProd)  * 1 - o valor do item (vProd) compõe o valor total da NF-e (vProd) |
**ind_bem_movel_usado** | **int** | Indicador de fornecimento de bem móvel usado:  * 1 - Aquisição ou revenda de Bem Móvel Usado: somente para aquisição ou fornecimento de bem móvel usado adquirido de pessoa física que não seja contribuinte ou que seja inscrita como MEI, nos termos do art. 171 da LC 214/25  * 2 - Venda de Bens de Capital Usados: máquinas, veículos e equipamentos usados adquiridos, nos termos do art. 406 da LC 214/25  * 3 - Revenda de Bens de Capital: máquinas, veículos e equipamentos usados adquiridos, nos termos do art. 407 da LC 214/25    A partir do PL_010i o valor 1 passou a cobrir aquisição **ou revenda** de bem móvel usado. Não permitido na NFC-e (modelo 65). Com 2 ou 3, informar o grupo &#x60;gRedBC&#x60; no &#x60;gIBSCBS&#x60; do item. | [optional]
**c_ativ_sn** | **string** | Código de atividade do Simples Nacional:  * 01 - Revenda de mercadorias, venda de mercadorias industrializadas pelo contribuinte - Anexo I  * 02 - Operações com os demais bens materiais, sem incidência de ICMS - Anexo I  * 03 - Venda de mercadorias industrializadas pelo contribuinte, com industrialização incentivada na Zona Franca de Manaus - Anexo II  * 04 - Operações com os demais bens materiais, com industrialização incentivada na Zona Franca de Manaus, sem incidência de ICMS - Anexo II  * 90 - Operações não Tributáveis  Observação: informar somente quando o emitente for optante do Simples Nacional ou estiver com opção pendente. | [optional]
**di** | [**\ACBrAPI\Model\NfeSefazDI[]**](NfeSefazDI.md) |  | [optional]
**det_export** | [**\ACBrAPI\Model\NfeSefazDetExport[]**](NfeSefazDetExport.md) |  | [optional]
**x_ped** | **string** | pedido de compra - Informação de interesse do emissor para controle do B2B. | [optional]
**n_item_ped** | **int** | Número do Item do Pedido de Compra - Identificação do número do item do pedido de Compra. | [optional]
**n_fci** | **string** | Número de controle da FCI - Ficha de Conteúdo de Importação. | [optional]
**rastro** | [**\ACBrAPI\Model\NfeSefazRastro[]**](NfeSefazRastro.md) |  | [optional]
**inf_prod_nff** | [**\ACBrAPI\Model\NfeSefazInfProdNFF**](NfeSefazInfProdNFF.md) |  | [optional]
**inf_prod_emb** | [**\ACBrAPI\Model\NfeSefazInfProdEmb**](NfeSefazInfProdEmb.md) |  | [optional]
**veic_prod** | [**\ACBrAPI\Model\NfeSefazVeicProd**](NfeSefazVeicProd.md) |  | [optional]
**med** | [**\ACBrAPI\Model\NfeSefazMed**](NfeSefazMed.md) |  | [optional]
**arma** | [**\ACBrAPI\Model\NfeSefazArma[]**](NfeSefazArma.md) |  | [optional]
**comb** | [**\ACBrAPI\Model\NfeSefazComb**](NfeSefazComb.md) |  | [optional]
**n_recopi** | **string** | Número do RECOPI. | [optional]
**ident_prod** | [**\ACBrAPI\Model\NfeSefazIdentProd**](NfeSefazIdentProd.md) |  | [optional]

[[Voltar à lista de DTOs]](../../README.md#models) [[Voltar à lista de API]](../../README.md#endpoints) [[Voltar ao README]](../../README.md)
