Object > [AudioBuffer](AudioBuffer)

## Properties
- `sampleRate: number` _readonly_
- `length: number` _readonly_
- `duration: number` _readonly_
- `numberOfChannels: number` _readonly_

## Methods
- `getChannelData(channel: number): Float32Array`

## Test API

### JSON
```javascript
{
  "name": "AudioBuffer",
  "sampleRate": sampleRate,
  "length": length,
  "duration": duration,
  "numberOfChannels": numberOfChannels
}
```

## References
- http://www.w3.org/TR/webaudio/#AudioBuffer
- https://developer.mozilla.org/docs/Web/API/AudioBuffer