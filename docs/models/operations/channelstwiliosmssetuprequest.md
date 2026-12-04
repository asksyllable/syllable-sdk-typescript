# ChannelsTwilioSmsSetupRequest

## Example Usage

```typescript
import { ChannelsTwilioSmsSetupRequest } from "syllable-sdk/models/operations";

let value: ChannelsTwilioSmsSetupRequest = {
  channelId: 171894,
  smsSetupRequest: {
    source: "new",
    messagingServiceSid: "<id>",
  },
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `channelId`                                                              | *number*                                                                 | :heavy_check_mark:                                                       | N/A                                                                      |
| `smsSetupRequest`                                                        | [components.SmsSetupRequest](../../models/components/smssetuprequest.md) | :heavy_check_mark:                                                       | N/A                                                                      |