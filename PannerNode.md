Object > [EventTarget](EventTarget) > [AudioNode](AudioNode) > [PannerNode](PannerNode)

## Properties
_Inherits properties from its parent, [AudioNode](AudioNode#properties)._
- `panningModel: enum { "equalpower", "HRTF" }`
- `distanceModel: enum { "linear", "inverse", "exponential" }`
- `refDistance: number`
- `maxDistance: number`
- `rolloffFactor: number`
- `coneInnerAngle: number`
- `coneOuterAngle: number`
- `coneOuterGain: number`

## Methods
_Inherits methods from its parent, [AudioNode](AudioNode#methods)._
- `setPosition(x: number, y: number, z: number): void`
- `setOrientation(x: number, y: number, z: number): void`
- `setVelocity(x: number, y: number, z: number): void`

## Test API
_Inherits test API from its parent, [AudioNode](AudioNode#test-api)._

### JSON
```javascript
{
  "name": "PannerNode",
  "panningModel": "HRTF",
  "distanceModel": "inverse",
  "refDistance": 1,
  "maxDistance": 10000,
  "rolloffFactor": 1,
  "coneInnerAngle": 360,
  "coneOuterAngle": 360,
  "coneOuterGain": 0,
  "inputs": []
}
```

## References
- http://www.w3.org/TR/webaudio/#PannerNode
- https://developer.mozilla.org/docs/Web/API/PannerNode
