Object > [EventTarget](EventTarget) > [AudioNode](AudioNode)

## Properties
- `context: AudioContext` _readonly_
- `numberOfInputs: number` _readonly_
- `numberOfOutputs: number` _readonly_
- `channelCount: number`
- `channelCountMode: enum { "max", "clamped-max", "explicit" }`
- `channelInterpretation: enum { "speakers", "discrete" }`

## Methods
_Also implements methods from the interface [EventTarget](EventTarget#methods)._
- `connect(destination: AudioNode, [output:number], [input:number]): void`
- `connect(destination: AudioParam, [output:number]): void`
- `disconnect([output: number]): void`

## Test API
- `$name: string` _readonly_
- `$context: AudioContext` _readonly_
- `$inputs: AudioNode[]` _readonly_

## References
- http://www.w3.org/TR/webaudio/#AudioNode
- https://developer.mozilla.org/docs/Web/API/AudioNode