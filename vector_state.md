# Vector State

Almost all screens in an app need some data to generate views to display on the screen. They convert this data into UI elements. The user interacts with these UI elements, possibly triggering some 'Actions' that mutate the UI state. These actions are dispatched to a 'Controller' of the screen, which mutates the state based on the triggered action and produces a new state. The UI reacts to the updated state and re-renders itself based on the new data.

This data should contain only the details necessary to render the entire UI, without including any transient entities.

For example, when building a page to display the details of an object, it would not make sense to store the entire object as a part of the UI state. Storing only the object ID is usually enough to reconstruct the view hierarchy, because the ID can be used to retrieve the object later from the database.

 It is considered a good practice to separate the class representing the UI model from the UI itself. 