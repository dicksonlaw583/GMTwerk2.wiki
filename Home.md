Welcome to the official GMTwerk 2 wiki!

## Basic Concepts

- [Installing GMTwerk 2](Installing-GMTwerk-2)
- [Central Idea](Central-Idea)
- [Selectors](Selectors)
- [Helper-Hosted vs. Self-Hosted](Helper-Hosted-vs-Self-Hosted)

## Actors

### Animation

- [Tween](Tween): Smoothly animate a variable to a new value over time.
- [Twerk](Twerk): Animate a variable to and from a target value over time.

### Timing

- [Delay](Delay): Run an action once after a certain period of time. Designed to replace one-shot alarms.
- [Itinerary](Itinerary): Keep an internal countdown or countup clock, and execute actions at certain time points. Designed to replace timelines.

### Looping

- [ForEach](ForEach): Repeat an action periodically, once for each element in an array or iterator.
- [Repeat](Repeat): Repeat an action periodically some number of times. Designed to replace self-restarting alarms.
- [While](While): Repeat an action periodically until a condition method becomes false.

### Background Work

- [LogValue](LogValue): Record historical values of a variable over time.
- [TrackValue](TrackValue): Synchronize pairs of values by smoothly transitioning one value to the other when they become unequal.
- [WhenToggle](WhenToggle): Given a condition method, run some specified action when the condition changes from false to true or vice versa.
- [WhenTrue](WhenTrue): Given a condition method, run some specified action and finish when the condition changes from false to true.

## For Contributors

- [The Test Suite](The-Test-Suite)
- [Contribution Policy](Contribution-Policy)
