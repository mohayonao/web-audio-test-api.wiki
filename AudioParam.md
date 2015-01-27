## Properties
- `value: number`
- `defaultValue: number` _readonly_

## Methods
- `setValueAtTime(value: number, startTime: number): void`
- `linearRampToValueAtTime(value: number, endTime: number): void`
- `exponentialRampToValueAtTime(value: number, endTime: number): void`
- `setTargetAtTime(target: number, startTime: number, timeConstant: number): void`
- `setValueCurveAtTime(values: Float32Array, startTime: number, duration: number): void`
- `cancelScheduledValues(startTime: number): void`

## Test API
- `$name: stirng` _readonly_
- `$context: AudioContext` _readonly_
- `$node: AudioNode` _readonly_
- `$inputs: AudioNode[]` _readonly_
- `$events: object[]` _readonly_
- `$valutAtTime(when: number): number`
  - Return the value at the specified time.

### JSON
```javascript
{
  "value": value,
  "inputs": []
}
```

## References
- http://www.w3.org/TR/webaudio/#AudioParam
- https://developer.mozilla.org/docs/Web/API/AudioNode