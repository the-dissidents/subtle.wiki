### Trackpad pinching

#### macOS / Safari

> X = `deltaY` (floating point), Y = `wheelDeltaY`

<img width='600' src='https://github.com/user-attachments/assets/35c2ad68-69f3-4362-9761-12a84181f249'>

$Y = \text{trunc}(-3X)$

#### macOS / Chrome

`deltaY` looks like the same as Safari.

`wheelDeltaY` is always ±120.

#### Windows / Edge

No data yet (remote controller doesn't support trackpad pinching)

### Trackpad scrolling

#### macOS / Safari

> X = `delta*` (integer), Y = `wheelDelta*`

<img width='600' src='https://github.com/user-attachments/assets/c81548a7-1840-4214-985f-b1ec18cf70c9'>

$Y = \text{trunc}(-3X)$

#### macOS / Chrome

The same

#### Windows / Edge

> X = `delta*`, Y = `wheelDelta*` (integer)

<img width='600' src='https://github.com/user-attachments/assets/d70b895f-99ce-4418-8482-dab7decded13'>

$X = Y / -1.2$

### Mouse wheel scrolling

#### macOS / Safari

`deltaY` is always ±120, for one wheel step (positive = down)

`wheelDeltaY` is `deltaY * -3`.

#### macOS / Chrome

The same

#### Windows / Edge

`deltaY` is always ±100, for one wheel step (positive = down)

`wheelDeltaY` is `deltaY * -1.2`.

### Summary

#### delta*

|Environment|Pinch|Trackpad scroll|Mouse scroll|
|--|--|--|--|
|macOS/Safari|float|integer|±120|
|macOS/Chrome|float|integer|±120|
|Windows/Edge|N/A|multiple of $5/6$|±100|

#### wheelDelta*

|Environment|Pinch|Trackpad scroll|Mouse scroll|
|--|--|--|--|
|macOS/Safari|trunc(-3*`delta*`)|trunc(-3*`delta*`)|-3*`delta*`|
|macOS/Chrome|±120|trunc(-3*`delta*`)|-3*`delta*`|
|Windows/Edge|N/A|-1.2*`delta*`|-1.2*`delta*`|