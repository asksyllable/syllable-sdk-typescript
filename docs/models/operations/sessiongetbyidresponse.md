# SessionGetByIdResponse

## Example Usage

```typescript
import { SessionGetByIdResponse } from "syllable-sdk/models/operations";

let value: SessionGetByIdResponse = {
  headers: {},
  result: {
    timestamp: new Date("2025-09-05T01:49:19.666Z"),
    channelManagerService: "hedy",
    channelManagerType: "voice_sip_v1",
    source: "+18042221111",
    callStartVariables: {
      "vars.facility_name": "Main Street Clinic",
      "vars.patient_first_name": "Jordan",
    },
  },
};
```

## Fields

| Field                                     | Type                                      | Required                                  | Description                               |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| `headers`                                 | Record<string, *string*[]>                | :heavy_check_mark:                        | N/A                                       |
| `result`                                  | *operations.SessionGetByIdResponseResult* | :heavy_check_mark:                        | N/A                                       |