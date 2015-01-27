> Object > [EventTarget](EventTarget) > [AudioNode](AudioNode) > [AnalyserNode](AnalyserNode)

## Properties
_Inherits properties from its parent, [AudioNode](AudioNode#properties)._
- `fftSize: number`
- `frequencyBinCount: number` _readonly_
- `minDecibels: number`
- `maxDecibels: number`
- `smoothingTimeConstant: number`

## Methods
_Inherits methods from its parent, [AudioNode](AudioNode#methods)._
- `getFloatFrequencyData(array: Float32Array): void`
- `getByteFrequencyData(array: Uint8Array): void`
- `getByteTimeDomainData(array: Uint8Array): void`

## Test API
_Inherits test API from its parent, [AudioNode](AudioNode#test-api)._

### JSON
```javascript
{
  "name": "AnalyserNode",
  "fftSize": 2048,
  "minDecibels": -100,
  "maxDecibels": 30,
  "smoothingTimeConstant": 0.8,
  "inputs": []
}
```

## References
- http://www.w3.org/TR/webaudio/#AnalyserNode
- https://developer.mozilla.org/docs/Web/API/AnalyserNode
