Welcome to the official GMTwerk 2 wiki!

## Basic Concepts

- [Central Idea](Central-Idea)
- [Selectors](Selectors)
- [Blend Kernels](Blend-Kernels)
- [Tweening Equations](Tweening-Equations)
- [Helper-Hosted vs. Self-Hosted](Helper-Hosted-vs-Self-Hosted)

## Actors

### One-Way Animation

- [Tween](Tween): Smoothly animate a variable to a new value over time.
- [ZenosTween](ZenosTween): Animate a variable to a new value by going a fraction of the distance every step, then snapping when the distance falls under a tolerance.
- [StepTween](StepTween): Animate a variable to a new value by taking a fixed increment every step.
- [ChannelTween](ChannelTween): Smoothly animate a variable to a new value over time using a channel from an animation curve.

### Back-and-Forth Animation

- [WaveTwerk](WaveTwerk): Animate a variable to and from a target value over time.
- [FlashTwerk](FlashTwerk): Periodically or randomly toggle a variable between the original and target value over time.
- [ShakeTwerk](ShakeTwerk): Animate a variable to random values between the original and target value every step.
- [ChannelTwerk](ChannelTwerk): Animate a variable to and from a target value over time using a channel from an animation curve.
- [DubstepTwerk](DubstepTwerk): Animate a variable to and from a target value using tweening equations.

### Value-Tracking Animation

- [Track](Track): Synchronize pairs of values by smoothly transitioning one value to the other when they become unequal.
- [ZenosTrack](ZenosTrack): Continually make one value go a fraction of the distance to the other, then snapping when the distance falls under a tolerance.
- [StepTrack](StepTrack): Continually step one value towards the other.
- [ChannelTrack](ChannelTrack): Synchronize pairs of values by smoothly transitioning one value to the other using an animation curve channel when they become unequal.

### Timing

- [Delay](Delay): Run an action once after a certain period of time. Designed to replace one-shot alarms.
- [Itinerary](Itinerary): Keep an internal countdown or countup clock, and execute actions at certain time points. Designed to replace timelines.
- [QueueValue](QueueValue): Enqueue incoming values and release them one-by-one in fixed time intervals.
- [Workflow](Workflow): Run an array of actions in order, starting the next when the current one is done.

### Looping

- [ForEach](ForEach): Repeat an action periodically, once for each element in an array or iterator.
- [Repeat](Repeat): Repeat an action periodically some number of times. Designed to replace self-restarting alarms.
- [While](While): Repeat an action periodically until a condition method becomes false.

### Background Work

- [LogValue](LogValue): Record historical values of a variable over time.
- [QueueValue](QueueValue): Receive incoming values and release them one-by-one over time.
- [WhenToggle](WhenToggle): Given a condition method, run some specified action when the condition changes from false to true or vice versa.
- [WhenTrue](WhenTrue): Given a condition method, run some specified action and finish when the condition changes from false to true.
