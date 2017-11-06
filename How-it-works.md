The app is organized into 3 packages:
1. data - hosts the data sources (rest interfaces, database, etc.) + their data models. Components of this layer serve as dependencies for the domain layer.
2. domain - contains the use cases which operate on the data sources. Has its own models. The incoming parameters should extend `Action` interface, the outgoing results are represented with the generic `Result<P extends Payload>` class.
3. presentation - this layer is a bridge between the user and the domain layer. `IPresenter`, `IView`, `UiState<M extends UiModel>` are the key components here. The presenters handle incoming UI events (`UiEvent` subclasses) and translate them into `Action`s which will be fed to the proper use cases. `Result`s are taken into account when changing the ui state. Views are basically the activities and fragments which forward ui events to the presenters and render ui states.

