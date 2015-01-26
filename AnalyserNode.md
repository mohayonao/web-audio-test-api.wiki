http://www.w3.org/TR/webaudio/#AnalyserNode

## Properties
- `fftSize: number`
- `frequencyBinCount: number` _readonly_
- `minDecibels: number`
- `maxDecibels: number`
- `smoothingTimeConstant: number`

## Methods
- `getFloatFrequencyData(array: Float32Array): void`
- `getByteFrequencyData(array: Uint8Array): void`
- `getByteTimeDomainData(array: Uint8Array): void`

## Test API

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
