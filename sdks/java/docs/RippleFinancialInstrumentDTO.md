

# RippleFinancialInstrumentDTO

Request to create a new financial instrument for an identity. 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**usAch** | [**UsAchDTO**](UsAchDTO.md) |  |  [optional] |
|**usFedwire** | [**UsFedwireDTO**](UsFedwireDTO.md) |  |  [optional] |
|**mxSpei** | [**MxSpeiDTO**](MxSpeiDTO.md) |  |  [optional] |
|**euSepa** | [**EuSepaDTO**](EuSepaDTO.md) |  |  [optional] |
|**gbFps** | [**GbFpsDTO**](GbFpsDTO.md) |  |  [optional] |
|**ngBankPayout** | [**NgBankPayoutDTO**](NgBankPayoutDTO.md) |  |  [optional] |
|**ghBankPayout** | [**GhBankPayoutDTO**](GhBankPayoutDTO.md) |  |  [optional] |
|**rwBankPayout** | [**RwBankPayoutDTO**](RwBankPayoutDTO.md) |  |  [optional] |
|**zaBankPayout** | [**ZaBankPayoutDTO**](ZaBankPayoutDTO.md) |  |  [optional] |
|**ugBankPayout** | [**UgBankPayoutDTO**](UgBankPayoutDTO.md) |  |  [optional] |
|**zmBankPayout** | [**ZmBankPayoutDTO**](ZmBankPayoutDTO.md) |  |  [optional] |
|**ethWallet** | [**EthWalletDTO**](EthWalletDTO.md) |  |  [optional] |
|**tronWallet** | [**TronWalletDTO**](TronWalletDTO.md) |  |  [optional] |
|**solWallet** | [**SolWalletDTO**](SolWalletDTO.md) |  |  [optional] |
|**brPix** | [**BrPixDTO**](BrPixDTO.md) |  |  [optional] |
|**caEft** | [**CaEftDTO**](CaEftDTO.md) |  |  [optional] |
|**hkBankPayout** | [**HkBankPayoutDTO**](HkBankPayoutDTO.md) |  |  [optional] |
|**idBifast** | [**IdBifastDTO**](IdBifastDTO.md) |  |  [optional] |
|**krKftc** | [**KrKftcDTO**](KrKftcDTO.md) |  |  [optional] |
|**inNeft** | [**InNeftDTO**](InNeftDTO.md) |  |  [optional] |
|**peLbtr** | [**PeLbtrDTO**](PeLbtrDTO.md) |  |  [optional] |
|**auNpp** | [**AuNppDTO**](AuNppDTO.md) |  |  [optional] |
|**sgGiro** | [**SgGiroDTO**](SgGiroDTO.md) |  |  [optional] |
|**sgMeps** | [**SgMepsDTO**](SgMepsDTO.md) |  |  [optional] |
|**cnCfxps** | [**CnCfxpsDTO**](CnCfxpsDTO.md) |  |  [optional] |
|**cnBankPayout** | [**CnBankPayoutDTO**](CnBankPayoutDTO.md) |  |  [optional] |
|**clTef** | [**ClTefDTO**](ClTefDTO.md) |  |  [optional] |
|**vnBankPayout** | [**VnBankPayoutDTO**](VnBankPayoutDTO.md) |  |  [optional] |
|**phNrps** | [**PhNrpsDTO**](PhNrpsDTO.md) |  |  [optional] |
|**aeIpi** | [**AeIpiDTO**](AeIpiDTO.md) |  |  [optional] |
|**thPromptpay** | [**ThPromptpayDTO**](ThPromptpayDTO.md) |  |  [optional] |
|**arInterbanking** | [**ArInterbankingDTO**](ArInterbankingDTO.md) |  |  [optional] |
|**currency** | **String** | The 3-letter ISO currency code of the financial instrument. |  |
|**label** | **String** | A user-defined label for the financial instrument. |  [optional] |
|**financialInstrumentType** | **String** | The type of financial instrument or payment rail used for executing the transaction. This determines the structure and validation of account details required for the payout.  |  |



