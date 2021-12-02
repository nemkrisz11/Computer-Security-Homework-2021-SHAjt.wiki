# Architecture
The Android client app is a three layered system and built with the help of two commonly used design patterns the MVVM and the Repository.

The MVVM helps to separate the presentation logic from the business logic, and helps to build an easily extensible system. With the repository pattern we can hide the data source from the business layer and help its interchangeability. But let's see bit more detailed.

## Data access (and network) layer
The layer can be cut to 4 pieces the API Data Models, the API Interface, the API Interactor, and the Repository.
* The API Data Models represent the data that can be send to or received from the server.
* The API Interface contains the endpoints of the server where the system can send requests.
* The API Interactor is responsible for to build up the connection with the server, send the requests, receive the responses and do basic data transformation.
* The Repository is responsible for to provide easily accessible data for the business layer. To achieve this, it uses the API Interactor. It is also responsible for the local data caching. (And it can be responsible for the data saving to local DB, but in our case it was not necessary.)

## Business layer (operations)
We cannot make a clear border what belong to the business layer, because with this small application we don't have an obvious class for that. We have a notable business operation which is the data encryption and decryption. This method is responsible for to save the user's token in encrypted format and decrypt when it's needed. It's uses the Android built in KeyStore system to create and store a symmetric secret key.

## UI layer
The layer have two main component class the Views and the ViewModels.
* The Views are responsible for the data visualization and for the user interaction handling/transmission.
* The ViewModels provide data for the Views and provide access point to raise an event (ask for more data, handle user interaction).

## Other notable patterns
### Dependecy Injection
We used dependency injection to support easier testing and extensibility.
### Publisher-Subscriber
The UI data flow bases on this. The Views are the subscribers the ViewModels are the publishers. When new data arrives the ViewModel send a notification to all the subscribed Views then they get the new data form the ViewModels and updates the UI.

<TODO: How it works, tech background, technologies used>

<TODO: Some pictures of the GUI>

<TODO: ???>