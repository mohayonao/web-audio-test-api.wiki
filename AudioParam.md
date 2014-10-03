http://www.w3.org/TR/webaudio/#AudioParam

## API Interfaces
#### name
#### defaultValue
#### minValue
#### maxValue
#### value
#### setValueAtTime(value, startTime)
#### linearRampToValueAtTime(value, endTime)
#### exponentialRampToValueAtTime(value, endTime)
#### setTargetAtTime(target, startTime, timeConstant)
#### setValueCurveAtTime(values, startTime, duration)
#### cancelScheduledValues(startTime)

## Test API Interfaces
#### $name
#### $context
#### $node
#### $inputs
#### $events
#### $valutAtTime(when)
Return the value at the specified time.

## JSON
```javascript
{
  "value": value,
  "inputs": []
}
```