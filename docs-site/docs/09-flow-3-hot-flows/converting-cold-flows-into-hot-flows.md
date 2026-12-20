---
title: "Converting Cold Flows into Hot Flows"
sidebar_position: 4
module: "Flow 3: Hot Flows"
---

# Converting Cold Flows into Hot Flows

## Key Takeaways

- `shareIn()` converts a cold flow to a hot flow. There are three different strategies to pick from; see the bullet points below.
- `SharingStarted.Eagerly` - starts immediately, continues running.
- `SharingStarted.Lazily` - starts upon first subscriber, continues running.
- `SharingStarted.WhileSubscribed()` - starts upon first subscriber, stops running when no subscribers.

## General Notes

This lesson was difficult to follow, just because it's completely uninteresting to me how you can convert a cold flow to a hot flow. Still, there are takeaways in some starting strategies of the flows, though. However, while diving deeper into use cases (why you would do this), it got a bit more interesting. See the gotchas.

## Code Snippets & Gotchas

I asked an AI under what circumstances you would convert a cold flow to a hot flow. They gave a good example:
```kotlin
class UserProfileViewModel(
    userRepository: UserRepository
) : ViewModel() {

    val uiState: StateFlow<UserProfileUiState> = userRepository.getUserStream() // Cold Flow
        .map { user -> UserProfileUiState.Success(user) }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = UserProfileUiState.Loading
        )
}
```

>`SharingStarted.WhileSubscribed(stopTimeoutMillis = 5000)`: Keeps the upstream flow alive during brief interruptions (like a 500ms screen rotation), but cancels the cold upstream producer when the app goes into the background, preserving battery and bandwidth.

**Note the difference!** `shareIn` versus `stateIn`:

![screenshot](./img/converting-cold-flows-into-hot-flows-1792948973859yyvm.webp)

