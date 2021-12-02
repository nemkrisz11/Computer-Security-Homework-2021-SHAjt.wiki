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

# Technologies
## Kotlin
The app is written in Kotlin, the reason behind it that is programmer friendly language, it contains several simplifications over Java and it's coroutine library is helps to build a fluently working app without the difficulties of threading (and now the primary supported language for Android by the Google).

## Retrofit, OkHttp, Gson
We used the Retrofit and the OkHttp open source networking libraries to build up the network layer. (These are must go libraries in Android development now days.) We used the Gson library for two way JSON transformation, main reason behind it that is that we worked with it previously and it is well maintained. For testing we used the OkHttp's mock webserver, because it's work well with other OkHttp libraries :).

## Hilt
We used Hilt for dependency injection. It's a built on Dagger and it's maintained by Google.

# App
## Login & register screen
The first screen the user come across it the login/register screen. This is where a new user can register with a valid username and a password that meets the requirements, or login with a username-login pair.

<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_Login.jpg" width="20%" height="20%">
<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_Register.jpg" width="20%" height="20%">

## Home screen
The main screen of the app. This is where the user can browse between uploaded Caff files, upload Caff, navigate to Caff details screen, navigate to Caff search screen, navigate to User profile screen, navigate to Users screen (if admin) and log out.

<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_Home.jpg" width="20%" height="20%">

### Upload dialog
This is where the user can select a Caff file, name it start the upload operation.

<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_Upload.jpg" width="20%" height="20%">

## Caff details screen
The screen where the user can see the details of a Caff file. This is where the user can see the the other users and own comments and can add new comment. (If admin can delete comment too.) The user can download the Caff (and delete if admin).

<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_CaffDetails.jpg" width="20%" height="20%">

## Search caff screen
The screen where the user can specify filters and start a search with that. This screen lists the search results if any, and the user can navigate to the Caff details page.

<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_Search.jpg" width="20%" height="20%">

## User profile screen
The screen where the user's data is listed. The user can modify its own password here (or modify others password if admin). (If admin then able to delete the user too.)

<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_Profile.jpg" width="20%" height="20%">
<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_User.jpg" width="20%" height="20%">

## Users screen (if admin)
The screen where the registered and not deleted users are listed. The admin can navigate to the user's profile from here.

<img src="https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Screenshots/CaffShop_Users.jpg" width="20%" height="20%">