# Vector ViewModel

The `VectorViewModel` class is the heart of any screen built with Vector. It is the place where the UI state is stored, and it is also the only place which can perform changes on the UI state. It extends from the Android Architecture Components `ViewModel`, and therefore survives configuration changes. 

**ViewModels do not survive process death. Therefore non transient values in the UI data model should be persisted manually. Use a SavedStateVectorViewModel for easier state persistence**

`VectorViewModel` is generic on a subclass of VectorState, and expects an initial state object as a constructor parameter. You should use this opportunity to construct the initial state from a Saved Instance State bundle yourself. 

Alternatively, you can choose to simply pass in `null` in place of the initial state, and later provide it provide using the `setInitialState()` method. This is useful when the ViewModel itself is responsible for creating the initial state, from a `SavedStateHandle` for example. **Any attempts to access the current state before an initial state has been provided will result in a crash.**

Under the hood, the VectorViewModel uses a Kotlin Coroutines based state store. All state reducers and state accessor blocks are sent to it to be processed sequentially on a background thread. This leaves the main thread free to render UI updates, and makes for a very responsive application.

### How to access/mutate state

State mutation is done through the `setState` function, which accepts regular lambdas as well as suspending lambdas.

If you need to access the current state and perform some action based on it, you should use the `withState` function. 

There's also a `currentState` property in a `VectorViewModel`, but it is intended to be used only in external classes such as `VectorFragments`. It provides a convenient way for them to access current state without subscribing to it. 

The lambda supplied to `withState` is given a state parameter, which is guaranteed to be the latest state at the time of processing the lambda. Any nested `setState` blocks within a `withState` block are processed immediately, before any other `setState` blocks can be processed.

### Example

Here's an example of how to use the VectorViewModel:

```kotlin
class UsersViewModel(
    initState: UserState,
    private val repository: UsersRepository
    ): VectorViewModel<UsersState>(initState) {

    init {
        viewModelScope.launch {
            getAllUsers()
        }
    }

    private suspend fun getAllUsers() {
        
        setState {
            copy(isLoading = true)
        }

        val users = repository.getAllUsers()

        if (users.isNullOrEmpty()) {
            setState { 
                copy(usersList = null, 
                    isError = true,
                    isLoading = false)
            }
        } else {
            setState {
                copy(usersList = users, 
                    isLoading = false)
            }
        }
    }
}
```

The current state is exposed to the View as a Kotlin `Flow` object, so it helps if your observer has a `CoroutineScope`.

### SavedStateHandle
A subclass of `VectorViewModel` called `SavedStateVectorViewModel` is also provided, which allows access to the `SavedStateHandle` to easily persist current state.

This ViewModel class should be instantiated using a `SavedStateVMFactory`, if the only dependency your ViewModel has is the saved state handle, or using a class implementing `AbstractSavedStateVMFactory`. These classes can be found in the [AndroidX Saved State Module](https://developer.android.com/topic/libraries/architecture/viewmodel-savedstate)

