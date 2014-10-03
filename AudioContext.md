http://www.w3.org/TR/webaudio/#AudioContext-section

## API Interfaces
#### destination
#### sampleRate
#### currentTime
#### listener
#### createBuffer(numberOfChannels, length, sampleRate)
#### decodeAudioData(audioData, successCallback, errorCallback)
#### createBufferSource()
#### createMediaElementSource()
#### createMediaStreamSource()
#### createMediaStreamDestination()
#### createScriptProcessor(bufferSize, numberOfInputChannels, numberOfOutputChannels)
#### createAnalyser()
#### createGain()
#### createDelay()
#### createBiquadFilter()
#### createWaveShaper()
#### createPanner()
#### createConvolver()
#### createChannelSplitter()
#### createChannelMerger()
#### createDynamicsCompressor()
#### createOscillator()
#### createPeriodicWave(real, imag)

## Test API Interfaces
#### $name
#### $context
#### $process(duration)
Advance audio processing with the specified duration.

#### $processTo(time)
Advance audio processing to the specified time. `time` format should be `MM:SS.sss`

#### $reset()
Reset this context.

## JSON
```javascript
{
  "name": "AudioDestinationNode",
  "inputs": []
}
```