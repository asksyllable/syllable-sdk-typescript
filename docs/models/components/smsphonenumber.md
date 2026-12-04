# SmsPhoneNumber

## Example Usage

```typescript
import { SmsPhoneNumber } from "syllable-sdk/models/components";

let value: SmsPhoneNumber = {
  sid: "<id>",
  phoneNumber: "868.606.9547 x46890",
  friendlyName: "<value>",
  smsCapable: true,
  inboundConfigured: true,
};
```

## Fields

| Field                 | Type                  | Required              | Description           |
| --------------------- | --------------------- | --------------------- | --------------------- |
| `sid`                 | *string*              | :heavy_check_mark:    | N/A                   |
| `phoneNumber`         | *string*              | :heavy_check_mark:    | N/A                   |
| `friendlyName`        | *string*              | :heavy_check_mark:    | N/A                   |
| `smsCapable`          | *boolean*             | :heavy_check_mark:    | N/A                   |
| `inboundConfigured`   | *boolean*             | :heavy_check_mark:    | N/A                   |
| `messagingServiceSid` | *string*              | :heavy_minus_sign:    | N/A                   |
| `smsTargetId`         | *number*              | :heavy_minus_sign:    | N/A                   |