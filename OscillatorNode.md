http://www.w3.org/TR/webaudio/#OscillatorNode-section

## Properties
- `type: enum { "sine", "square", "sawtooth", "triangle", "custom" }`
- `frequency: AudioParam`
- `detune: AudioParam`
- `onended: function | null`

## Methods
- `start([when: number]): void`
- `stop([when: number]): void`
- `setPeriodicWave(periodicWave: PeriodicWave): void`

## Test API
- `$state: string` _readonly_
- `$custom: PeriodicWave` _readonly_
- `$stateAtTime(when: number): string`

### JSON
```javascript
{
  "name": "OscillatorNode",
  "type": "sine",
  "frequency": {
    "value": 440,
    "inputs": []
  },
  "detune": {
    "value": 0,
    "inputs": []
  },
  "inputs": []
}
```