---
title: "Intro to Workflows"
sidebar_position: 1
module: "Channels"
---

# Intro to Workflows

## What I Still Don't Understand

- The tutor said, _"More complex workflows can benefit from queues, especially when work needs to be rerouted back into previous parts of a workflow."_ I'm not yet sure what he meant. Coroutines are already queues at the end of the day?

## General Notes

We got into some low-level stuff here. In the exercise, I initially wrote a "solution" without using the prewritten worker. When I refactored into using it, I started to realize what the tutor is trying to show here. I think he tries to show how a coroutine works behind the scenes, since this prewritten worker is basically a queue of tasks, just like a coroutine is.

## Code Snippets & Gotchas

Here is the prewritten worker in the exercise I mentioned:

```kotlin
abstract class Worker<E : Any>(
    private val pollingFrequency: Duration = 500.milliseconds
) {
    val queue: Queue<E> = ConcurrentLinkedQueue()

    suspend fun start() {
        while (currentCoroutineContext().isActive) {
            when (val element: E? = queue.poll()) {
                null -> delay(pollingFrequency)
                else -> process(element)
            }
        }
    }

    abstract suspend fun process(element: E)

    protected fun simulateWork(duration: Duration) {
        Thread.sleep(duration.inWholeMilliseconds)
    }
}
```

