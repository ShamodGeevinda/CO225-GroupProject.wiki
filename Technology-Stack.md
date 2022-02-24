In our project, we use a collection of software tools, Programming languages, Frameworks, APIs, and components that are required to develop a fully functioning Bluetooth Chatting App. Technology Stack used in our project can be broken into two types. Those are,
1. Front-End Side(Client-Side)
2. Back-End Side (Server Side)

## Front-End Side

This handles everything users see on their screens and where the interaction is happening. For the Front-End Side, we used the following.
1. ### Android Studio
![android-studio-logo](https://user-images.githubusercontent.com/73415994/155403287-9396f1ea-c300-4998-8d4a-0ea4bcd69fda.png)

Android Studio can be used to make UI designs. The Layout Editor enables to build layouts by dragging UI elements into the visual design editor instead of writing XML layouts. Also in android studio, we can use it to preview our design layout on different android devices and different android versions and to resize the layouts dynamically.
[More on Layout Editor](https://developer.android.com/studio/write/layout-editor)

2. ### XML(Extensible Markup Language)
![xml-file](https://user-images.githubusercontent.com/73415994/155403420-a171112a-8db7-4035-936f-2c2f34df804b.png)

XML is a markup language much like HTML used to describe data. It is derived from Standard Generalized Markup Language(SMGL).In Android, the XML is used to implement UI-related data, and it’s a lightweight markup language that doesn’t make layout heavy. XML only contains tags, while implementing they need to be just invoked. 

[XML in android](https://www.geeksforgeeks.org/a-complete-guide-to-learn-xml-for-android-app-development/#:~:text=XML%20tags%20define%20the%20data,need%20to%20be%20just%20invoked.)



## Back-End Side

The Server-side is not visible to a user. But its programming languages power the user side and create the logic of websites and applications. Frameworks for programming languages are time savers. They provide vetted implementations of common features (data access, user authentication, etc.).
1. ### Java
![java-logo1](https://user-images.githubusercontent.com/73415994/155404152-dbe47182-0f45-4e60-9cf7-5b6e9909f8f6.png)

In the project, we used java as the programming language to build the app. Java is one of the powerful general-purpose programming languages and can be used in android studio and also java provides powerful packages and also Android heavily relies on the Java programming language all the SDKs required to build for android applications use the standard libraries of Java.

[java in android development](https://www.geeksforgeeks.org/learn-java-for-android-app-development-a-complete-guide/)

2. ### SQL Lite
![1280px-SQLite370 svg](https://user-images.githubusercontent.com/73415994/155405118-47287b8f-d2d6-4ec2-9304-e089b4f71703.png)

In our app it is not essential to connect to cloud-based database and store data. It is enough to keep the relevant user data in their mobile phone. So we used SQL Lite software for the mobile app. SQLite Database is an open-source database provided in Android which is used to store data inside the user’s device in the form of a Text file. We can perform so many operations on this data such as adding new data, updating, reading and deleting this data. SQLite is an offline database that is locally stored in the user’s device and we do not have to create any connection to connect to this database.

[SQL Lite in android ](https://www.geeksforgeeks.org/how-to-create-and-add-data-to-sqlite-database-in-android/#:~:text=SQLite%20Database%20is%20an%20open,reading%2C%20and%20deleting%20this%20data.)

3. ### Bluetooth API
![uploads_bluetooth_bluetooth_PNG17](https://user-images.githubusercontent.com/73415994/155406192-59cad3f2-c33d-41a0-8f75-0f818c1ede8d.png)

Bluetooth can be used to send and receive data from two different devices. Android platform includes support for the Bluetooth framework that allows a device to wirelessly exchange data with other Bluetooth devices. 
Android provides Bluetooth API to perform these different operations.
* Scan for other Bluetooth devices
* Get a list of paired devices
* Connect to other devices through service discovery

[Bluetooth in Android ](https://www.tutorialspoint.com/android/android_bluetooth.htm)