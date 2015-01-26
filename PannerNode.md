http://www.w3.org/TR/webaudio/#PannerNode-section

## Properties
- `panningModel: enum { "equalpower", "HRTF" }`
- `distanceModel: enum { "linear", "inverse", "exponential" }`
- `refDistance: number`
- `maxDistance: number`
- `rolloffFactor: number`
- `coneInnerAngle: number`
- `coneOuterAngle: number`
- `coneOuterGain: number`

## Methods
- `setPosition(x: number, y: number, z: number): void`
- `setOrientation(x: number, y: number, z: number): void`
- `setVelocity(x: number, y: number, z: number): void`

## Test API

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