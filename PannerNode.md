http://www.w3.org/TR/webaudio/#PannerNode-section

## API Interfaces
#### panningModel
#### distanceModel
#### refDistance
#### maxDistance
#### rolloffFactor
#### coneInnerAngle
#### coneOuterAngle
#### coneOuterGain
#### setPosition(x, y, z)
#### setOrientation(x, y, z)
#### setVelocity(x, y, z)

## Test API Interfaces

## JSON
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