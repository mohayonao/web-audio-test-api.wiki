Object > [EventTarget](EventTarget) > [AudioNode](AudioNode) > [AudioBufferSourceNode](AudioBufferSourceNode)

## Properties
_Inherits properties from its parent, [AudioNode](AudioNode#properties)._
- `buffer: AudioBuffer | null`
- `playbackRate: AudioParam` _readonly_
- `loop: boolean`
- `loopStart: number`
- `loopEnd: number`

### Event handlers
- `onended`

## Methods
_Inherits methods from its parent, [AudioNode](AudioNode#methods)._
- `start([when: number], [offset: number], [duration: number]): void`
- `stop([when: number]): void`

## Test API
_Inherits test API from its parent, [AudioNode](AudioNode#test-api)._
- `$state: string` _readonly_
  - The state of current time. 
  - `UNSCHEDULED` / `SCHEDULED` / `PLAYING` / `FINISHED`
- `$stateAtTime(when: number): string`
  - The state of `when`
  - `UNSCHEDULED` / `SCHEDULED` / `PLAYING` / `FINISHED`

### JSON
```javascript
{
  "name": "AudioBufferSourceNode",
  "buffer": null,
  "playbackRate": {
    value: 1,
    inputs: []
  },
  "loop": false,
  "loopStart": 0,
  "loopEnd": 0,
  "inputs": []
}
```

## References
- http://www.w3.org/TR/webaudio/#AudioBufferSourceNode
- https://developer.mozilla.org/docs/Web/API/AudioBufferSourceNode