# SmsMessagingService

## Example Usage

```typescript
import { SmsMessagingService } from "syllable-sdk/models/components";

let value: SmsMessagingService = {
  sid: "<id>",
  name: "<value>",
  brandStatus: "<value>",
  campaignStatus: "<value>",
  registrationReady: false,
  inboundCompatible: false,
};
```

## Fields

| Field               | Type                | Required            | Description         |
| ------------------- | ------------------- | ------------------- | ------------------- |
| `sid`               | *string*            | :heavy_check_mark:  | N/A                 |
| `name`              | *string*            | :heavy_check_mark:  | N/A                 |
| `brandStatus`       | *string*            | :heavy_check_mark:  | N/A                 |
| `campaignStatus`    | *string*            | :heavy_check_mark:  | N/A                 |
| `registrationReady` | *boolean*           | :heavy_check_mark:  | N/A                 |
| `inboundCompatible` | *boolean*           | :heavy_check_mark:  | N/A                 |
| `purchaseReady`     | *boolean*           | :heavy_minus_sign:  | N/A                 |
| `singleSender`      | *boolean*           | :heavy_minus_sign:  | N/A                 |