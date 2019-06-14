# Vector Fragment

Vector Fragment is an abstract class that extends the AndroidX `Fragment` class.

You are not required to use it, the only benefit it offers is that it has a convenient `fragmentScope` Couroutine Scope which can be used to easily launch Coroutines.

Vector is not opinionated about what should be used as Views in an app, so please feel free to use whatever you like.
However, the `VectorViewModel` class exposes the current state observable as a `LiveData` object, so it helps if your View object is a `LifecycleOwner`.