# SmsSetupResponse

## Example Usage

```typescript
import { SmsSetupResponse } from "syllable-sdk/models/components";

let value: SmsSetupResponse = {
  phoneNumber: "(426) 615-2064 x24170",
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `phoneNumber`                                                              | *string*                                                                   | :heavy_check_mark:                                                         | N/A                                                                        |
| `configurationReady`                                                       | *boolean*                                                                  | :heavy_minus_sign:                                                         | N/A                                                                        |
| `blocker`                                                                  | *string*                                                                   | :heavy_minus_sign:                                                         | N/A                                                                        |
| `setupRecovery`                                                            | [components.SmsSetupRecovery](../../models/components/smssetuprecovery.md) | :heavy_minus_sign:                                                         | N/A                                                                        |