# SmsSetupRequest

## Example Usage

```typescript
import { SmsSetupRequest } from "syllable-sdk/models/components";

let value: SmsSetupRequest = {
  source: "new",
  messagingServiceSid: "<id>",
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `source`                                                               | [components.Source](../../models/components/source.md)                 | :heavy_check_mark:                                                     | N/A                                                                    |
| `purchaseId`                                                           | *string*                                                               | :heavy_minus_sign:                                                     | N/A                                                                    |
| `purchaseAction`                                                       | [components.PurchaseAction](../../models/components/purchaseaction.md) | :heavy_minus_sign:                                                     | N/A                                                                    |
| `phoneNumber`                                                          | *string*                                                               | :heavy_minus_sign:                                                     | N/A                                                                    |
| `friendlyName`                                                         | *string*                                                               | :heavy_minus_sign:                                                     | N/A                                                                    |
| `areaCode`                                                             | *string*                                                               | :heavy_minus_sign:                                                     | N/A                                                                    |
| `messagingServiceSid`                                                  | *string*                                                               | :heavy_check_mark:                                                     | N/A                                                                    |