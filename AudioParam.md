http://www.w3.org/TR/webaudio/#AudioParam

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
- `$name: stirng`
- `$context: AudioContext`
- `$node: AudioNode`
- `$inputs: AudioNode[]`
- `$events: object[]`
- `$valutAtTime(when: number): number`
  - Return the value at the specified time.

### JSON
```javascript
{
  "value": value,
  "inputs": []
}
```