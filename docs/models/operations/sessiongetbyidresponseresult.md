# SessionGetByIdResponseResult


## Supported Types

### `components.Session`

```typescript
const value: components.Session = {
  timestamp: new Date("2025-05-29T23:16:16.341Z"),
  channelManagerService: "hedy",
  channelManagerType: "voice_sip_v1",
  source: "+18042221111",
  callStartVariables: {
    "vars.facility_name": "Main Street Clinic",
    "vars.patient_first_name": "Jordan",
  },
};
```

### `components.SessionNotYetAvailableResponse`

```typescript
const value: components.SessionNotYetAvailableResponse = {
  sessionId: "<id>",
};
```

