# SmsSetupOptions

## Example Usage

```typescript
import { SmsSetupOptions } from "syllable-sdk/models/components";

let value: SmsSetupOptions = {
  services: [],
  numbers: [
    {
      sid: "<id>",
      phoneNumber: "305.430.1193 x6453",
      friendlyName: "<value>",
      smsCapable: true,
      inboundConfigured: false,
    },
  ],
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `services`                                                                         | [components.SmsMessagingService](../../models/components/smsmessagingservice.md)[] | :heavy_check_mark:                                                                 | N/A                                                                                |
| `numbers`                                                                          | [components.SmsPhoneNumber](../../models/components/smsphonenumber.md)[]           | :heavy_check_mark:                                                                 | N/A                                                                                |
| `pendingPurchase`                                                                  | [components.SmsPendingPurchase](../../models/components/smspendingpurchase.md)     | :heavy_minus_sign:                                                                 | N/A                                                                                |