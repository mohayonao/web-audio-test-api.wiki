Object > [EventTarget](EventTarget) > [AudioNode](AudioNode) > [OscillatorNode](OscillatorNode)

## Properties
_Inherits properties from its parent, [AudioNode](AudioNode#properties)._
- `type: enum { "sine", "square", "sawtooth", "triangle", "custom" }`
- `frequency: AudioParam`
- `detune: AudioParam`

### Event handlers
- `onended`

## Methods
_Inherits methods from its parent, [AudioNode](AudioNode#methods)._
- `start([when: number]): void`
- `stop([when: number]): void`
- `setPeriodicWave(periodicWave: PeriodicWave): void`

## Test API
_Inherits test API from its parent, [AudioNode](AudioNode#test-api)._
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

## References
- http://www.w3.org/TR/webaudio/#OscillatorNode
- https://developer.mozilla.org/docs/Web/API/OscillatorNode