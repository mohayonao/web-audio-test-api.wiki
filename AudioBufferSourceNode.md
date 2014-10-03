http://www.w3.org/TR/webaudio/#AudioBufferSourceNode-section

## API Interfaces
#### buffer
#### playbackRate
#### loop
#### loopStart
#### loopEnd
#### onended
#### start(when, offset, duration)
#### stop(when)

## Test API Interfaces
#### $state
The state of current time. 
  - `UNSCHEDULED`
  - `SCHEDULED`
  - `PLAYING`
  - `FINISHED`

#### $stateAtTime(when)
The state of `when`

## JSON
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