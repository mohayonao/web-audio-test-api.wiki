http://www.w3.org/TR/webaudio/#AudioContext-section

## Properties
- `destination: AudioDestination` _readonly_
- `sampleRate: number` _readonly_
- `currentTime: number` _readonly_
- `listener: AudioListener` _readonly_

## Methods
- `createBuffer(numberOfChannels: number, length: number, sampleRate: number): AudioBuffer`
- `decodeAudioData(audioData: ArrayBuffer, successCallback: function, errorCallback: function): void`
- `createBufferSource(): AudioBufferSource`
- `createMediaElementSource(): MediaElementAudioSourceNode `
- `createMediaStreamSource(): MediaStreamAudioSourceNode`
- `createMediaStreamDestination(): MediaStreamAudioDestinationNode`
- `createScriptProcessor(bufferSize: number, numberOfInputChannels: number, numberOfOutputChannels: number): ScriptProcessorNode`
- `createAnalyser(): AnalyserNode`
- `createGain(): GainNode`
- `createDelay(): DelayNode`
- `createBiquadFilter(): BiquadFilterNode`
- `createWaveShaper(): WaveShaperNode`
- `createPanner(): PannerNode`
- `createConvolver(): ConvolverNode`
- `createChannelSplitter(numberOfOutputs: number): ChannelSplitterNode`
- `createChannelMerger(numberOfInputs: number): ChannelMergerNode`
- `createDynamicsCompressor(): DynamicsCompressorNode`
- `createOscillator(): OscillatorNode`
- `createPeriodicWave(real: Float32Array, imag: Float32Array): PeriodicWave`

## Test API
- `$name: string` _readonly_
- `$context: AudioContext` _readonly_
- `$process(duration: number): void`
  - Advance audio processing with the specified duration.
- `$processTo(time: string): void`
  - Advance audio processing to the specified time. `time` format should be `MM:SS.sss`
- `$reset(): void`
  - Reset this context

### JSON
```javascript
{
  "name": "AudioDestinationNode",
  "inputs": []
}
```