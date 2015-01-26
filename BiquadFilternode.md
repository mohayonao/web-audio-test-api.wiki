http://www.w3.org/TR/webaudio/#BiquadFilterNode

## Properties
- `type: enum { "lowpass", "highpass", "bandpass", "lowshelf", "highshelf", "peaking", "notch", "allpass" }`
- `frequency: AudioParam` _readonly_
- `detune: AudioParam` _readonly_
- `Q: AudioParam` _readonly_
- `gain: AudioParam` _readonly_

## Methods
- `getFrequencyResponse(frequencyHz: Float32Array, magResponse: Float32Array, phaseResponse: Float32Array): void`

## Test API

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