# Helper-Hosted vs. Self-Hosted

All GMTwerk 2 actors can be spawned in one of two ways:

## Helper-Hosted

This method can be used if the instance running the action:

- Is not persistent, and
- Will not be deactivated

This should be applicable for a large majority of use cases.

To use this method, use the helper function for the actor type:

```
Delay(500, function() {
    show_message("Hello World!");
});
```

This will spawn an instance of `__gmtwerk_host__` if it doesn't exist, which contains an internal `GMTwerkBank` that holds actors. This non-persistent helper host will automatically run the actor in the background for you.

## Self-Hosted

When helper hosting is not applicable or if you are adding sub-actions for the `Workflow` actor, you can use the self-hosted syntax.

1. Create an internal `GMTwerkBank`, then call its `act(1)` method every step.
2. Actors should be created using the `new` keyword with the full actor name (notice that they all end with `Actor`), then enqueued using the bank's `add()` method.

Create:
```
twerks = new GMTwerkBank();
twerks.add(new DelayActor(function() {
    show_message("Hello World!");
}));
```

Step:
```
twerks.act(1);
```
