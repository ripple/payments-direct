

# AeIpiDTO

Rails: IPI, FTS  Rail Definitions:  IPI: - Availability: 24/7/365 - Limit: AED 50,000 - Settlement: Instant - Cut-off time: None - Banking holidays: Not applicable  FTS: - Availability: Business days only - Limit: No limit - Settlement: Same-day - Cut-off time: 18:00 GST - Banking holidays: UAE Central Bank holidays apply  Rail Selection:   A payment of AED 50,000 or less goes over IPI, and a payment above AED 50,000   goes over FTS. Some purpose codes are carried only by FTS, so a payment that   uses one goes over FTS whatever its amount. 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**bankName** | **String** | The name of the identity&#39;s bank |  |
|**iban** | **String** | The International Bank Account Number (IBAN) of the identity&#39;s account |  |



