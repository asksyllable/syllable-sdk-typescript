# SessionNotYetAvailableResponse

## Example Usage

```typescript
import { SessionNotYetAvailableResponse } from "syllable-sdk/models/components";

let value: SessionNotYetAvailableResponse = {
  sessionId: "<id>",
};
```

## Fields

| Field                                                                                                                          | Type                                                                                                                           | Required                                                                                                                       | Description                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `code`                                                                                                                         | *"SESSION_NOT_YET_AVAILABLE"*                                                                                                  | :heavy_minus_sign:                                                                                                             | N/A                                                                                                                            |
| `detail`                                                                                                                       | *string*                                                                                                                       | :heavy_minus_sign:                                                                                                             | N/A                                                                                                                            |
| `sessionId`                                                                                                                    | *string*                                                                                                                       | :heavy_check_mark:                                                                                                             | N/A                                                                                                                            |
| `retryAfterSeconds`                                                                                                            | *number*                                                                                                                       | :heavy_minus_sign:                                                                                                             | Minimum retry delay, matching Retry-After. Included for CLI/script callers that retain the JSON body but not response headers. |