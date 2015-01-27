Object > [EventTarget](EventTarget) > [AudioNode](AudioNode) > [DynamicsCompressorNode](DynamicsCompressorNode)

## Properties
_Inherits properties from its parent, [AudioNode](AudioNode#properties)._
- `threshold: AudioParam` _readonly_
- `knee: AudioParam` _readonly_
- `ratio: AudioParam` _readonly_
- `reduction: AudioParam` _readonly_
- `attack: AudioParam` _readonly_
- `release: AudioParam` _readonly_

## Methods
_Inherits methods from its parent, [AudioNode](AudioNode#methods)._

## Test API
_Inherits test API from its parent, [AudioNode](AudioNode#test-api)._

### JSON
```javascript
{
  "name": "DynamicsCompressorNode",
  "threshold": {
    "value": -24,
    "inputs": []
  },
  "knee": {
    "value": 30,
    "inputs": []
  },
  "ratio": {
    "value": 12,
    "inputs": []
  },
  "attack": {
    "value": 0.003,
    "inputs": []
  },
  "release": {
    "value": 0.250,
    "inputs": []
  },
  "inputs": []
}
```

## References
- http://www.w3.org/TR/webaudio/#DynamicsCompressorNode
- https://developer.mozilla.org/docs/Web/API/DynamicsCompressorNode