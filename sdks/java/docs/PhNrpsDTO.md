

# PhNrpsDTO

Rails: InstaPay, PESONet  Rail Definitions:  InstaPay: - Availability: 7 days a week - Limit: PHP 50,000 per transaction - Settlement: Real-time - Cut-off time: None - Banking holidays: Philippine banking holidays apply  PESONet: - Availability: Business days only - Limit: PHP 25,000,000 per transaction - Settlement: Same business day before the cut-off, next business day after it - Cut-off time: 14:00 PHT - Banking holidays: Philippine banking holidays apply  Routing Evaluation Order: Payments of PHP 50,000 or less go over InstaPay, larger payments over PESONet 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**bankName** | **String** | The name of the identity&#39;s bank |  |
|**bankBranchCity** | **String** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  |  [optional] |
|**bankCode** | **String** | Legacy bank code or Ripple Bank Code (RBC) for the destination bank or e-wallet in the Philippines. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. |  |
|**accountNumber** | **String** | The identity&#39;s bank account number |  |



