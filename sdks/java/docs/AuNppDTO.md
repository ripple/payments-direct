

# AuNppDTO

Rails: NPP (New Payments Platform), Direct Entry (DE/BECS)  Rail Definitions:  NPP: - Availability: 24/7/365 - Limit: Varies by payout route - Settlement: Real-time - Cut-off time: None - Banking holidays: Not applicable  Direct Entry (BECS): - Availability: Business days only - Limit: Varies by payout route - Settlement: Same-day or next business day - Cut-off time: Bank-dependent - Banking holidays: Not applicable  Rail Selection:   A payment cannot be directed to a rail from the request. NPP carries the   payment unless the beneficiary's bank cannot be reached over NPP, or the   beneficiary's account cannot accept the payment over NPP, in which case Direct   Entry carries it instead. Those are the only two cases, and the amount never   decides the rail. 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**bankName** | **String** | The name of the identity&#39;s bank |  |
|**bsbCode** | **String** | The 6-digit Bank-State-Branch (BSB) routing code |  |
|**accountNumber** | **String** | The identity&#39;s bank account number |  |



