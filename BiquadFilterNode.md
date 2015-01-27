Object > [EventTarget](EventTarget) > [AudioNode](AudioNode) > [BiquadFilterNode](BiquadFilterNode)

## Properties
_Inherits properties from its parent, [AudioNode](AudioNode#properties)._
- `type: enum { "lowpass", "highpass", "bandpass", "lowshelf", "highshelf", "peaking", "notch", "allpass" }`
- `frequency: AudioParam` _readonly_
- `detune: AudioParam` _readonly_
- `Q: AudioParam` _readonly_
- `gain: AudioParam` _readonly_

## Methods
_Inherits methods from its parent, [AudioNode](AudioNode#methods)._
- `getFrequencyResponse(frequencyHz: Float32Array, magResponse: Float32Array, phaseResponse: Float32Array): void`

## Test API
_Inherits test API from its parent, [AudioNode](AudioNode#test-api)._

### JSON
```javascript
{
  "name": "BiquadFilterNode",
  "type": "lowpass",
  "frequency": {
    "value": 350,
    "inputs": []
  },
  "detune": {
    "value": 0,
    "inputs": []
  },
  "Q": {
    "value": 1,
    "inputs": []
  },
  "gain": {
    "value": 0,
    "inputs": []
  },
  "inputs": []
}
```

## References
- http://www.w3.org/TR/webaudio/#BiquadFilterNode
- https://developer.mozilla.org/docs/Web/API/BiquadFilterNode