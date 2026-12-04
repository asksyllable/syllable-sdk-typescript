# InsightConditionRuleSource


## Supported Types

### `components.InsightConditionSource`

```typescript
const value: components.InsightConditionSource = {
  kind: "insight",
  stepId: "<id>",
  key: "<key>",
};
```

### `components.SessionConditionSource`

```typescript
const value: components.SessionConditionSource = {
  kind: "session",
};
```

### `components.ToolConditionSource`

```typescript
const value: components.ToolConditionSource = {
  kind: "tool",
  toolName: "<value>",
};
```

### `components.TranscriptConditionSource`

```typescript
const value: components.TranscriptConditionSource = {
  kind: "transcript",
};
```

