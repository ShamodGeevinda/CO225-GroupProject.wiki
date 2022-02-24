
## Introduction

Solution architecture plays a major role when developing an application. This architecture allows us to scale, increases the app&#39;s robustness, and makes the app easier to test. We can use architecture to define boundaries and responsibilities for each part of our architecture.

![Solution Architecture](https://github.com/ShamodGeevinda/git-testing/blob/main/images/Untitled%20Diagram.jpg)




As seen on the official android website this is the typical android application architecture.

## Android Layered Architecture

### UI Layer
- The UI layer uses for displays application data on the screen. There are several UI in the application. Login view, Connectivity view, Chat view, and contact view are the most frequently used interfaces in the application.

### Data Layer
- The data layer consists of the logic of the app and exposes application data. Determines how the application is going to create, store and delete data. Consists of repository classes to handle each data used in the application. Works with SQLite local database.

### Domain Layer
- As an additional layer, we can implement a domain layer to simplify and reuse the interactions between the UI and data layers. Contents in the domain layer can support multiple user interfaces. Helps to reduce code repeating scenarios. This layer helps when testing the application. In this application

## Flow of connectivity

![Flow of Connectivity](https://github.com/ShamodGeevinda/git-testing/blob/main/images/flowdrawio.drawio.png)

## Application usage

User will have to create an account if it&#39;s the first time you open the application. Once registration is done you can log in to the application. After login it allows you to enable Bluetooth in your device and search for other devices within the range. You can pair with the available other devices once the other user accepts your pairing request. After that, you can set a nickname for the paired device which will show in the contact view and chat view. After pairing you can start messaging with that person.