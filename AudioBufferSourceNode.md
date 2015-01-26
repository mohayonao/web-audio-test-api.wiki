http://www.w3.org/TR/webaudio/#AudioBufferSourceNode-section

## Properties
- `buffer: AudioBuffer | null`
- `playbackRate: AudioParam` _readonly_
- `loop: boolean`
- `loopStart: number`
- `loopEnd: number`
- `onended: function | null`

## Methods
- `start([when: number], [offset: number], [duration: number]): void`
- `stop([when: number]): void`

## Test API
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