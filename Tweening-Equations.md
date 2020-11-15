# Tween Equations

Many GMTwerk actors such as [Tween](Tween), [Track](Track), [ShakeTwerk](ShakeTwerk) and [DubstepTwerk](DubstepTwerk) can optionally accept tween equations to modify their transitioning behaviours.

## Robert Penner's Equations

GMTwerk comes with [Robert Penner's Tweening Equations](http://robertpenner.com/easing/), which you can preview the behaviour of on [this page](https://easings.net/).

### No Overshoot

These tween equations always return an interpolated value between the source and target values. Other than linear, all of these feature varying degrees of speed smoothing on either or both ends of the transition.

- Linear: `te_linear`
- Sigmoid: `te_swing`
- Polynomial (increasing degrees arrive at the target faster):
	- Quadratic (2): `te_quadratic_in`, `te_quadratic_inout`, `te_quadratic_out`
	- Cubic (3): `te_cubic_in`, `te_cubic_inout`, `te_cubic_out`
	- Quartic (4): `te_quartic_in`, `te_quartic_inout`, `te_quartic_out`
	- Quintic (5): `te_quintic_in`, `te_quintic_inout`, `te_quintic_out`
- Bounce: `te_bounce_in`, `te_bounce_inout`, `te_bounce_out`
- Circular: `te_circ_in`, `te_circ_inout`, `te_circ_out`
- Exponential: `te_exp_in`, `te_exp_inout`, `te_exp_out`
- Sinusoidal: `te_sine_in`, `te_sine_inout`, `te_sine_out`

### With Overshoot

These tween equations may return a value that is slightly over either or both ends of the transition. This produces a "bouncy" visual effect.

- Soft Elastic: `te_back_in`, `te_back_inout`, `te_back_out`
- Elastic: `te_elastic_in`, `te_elastic_inout`, `te_elastic_out`

## Writing Your Own

You can write your own tween equation by implementing a script function that takes these 3 arguments and returns an interpolated value:

- `x0`: The starting value (i.e. when `t` is 0)
- `x1`: The target value (i.e. when `t` is 1)
- `t`: The interpolating factor between 0 and 1. This can be thought of as the progress of the animation or transition.
