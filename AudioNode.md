http://www.w3.org/TR/webaudio/#AudioNode-section

## Properties
- `context: AudioContext` _readonly_
- `numberOfInputs: number` _readonly_
- `numberOfOutputs: number` _readonly_
- `channelCount: number`
- `channelCountMode: enum { "max", "clamped-max", "explicit" }`
- `channelInterpretation: enum { "speakers", "discrete" }`

## Methods
- `connect(destination: AudioNode | AudioParam, [output:number], [input:number]): void`
- `disconnect([output: number]): void`

## Test API
- `$name: string` _readonly_
- `$context: AudioContext` _readonly_
- `$inputs: AudioNode[]` _readonly_
