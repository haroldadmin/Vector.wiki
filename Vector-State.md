# Vector State

Vector recommends using Kotlin Data Classes to represent your UI Model classes. These data classes should implement the `VectorState` interface, because the `VectorViewModel` class is generic on a subtype of this interface.

It is recommended to keep your state classes immutable, otherwise you risk your UI model getting into inconsistent states when there are multiple sources producing state updates asynchronously.

### Example
```kotlin
data class ProfilePageState(
    val user: User,
    val isLoading: Boolean,
    val isError: Boolean
): VectorState
```

Using a Data Class provides the benefit of the automatically generated `copy()` method. It allows you to mutate the state very easily, you just need to provide the values that have actually changed, and the others will be kept the same. For example, if the User Profile page in the above example starts in the `Loading` state, the initial state model would look like this:

```kotlin
val initialState = ProfilePageState(
    user = cachedUser,
    isLoading = true,
    isError = false
)
```

When the loading completes, the state can be mutated easily like this:

```kotlin
val newState = initialState.copy(
    user = userRetrievedFromNetwork,
    isLoading = false
)
```

Since the `isError` variable value remains the same (false), we do not need to supply it in the `copy` method.